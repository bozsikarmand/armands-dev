---
title: "Homelab Kubernetes cluster"
type: projects
url: /en/projects/homelab-k3s/
---
A single-node k3s cluster with Argo CD, deployed as one service of the
[Homelab Orchestrator](/en/projects/homelab-orchestrator/). It is the GitOps
part of the homelab: what runs on it is declared in Git and kept in sync by
Argo CD.

## How it is built

- **One VM**, provisioned by OpenTofu on Proxmox like any other service,
  with full-disk encryption set up at install time and a virtual TPM.
- **k3s** from a pinned, checksum-verified binary, with its bundled Traefik
  turned off, because ingress is handled by the homelab's own Traefik and
  Cloudflare Tunnel.
- **Argo CD** at a pinned version from the upstream manifests.
- **Access:** the Argo CD UI is reachable only through Cloudflare Access.

## What runs on it

The first Argo CD application is **Falco**, runtime security monitoring,
installed from its Helm chart with automated sync, pruning and self-healing.
The other homelab services run as VMs or containers managed directly by the
orchestrator.

## A kernel detail

The default Oracle Linux 9 kernel (UEK) lacks iptables matches that k3s
needs, so the VM boots the Red Hat compatible kernel instead.
