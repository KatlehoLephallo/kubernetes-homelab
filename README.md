# Kubernetes Homelab

This repo contains the configuration and documentation for my Kubernetes homelab: two mini PCs running KVM, three virtual machines, and a cluster built with kubeadm. Everything is provisioned with Ansible.

## Why I built this

I work in Linux operations, and before that I spent time supporting developers on Kubernetes and OpenShift. I've used clusters a lot, but I wanted to understand what's underneath them: how the nodes are prepared, how the control plane starts, and how pods get their network.

So I'm building a cluster from scratch, the hard way, on my own hardware. The homelab is where I can build things, break them, and rebuild them without worrying about anyone else's systems.

## Principles

- Where it makes sense, I choose the tools I use at work, so the homelab makes me a better engineer there too.
- Everything running in the cluster will be deployed through GitOps.
- I aim to follow best practices in Ansible, deployment and security.
- The goal is that the whole lab can be rebuilt from this repo, with no hand steps.

## Hardware

Two mini PCs, both running Fedora with KVM and libvirt.

| Host | CPU | Memory | Disk | Role |
|---|---|---|---|---|
| kvm1 | AMD Ryzen AI 9 HX 370 (24 threads) | 32 GB | ~1 TB NVMe | Runs the worker VMs |
| kvm2 | AMD Ryzen 5 7640HS (12 threads) | 32 GB | ~1 TB NVMe | Runs the control plane VM |

## Network

Both mini PCs are too far from the router for a cable, so they're on Wi-Fi only. Bridging VMs onto a Wi-Fi network doesn't work well, so I couldn't put the VMs directly on my home network.

Instead, each host has its own routed libvirt network:

| Host | VM subnet | VMs |
|---|---|---|
| kvm1 | 10.10.1.0/24 | worker1, worker2 |
| kvm2 | 10.10.2.0/24 | cp1 |

My ISP router doesn't let me add static routes, so the hosts route to each other's VM subnets directly. firewalld on the hosts handles forwarding and NAT, and acts as the security boundary for the VMs.

```mermaid
flowchart LR
    router[Home router]
    subgraph kvm1
        w1[worker1]
        w2[worker2]
    end
    subgraph kvm2
        cp1[cp1]
    end
    router -- Wi-Fi --- kvm1
    router -- Wi-Fi --- kvm2
    kvm1 <-- static routes --> kvm2
```

The full IP plan is in [network.md](docs/network.md).

## Cluster

- **Nodes:** Fedora cloud images, created with Ansible and set up on first boot with cloud-init.
- **Installer:** kubeadm. I wanted to see each step of building a cluster, not have a tool hide it.
- **Container runtime:** CRI-O. It's the runtime OpenShift uses, and I work with OpenShift, so running it myself helps me understand what's underneath the platform I support.
- **Pod network:** Calico in VXLAN CrossSubnet mode, installed with Helm. My nodes are on two different subnets, and this mode only wraps traffic in VXLAN when it crosses between them.
- **Control plane:** no workloads run on the control plane node.
- **Versions:** Kubernetes and CRI-O come from Fedora's own packages and are pinned, so they only change when I decide to upgrade.

## Automation

Ansible runs from my MacBook, the control machine. Playbooks are split by what they target (the hypervisors or the cluster nodes), and each playbook does one job, so I can run, test and fix them one at a time.

```
ansible.cfg
ansible/
├── inventory/
├── collections/
└── playbooks/
    ├── hypervisors/
    └── cluster-nodes/
docs/
└── runbooks/
```

## Documentation

- [Runbooks for the hypervisors](docs/runbooks/hypervisors/)
- [Runbooks for the cluster nodes](docs/runbooks/cluster-nodes/)
- [Network and IP plan](docs/network.md)

## Roadmap

**Done**

- [x] Hypervisors, routed VM networks and firewall rules
- [x] Cluster VMs created with Ansible and cloud-init
- [x] Node preparation: kernel settings, CRI-O and Kubernetes packages
- [x] Control plane bootstrapped with kubeadm
- [x] Calico pod network
- [x] Worker nodes joined

**Next**

- [ ] Cluster add-ons: metrics-server, storage, ingress
- [ ] GitOps with Argo CD
- [ ] CI for the Ansible code
- [ ] Monitoring with Prometheus and Grafana
- [ ] Cluster upgrade

**Not decided yet**

- Storage provisioner
- Ingress controller
- How secrets are managed
