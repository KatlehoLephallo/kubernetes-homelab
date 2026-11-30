# Calico (CNI)

Calico is the cluster's pod network. It gives every pod an IP address and carries pod traffic between nodes, including between the two hypervisors.

| Item | Value |
|---|---|
| Calico version | `calico_version` in `ansible/inventory/group_vars/nodes.yml` (currently `v3.33.1`) |
| Install method | Helm chart `tigera-operator`, installed by Ansible from cp1 |
| Pod network (IP pool) | `10.244.0.0/16`, from the pod CIDR var in `group_vars/nodes.yml` |
| Encapsulation | `VXLANCrossSubnet` (VXLAN only between nodes on different subnets) |
| BGP | Disabled (not needed for VXLAN) |
| Outgoing NAT | Enabled (pod traffic leaving the cluster uses the node IP) |
| Playbook | `ansible/playbooks/cluster-nodes/install-calico.yml` |
| Values template | `ansible/playbooks/cluster-nodes/templates/calico-values.yaml.j2` |
| NetworkManager config | `ansible/playbooks/cluster-nodes/files/calico-networkmanager.conf` |



---

## 1. How traffic flows

| Path | How it travels |
|---|---|
| worker1 ↔ worker2 (same subnet, 10.10.1.0/24 on kvm1) | Direct, no encapsulation. Stays on kvm1's `virbr-k8s` bridge. |
| worker ↔ cp1 (10.10.1.x ↔ 10.10.2.x) | Wrapped in VXLAN (UDP 4789) by `vxlan.calico`. Goes worker → kvm1 → Wi-Fi → kvm2 → cp1. |
| Pod → internet | Calico NATs the pod IP to the node IP, then the hypervisor NATs it again to its Wi-Fi IP. |

