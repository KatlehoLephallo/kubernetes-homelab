# Calico (CNI)

Calico is the cluster's pod network. It's installed and managed only by the Ansible playbook below. Don't install or change it by hand.

| Item | Value |
|---|---|
| Playbook | `ansible/playbooks/cluster-nodes/install-calico.yml` |
| Version | `calico_version` in `ansible/inventory/group_vars/nodes.yml` (`v3.33.1`) |
| Values template | `ansible/playbooks/cluster-nodes/templates/calico-values.yaml.j2` |
| NetworkManager config | `ansible/playbooks/cluster-nodes/files/calico-networkmanager.conf` |
| IP pool | `10.244.0.0/16` (from the pod CIDR var in `group_vars/nodes.yml`) |
| Encapsulation | `VXLANCrossSubnet`, BGP disabled, outgoing NAT enabled |

Decisions and reasons are in the Calico ADR.

---

## What the playbook does

**Play 1: Prepare nodes for Calico** (`nodes`)
- Copies `calico-networkmanager.conf` to `/etc/NetworkManager/conf.d/calico.conf` so NetworkManager ignores Calico's interfaces (`cali*`, `vxlan.calico`). Reloads NetworkManager only when the file changes.

**Play 2: Install Calico** (`cp1`, with `KUBECONFIG=/etc/kubernetes/admin.conf`)
1. Installs Helm from Fedora's repos.
2. Renders the Calico CRD chart (`projectcalico.org.v3`) with `helm template`, and saves **only the CustomResourceDefinitions** to `/root/calico/calico-crds.yaml`. The chart's admission policies are left out because the tigera-operator owns them after install.
3. Runs `kubectl diff --server-side` on that file, then `kubectl apply --server-side` only if something differs.
4. Installs the `tigera-operator` Helm chart as release `calico` in namespace `tigera-operator`, using the values template. The operator then creates everything in `calico-system`.

The CRDs and the operator chart both use `calico_version`, so they always match.

**Requirements on the control machine:** the `kubernetes.core` collection from `ansible/collections/requirements.yml`.
**Requirements on cp1:** PyYAML for python3.14 (needed by the Helm module; included in cloud-init for new VMs).

📖 [Calico: Install with Helm](https://docs.tigera.io/calico/latest/getting-started/kubernetes/helm) · [Ansible: kubernetes.core.helm](https://docs.ansible.com/projects/ansible/latest/collections/kubernetes/core/helm_module.html) · [Calico: Installation API reference](https://docs.tigera.io/calico/latest/reference/installation/api) (fields in the values template)

---

## Run

From the repo root on the control machine:

```bash
ansible-galaxy collection install -r ansible/collections/requirements.yml
ansible-playbook ansible/playbooks/cluster-nodes/install-calico.yml
```

Run the playbook twice. The second run must show `changed=0`.

**To upgrade:** check the release notes and that the new version supports the cluster's Kubernetes version, change `calico_version`, then run the playbook.

📖 [Calico: Release notes](https://docs.tigera.io/calico/latest/release-notes/) · [Calico: System requirements](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements)

---

## Verify

On cp1:

| Check | Command | Expected |
|---|---|---|
| Operator health | `kubectl get tigerastatus` | All rows `AVAILABLE True`, `DEGRADED False` |
| Calico pods | `kubectl get pods -n calico-system -o wide` | All `Running` and fully ready |
| Operator | `helm list -n tigera-operator` | Release `calico`, `deployed` |
| Nodes | `kubectl get nodes` | All `Ready` |
| CoreDNS | `kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide` | `Running`, with `10.244.x.x` IPs |
| IP pool | `kubectl get ippools.projectcalico.org -o wide` | `10.244.0.0/16`, VXLAN `CrossSubnet`, IPIP `Never`, NAT `true` |

`calico-node`, `calico-typha` and `tigera-operator` show the node IP, not a pod IP. That's normal: they use the host network.

📖 [Calico: Overlay networking](https://docs.tigera.io/calico/latest/networking/configuring/vxlan-ipip) (what `CrossSubnet` means in the IP pool output)

---

## Troubleshooting

### Start here

```bash
kubectl get tigerastatus
kubectl get pods -n calico-system -o wide
kubectl logs -n tigera-operator deploy/tigera-operator --tail=50
```

📖 [Calico: Troubleshooting](https://docs.tigera.io/calico/latest/operations/troubleshoot/troubleshooting)

### Pod networking broke after a reboot or NetworkManager restart

```bash
ansible nodes -a "cat /etc/NetworkManager/conf.d/calico.conf"
```

If the file is missing, re-run the playbook.

### Pods on different hypervisors can't reach each other

Test whether the hypervisor firewall forwards VXLAN (UDP 4789) without NAT. On kvm2:

```bash
sudo tcpdump -ni virbr-k8s -c 1 udp port 4789
```

On worker1:

```bash
python3.14 -c "import socket; socket.socket(socket.AF_INET, socket.SOCK_DGRAM).sendto(b'test', ('10.10.2.10', 4789))"
```

| tcpdump shows | Meaning |
|---|---|
| `10.10.1.11.<port> > 10.10.2.10.vxlan` | ✅ Firewall OK, so look at Calico |
| Source `192.168.18.201` / `.202` | ❌ Hypervisor is NATing it (check `k8s-vm-nat`) |
| Nothing | ❌ Blocked (check the firewalld policies) |

Repeat in reverse: tcpdump on kvm1, send from cp1 to `10.10.1.11`. `VXLAN (invalid)` is expected for the test packet.

### Small requests work but large transfers hang

Likely MTU. Check what Calico picked: `ip link show vxlan.calico`.

### CRD check fails with rc=2 and "conflict with operator"

Something in `/root/calico/calico-crds.yaml` is owned by the operator. The file should contain only CRDs:

```bash
grep '^kind:' /root/calico/calico-crds.yaml | sort | uniq -c
```

Don't use `--force-conflicts`: it fights the operator on every run.

📖 [Kubernetes: Server-side apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)

### Helm task fails with "No module named yaml"

PyYAML is missing for python3.14 on cp1.

### Warnings you can ignore

| Warning | Why |
|---|---|
| `'status.values' return value is deprecated` | Comes from inside the Helm module; the playbook doesn't use it |
| `Install helm diff >= 3.4.1 for better results` | Change detection compares chart version and values only. Fine while all changes go through git. |
| CRDs already exist (Helm) | The operator chart includes CRDs the playbook already applied. Helm skips them. |