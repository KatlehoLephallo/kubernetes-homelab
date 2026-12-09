# Kubernetes Homelab

This repo contains all of the configuration and documentation for my Kubernetes homelab.

The step-by-step procedures live in the [runbooks](docs/runbooks/). This page explains what I built and why.

## Why I built this

I work in Linux operations, and before that I spent time supporting developers on Kubernetes and OpenShift. I've worked with clusters day to day, but I wanted to understand what's underneath them: how the nodes are prepared, how the control plane starts, and how pods get their network.

So I'm building a cluster from scratch, on my own hardware. The homelab is where I can build things, break them, and rebuild them without worrying about anyone else's systems.

## Principles

I have a few principles that guide the choices I make for this homelab.

- Where it makes sense, I choose the tools I use at work, so the homelab makes me a better engineer there too
- Everything running in the cluster will be deployed through GitOps
- I aim to follow best practices in Ansible, deployment and security
- The goal is that the whole lab can be rebuilt from this repo, with no hand steps

## Hardware

I run everything on two mini PCs with KVM and libvirt on Fedora. The cluster itself runs in virtual machines on top of them. This lets me tear the whole cluster down and rebuild it without touching the hardware.

| Host | CPU | Memory | Disk | Role |
|---|---|---|---|---|
| kvm1 | AMD Ryzen AI 9 HX 370 (24 threads) | 32 GB | ~1 TB NVMe | Runs the worker VMs |
| kvm2 | AMD Ryzen 5 7640HS (12 threads) | 32 GB | ~1 TB NVMe | Runs the control plane VM |

## Network

This is the part that taught me the most before Kubernetes was even installed.

My plan was to put the VMs straight onto my home network with a bridge. But the mini PCs are too far from the router for a cable, so they're on Wi-Fi only, and bridging VMs over Wi-Fi doesn't work well. My ISP's router also doesn't let me add static routes.

So each host got its own routed network instead: 10.10.1.0/24 on kvm1 and 10.10.2.0/24 on kvm2. The two hosts route to each other's VM subnets directly, and firewalld on each host handles forwarding and NAT. That makes the hosts the security boundary for the VMs.

The full IP plan is in [network.md](docs/network.md).

## Cluster Provisioning

The VMs are built from a Fedora cloud image with Ansible and cloud-init. For a while I thought about learning Terraform for this part, but I went with Ansible as it is what I use at work. Terraform is still on my list.

I build the cluster with kubeadm, because I wanted to see every step instead of having a tool do it for me.

For the container runtime I chose CRI-O. It's the runtime OpenShift uses, and I work with OpenShift, so running it myself helps me understand the platform I support.

I first installed Kubernetes and CRI-O from their upstream repos. Then I found that Fedora ships its own versioned packages, so I switched to those and pinned them. They're excluded from normal updates, so they only change when I upgrade them on purpose.

For the pod network I use Calico in VXLAN CrossSubnet mode, installed with Helm. My nodes are on two different subnets, and this mode only wraps traffic in VXLAN when it crosses between them.

No workloads run on the control plane.

## Automation

Everything is driven by Ansible from my MacBook (control machine). I split the playbooks by what they target (the hypervisors or the cluster nodes), and each one does one job. That way I can run, test and fix them one at a time. When they start to grow, I'll turn them into roles.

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
    ├── hypervisors/
    └── cluster-nodes/
```

## Roadmap

The cluster is up, with all three nodes `Ready`. Here's what's next:

- [ ] Access the cluster from the control machine using tailscale
- [ ] Cluster add-ons: metrics-server, storage and ingress
- [ ] GitOps with Argo CD
- [ ] CI for the Ansible code
- [ ] Monitoring with Prometheus and Grafana

Some decisions are still open: which storage provisioner and ingress controller to use, and how to manage secrets. They'll get their own sections here once I've made them.