📖 Docs:
- [Calico: Overlay networking](https://docs.tigera.io/calico/latest/networking/configuring/vxlan-ipip): what `VXLANCrossSubnet` does and when to use it. On the IPPool resource it shows up as `vxlanMode: CrossSubnet`. The same page explains that Felix programs the routes for VXLAN pools, which is why BGP can be turned off. It also warns that switching encapsulation modes can disrupt in-progress connections, so don't change the mode casually.
- [Calico: Installation API reference](https://docs.tigera.io/calico/latest/reference/installation/api): every field allowed under `installation:` in the values file. `clusterRoutingMode` only applies to pools with `vxlanMode: Never`, so it isn't set here.

---

## 2. Prerequisites

These must be true before running the playbook.

### 2.1 Hypervisor firewall forwards VXLAN without NAT

- `libvirt-routed-in` / `libvirt-routed-out` (firewalld policies on kvm1/kvm2) accept all forwarded traffic to and from the VM subnets.
- `k8s-vm-nat` only masquerades traffic leaving `10.10.0.0/16`, so VM-to-VM traffic, including VXLAN, keeps its real source IP.

To check, see the live test in [7.3](#73-pods-on-different-hypervisors-cant-reach-each-other).

### 2.2 NetworkManager ignores Calico's interfaces

The playbook deploys `/etc/NetworkManager/conf.d/calico.conf` to every node, so NetworkManager leaves `cali*`, `vxlan.calico` and Calico's other interfaces alone.

📖 Docs:
- [Calico: System requirements](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements): says NetworkManager doesn't allow Calico to manage interfaces by default, and lists the tested Kubernetes versions (3.33 is tested against 1.35, 1.36 and 1.37).
- [Calico: Troubleshooting](https://docs.tigera.io/calico/latest/operations/troubleshoot/troubleshooting): the section on stopping NetworkManager from controlling Calico interfaces.

### 2.3 Control machine has the `kubernetes.core` collection

Listed in `ansible/collections/requirements.yml` (`>=6.5.0`, the first version whose docs cover Helm 4):

```bash
ansible-galaxy collection install -r ansible/collections/requirements.yml
ansible-galaxy collection list kubernetes.core
```

📖 Docs:
- [Ansible: kubernetes.core.helm module](https://docs.ansible.com/projects/ansible/latest/collections/kubernetes/core/helm_module.html): options used in the playbook, plus how the module handles Helm 4 (it adds `--server-side=false --force-replace` to keep Helm 3 behaviour).

### 2.4 cp1's python3.14 has PyYAML

The Helm module runs on cp1 with python3.14 and needs PyYAML. Fedora only builds Python libraries for the system Python (3.15), and there's no Fedora PyYAML package for 3.14 (checked with `dnf repoquery --whatprovides 'python3.14dist(pyyaml)'`).

- **Current VMs:** installed by hand on cp1:
  ```bash
  sudo python3.14 -m ensurepip
  sudo python3.14 -m pip install PyYAML
  sudo python3.14 -c 'import yaml; print(yaml.__version__)'
  ```
- **New VMs:** cloud-init `user-data.j2` runs the same two commands under `runcmd`.

This is a temporary workaround until Ansible supports Python 3.15 on targets. See the backlog ticket to switch back to the system Python.

📖 Docs:
- [Ansible: Releases and maintenance (support matrix)](https://docs.ansible.com/projects/ansible/14/reference_appendices/release_and_maintenance.html): which target Python versions each ansible-core release supports.
- [ansible-core 2.22 roadmap](https://docs.ansible.com/projects/ansible-core/devel/roadmap/ROADMAP_2_22.html): Python 3.15 support is planned work.

### 2.5 Helm on cp1

Installed by the playbook from Fedora's repos (`command: dnf install -y helm` with `creates: /usr/bin/helm`, because the dnf module doesn't work with python3.14). Fedora 45 ships **Helm 4**.

📖 Docs:
- [Helm: Overview (Helm 4)](https://helm.sh/docs/overview): what changed in Helm 4.

### 2.6 kubeconfig for root on cp1

- The `Install Calico` play sets `environment: KUBECONFIG: /etc/kubernetes/admin.conf`, so the playbook doesn't depend on anything else.
- `admin.conf` was also copied by hand to `/root/.kube/config`, which is what makes ad-hoc commands like `ansible cp1 -a "kubectl get pods -A"` work. **This copy isn't in code yet.** Rebuilt VMs won't have it.

---

## 3. Install

From the repo root on the control machine:

```bash
ansible-playbook ansible/playbooks/cluster-nodes/install-calico.yml
```

Run it **twice**. The second run must show `changed=0`.

### What the playbook does

**Play 1: Prepare nodes for Calico** (all nodes)

1. Copies `files/calico-networkmanager.conf` to `/etc/NetworkManager/conf.d/calico.conf` and reloads NetworkManager (handler, only when the file changes).

**Play 2: Install Calico** (cp1)

1. Installs Helm.
2. Creates `/root/calico/`.
3. Renders the CRD chart with `helm template` (`projectcalico.org.v3`, `--version {{ calico_version }}`, `--api-versions admissionregistration.k8s.io/v1/MutatingAdmissionPolicy`).
4. Saves **only the CustomResourceDefinitions** to `/root/calico/calico-crds.yaml` (see [7.5](#75-crd-check-fails-with-rc2-and-a-conflict-with-operator) for why).
5. Runs `kubectl diff --server-side` against the file. rc `0` = nothing to do, rc `1` = differences, rc `2`+ = error.
6. Runs `kubectl apply --server-side` only when the diff found differences (rc `1`).
7. Installs the `tigera-operator` chart as Helm release `calico` in namespace `tigera-operator`, with values from `templates/calico-values.yaml.j2`.

### How the playbook steps map to the Calico docs

| Calico docs step | Playbook |
|---|---|
| `helm repo add projectcalico https://docs.tigera.io/calico/charts` | Not needed: `--repo` / `chart_repo_url` point straight at the chart URL |
| `kubectl create namespace tigera-operator` | `create_namespace: true` |
| `helm template calico-crds projectcalico/projectcalico.org.v3 ... --api-versions admissionregistration.k8s.io/v1/MutatingAdmissionPolicy \| kubectl apply --server-side -f -` | Steps 3–6 above, split up so the second run stays `changed=0` |
| `helm install calico projectcalico/tigera-operator --version ... -f values.yaml --namespace tigera-operator` | Step 7 (`kubernetes.core.helm`) |

📖 Docs:
- [Calico: Install with Helm](https://docs.tigera.io/calico/latest/getting-started/kubernetes/helm): the install steps this playbook automates. For Kubernetes 1.36+ the CRD command uses `admissionregistration.k8s.io/v1`; for 1.34/1.35 it uses `v1beta1`.
- [Ansible: kubernetes.core.helm module](https://docs.ansible.com/projects/ansible/latest/collections/kubernetes/core/helm_module.html): `name`, `chart_ref`, `chart_repo_url`, `chart_version`, `release_namespace`, `create_namespace`, `values`, `wait`.
- [Ansible: template lookup](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_lookup.html): how the values template gets filled in on the control machine.
- [Ansible: from_yaml filter](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/from_yaml_filter.html): turns the rendered template into data for `values:`.
- [Ansible: from_yaml_all filter](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/from_yaml_all_filter.html) and [to_nice_yaml filter](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/to_nice_yaml_filter.html): used to keep only the CRDs from the `helm template` output.
- [Jinja: built-in filters](https://jinja.palletsprojects.com/en/stable/templates/#list-of-builtin-filters): `select`, `selectattr`, `map`, `join` in the same filter chain.
- [Kubernetes: Server-side apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/): why `--server-side` is used (field ownership via `managedFields`, no `last-applied-configuration` annotation, which large CRDs can overflow).
- [kubectl diff reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_diff/): exit codes used by the check task.

### Who owns what

| Objects | Managed by |
|---|---|
| 31 CRDs (`*.projectcalico.org`, `*.operator.tigera.io`) | The playbook (`kubectl`) |
| Admission policies and bindings from the CRD chart | The tigera-operator. It creates them itself (tested by deleting `set-tier-label-binding`, which came back within seconds). |
| Everything in `calico-system` | The tigera-operator, from the `Installation` resource |
| Operator deployment | Helm (release `calico`) |

Check ownership of anything in the CRD file:

```bash
kubectl get -f /root/calico/calico-crds.yaml -o custom-columns='KIND:.kind,NAME:.metadata.name,MANAGERS:.metadata.managedFields[*].manager'
```

---

## 4. Verify

Run on cp1 (as `core`, or through `ansible cp1 -a "..."`).

| Check | Command | Expected |
|---|---|---|
| Operator release | `helm list -n tigera-operator` | Release `calico`, status `deployed` |
| Operator pod | `kubectl get pods -n tigera-operator` | `tigera-operator-…` `Running` |
| Calico pods | `kubectl get pods -n calico-system -o wide` | All `Running` and fully ready (calico-node, kube-controllers, typha, webhooks, goldmane, whisker) |
| Operator health | `kubectl get tigerastatus` | Every row `AVAILABLE True`, `PROGRESSING False`, `DEGRADED False` |
| Nodes | `kubectl get nodes` | All `Ready` |
| CoreDNS | `kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide` | `Running`, with `10.244.x.x` IPs |
| IP pool | `kubectl get ippools.projectcalico.org -o wide` | `default-ipv4-ippool`, `10.244.0.0/16`, VXLAN `CrossSubnet`, IPIP `Never`, NAT `true` |
| CRDs present | `kubectl get -f /root/calico/calico-crds.yaml` | Every object listed, no `NotFound` |

**Normal things that might look odd:**
- `calico-node`, `calico-typha`, `tigera-operator` and `kube-proxy` show the node IP (`10.10.2.10` on cp1), not a pod IP. They use the host network on purpose, because they set up networking themselves.
- Pods on cp1 get IPs from a `/26` block (64 IPs) like `10.244.176.0/26`. Calico hands each node blocks from the pool (`blockSize: 26`).
- Calico pods run on cp1 despite the control-plane taint. The operator adds the tolerations.

**Still to test once the workers join:** pods on worker1/worker2 can reach pods on cp1 (VXLAN), and worker1 ↔ worker2 (direct). On worker1, `ip route` should show cp1's pod block via `vxlan.calico` and worker2's block via `eth0`.

📖 Docs:
- [Calico: Install with Helm](https://docs.tigera.io/calico/latest/getting-started/kubernetes/helm): final step, wait for all `calico-system` pods to be `Running`.

---

## 5. Upgrade Calico (not tested yet)

1. Read the release notes and upgrade docs for the new version.
2. Check the new version is tested against the cluster's Kubernetes version (requirements page).
3. Change `calico_version` in `group_vars/nodes.yml`. The CRDs and the operator chart both use it, so they stay in step.
4. On cp1, preview CRD changes after rendering: `kubectl diff --server-side -f /root/calico/calico-crds.yaml`.
5. Run the playbook, then do the checks in section 4.

📖 Docs:
- [Calico: Release notes](https://docs.tigera.io/calico/latest/release-notes/): what changed per version (3.33 adds the single `calico/calico` image, deprecates `defaultFelixConfiguration` in the chart).
- [Calico: System requirements](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements): tested Kubernetes versions.

---

## 6. Remove Calico (not tested yet)

Not automated. If needed: `helm uninstall calico -n tigera-operator`, then clean up the CRDs and the `calico-system` namespace. Check the Calico docs for the current uninstall steps before doing this. Removing the CNI breaks all pod networking.

---

## 7. Troubleshooting

### 7.1 Start here

```bash
kubectl get tigerastatus
kubectl get pods -n calico-system -o wide
kubectl logs -n tigera-operator deploy/tigera-operator --tail=50
```

`tigerastatus` tells you which component is unhappy. The operator log usually says why.

📖 Docs: [Calico: Troubleshooting](https://docs.tigera.io/calico/latest/operations/troubleshoot/troubleshooting)

### 7.2 Pod networking broke after a reboot or NetworkManager restart

Check the NetworkManager config exists on every node:

```bash
ansible nodes -a "cat /etc/NetworkManager/conf.d/calico.conf"
```

If it's missing, re-run the playbook.

📖 Docs: [Calico: Troubleshooting](https://docs.tigera.io/calico/latest/operations/troubleshoot/troubleshooting) (NetworkManager section)

### 7.3 Pods on different hypervisors can't reach each other

This test separates "hypervisor firewall problem" from "Calico problem." It sends a raw UDP 4789 packet between nodes, without Calico.

**worker1 → cp1** (repeat in reverse: tcpdump on kvm1, send from cp1 to `10.10.1.11`):

Terminal A, on kvm2 (`sudo dnf install -y tcpdump` if needed):
```bash
sudo tcpdump -ni virbr-k8s -c 1 udp port 4789
```

Terminal B, on worker1:
```bash
python3.14 -c "import socket; socket.socket(socket.AF_INET, socket.SOCK_DGRAM).sendto(b'test', ('10.10.2.10', 4789))"
```

| tcpdump shows | Meaning |
|---|---|
| `10.10.1.11.<port> > 10.10.2.10.vxlan` | ✅ Firewall OK. Look at Calico instead. |
| Source `192.168.18.201` / `.202` | ❌ The sending hypervisor is NATing it. Check `k8s-vm-nat`. |
| Nothing | ❌ Blocked. Check the firewalld policies (`firewall-cmd --list-all-policies`). |

`VXLAN (invalid)` in the output is expected: the test packet isn't real VXLAN.

Results from the original pre-check (2026-11-27): both directions passed with no firewall changes.

### 7.4 Small requests work but large transfers hang

Likely an MTU problem. VXLAN adds about 50 bytes per packet. Calico detects the MTU automatically, so check what it picked before changing anything:

```bash
ip link show vxlan.calico
```

📖 Docs: [Calico: Installation API reference](https://docs.tigera.io/calico/latest/reference/installation/api) (`calicoNetwork.mtu`)

### 7.5 CRD check fails with rc=2 and a conflict with "operator"

```
Error from server (Conflict): Apply failed with 1 conflict: conflict with "operator" ... .spec.mutations
```

**Cause:** something in the CRD file is owned by the tigera-operator. The playbook filters the file down to CRDs only for this reason. The admission policies in the chart are taken over by the operator after install.

**Fix:** check what's in the file (`grep '^kind:' /root/calico/calico-crds.yaml | sort | uniq -c` should show only `CustomResourceDefinition`) and who owns what (command in section 3). **Don't use `--force-conflicts`.** It fights the operator on every run.

📖 Docs: [Kubernetes: Server-side apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/) (conflicts and field managers)

### 7.6 CRD check fails with an error about `diff`

`kubectl diff` uses the Linux `diff` command. Check it exists on cp1 (`which diff`); it comes from the `diffutils` package.

### 7.7 Helm module fails with "No module named yaml"

PyYAML is missing for python3.14 on cp1. See [2.4](#24-cp1s-python314-has-pyyaml).

### 7.8 Warnings you can ignore

| Warning | Why it's OK |
|---|---|
| `The 'status.values' return value is deprecated ...` | Comes from inside the `kubernetes.core.helm` module. The playbook doesn't use `status.values`. |
| `The default idempotency check can fail to report changes ... Install helm diff >= 3.4.1` | Without helm-diff, the module compares only chart version and values, so it won't notice hand edits to the operator's resources. Fine while all changes go through git. Backlog: check helm-diff with Helm 4. |
| Helm warning about CRDs already existing | The operator chart includes `operator.tigera.io` CRDs that the playbook already applied. Helm skips them. |
| `Running pip as the 'root' user ...` (manual PyYAML install) | Expected for a system-wide install for root. |

📖 Docs: [helm-diff plugin](https://github.com/databus23/helm-diff)

---

## 8. References

| Doc | Used for |
|---|---|
| [Calico: Install with Helm](https://docs.tigera.io/calico/latest/getting-started/kubernetes/helm) | Install steps (CRDs, operator, namespace) |
| [Calico: System requirements](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements) | Kubernetes version support, NetworkManager note |
| [Calico: Overlay networking](https://docs.tigera.io/calico/latest/networking/configuring/vxlan-ipip) | VXLANCrossSubnet, BGP not needed for VXLAN |
| [Calico: Installation API reference](https://docs.tigera.io/calico/latest/reference/installation/api) | Fields in the values file (`calicoNetwork`, `ipPools`, `clusterRoutingMode`, `mtu`) |
| [Calico: Troubleshooting](https://docs.tigera.io/calico/latest/operations/troubleshoot/troubleshooting) | NetworkManager config, general troubleshooting |
| [Calico: Release notes](https://docs.tigera.io/calico/latest/release-notes/) | Version choice (3.33.1), changes in 3.33 |
| [Ansible: kubernetes.core.helm](https://docs.ansible.com/projects/ansible/latest/collections/kubernetes/core/helm_module.html) | Operator install task, Helm 4 handling |
| [Ansible: template lookup](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_lookup.html) | Filling in the values template |
| [Ansible: from_yaml](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/from_yaml_filter.html), [from_yaml_all](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/from_yaml_all_filter.html), [to_nice_yaml](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/to_nice_yaml_filter.html) | Values data and CRD filtering |
| [Jinja: built-in filters](https://jinja.palletsprojects.com/en/stable/templates/#list-of-builtin-filters) | `select`, `selectattr`, `map`, `join` |
| [Ansible: support matrix](https://docs.ansible.com/projects/ansible/14/reference_appendices/release_and_maintenance.html) | Target Python versions (python3.14 workaround) |
| [ansible-core 2.22 roadmap](https://docs.ansible.com/projects/ansible-core/devel/roadmap/ROADMAP_2_22.html) | Python 3.15 support planned |
| [Helm: Overview (Helm 4)](https://helm.sh/docs/overview) | Helm 4 changes |
| [helm-diff plugin](https://github.com/databus23/helm-diff) | Better change detection (backlog) |
| [Kubernetes: Server-side apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/) | `--server-side`, field ownership, conflicts |
| [kubectl diff](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_diff/) | Exit codes in the CRD check |