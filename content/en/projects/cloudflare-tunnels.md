---
title: "Cloudflare Tunnel ingress"
type: projects
url: /en/projects/cloudflare-tunnels/
---
The homelab's web interfaces are published through Cloudflare Tunnel. No
inbound port is open on the network edge, and the home connection's IP
address is not in any DNS record.

## How it works

- **An edge VM** runs `cloudflared` as a systemd service. It keeps an
  outbound connection to Cloudflare; requests come back through it to
  Traefik inside the network.
- **DNS** records point to the tunnel, not to an IP address. The
  [Homelab Orchestrator](/en/projects/homelab-orchestrator/) creates the record
  and the tunnel route when it deploys a service.
- **Cloudflare Access** sits in front of the admin interfaces (the
  orchestrator, Argo CD, Grafana, OpenBao, GitLab and others): an e-mail
  allow list with one-time PINs and 24-hour sessions. For the identity
  provider only the admin console is protected, so that sign-in endpoints
  stay reachable for the applications.
- **Everything else**, such as SSH, the container registry and the
  databases, is reachable only over WireGuard or through a jump host, with
  key-only SSH.

## Why

A home network should not accept connections from the internet. The tunnel turns ingress into an outbound connection, and
Access adds an identity check before a request reaches any service.
