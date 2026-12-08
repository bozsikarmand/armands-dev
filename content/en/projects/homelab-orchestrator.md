---
title: "Homelab Orchestrator"
type: projects
url: /en/projects/homelab-orchestrator/
---
A self-hosted web application for running infrastructure on my own hardware.
An operator adds a hypervisor host, the system hardens it, and services are
then deployed from a catalogue in the web UI. Each deployment creates virtual
machines or containers, sets up DNS and ingress, and stores the generated
credentials in a secret store.

The code is private, because the platform may become a product. The
architecture, the decisions and the CI pipeline are described in the public
[homelab-architecture](https://gitlab.com/bozsikarmand/homelab-architecture)
repository; code access is available to reviewers on request.

## Architecture

- **Control plane:** a TypeScript monorepo (pnpm, Turborepo). React and Vite
  web UI, Express API, Prisma on PostgreSQL, and queued, cancellable jobs on
  Redis (BullMQ) for deployments, backups, rotations and scans.
- **Provisioning:** each deployment runs OpenTofu against the Proxmox API in
  its own workspace, then finishes the configuration over SSH with
  short-lived keys. Hosts and VMs are hardened with cloud-init and Ansible.
- **Catalogue:** 349 declarative service definitions. Most of them are
  imported container templates; the core services, such as GitLab, Keycloak,
  OpenBao, Traefik, Prometheus and the databases, are written by hand.
- **Ingress:** Cloudflare Tunnel and Access, Traefik inside.

## Decisions

Six Architecture Decision Records; the main ones:

- **Secrets are generated, not typed in.** They live in OpenBao (KV v2), and
  sensitive database columns are encrypted with OpenBao Transit. The
  orchestrator never uses the root token. Each VM has its own AppRole and an
  agent that can read only its own secrets.
- **Two sign-in modes, one session.** Local accounts (argon2, optional TOTP)
  and Keycloak OIDC both end in the same httpOnly-cookie session; refresh
  tokens are stored hashed, and MFA is a separate step with a restricted
  token.
- **Multi-tenancy by organisation**, enforced in shared middleware and the
  repository layer, so routes and job handlers apply the same rules.
- **Disk encryption at install time.** Per-VM LUKS2 with a virtual TPM, set up
  during installation. Converting running VMs was tried first and dropped,
  because it kept surfacing new defects in a hand-built boot chain.

## Supply chain

The GitLab pipeline runs on self-hosted runners. Images are signed with
cosign and carry SLSA provenance, which a pipeline job verifies before
release. Keyless signing is not used, because the public signing authority
does not accept identity tokens from a self-hosted GitLab. Other gates: a
CycloneDX SBOM with a licence check, Trivy (fails on critical findings),
Semgrep, TruffleHog, a YARA malware scan and Renovate. Image builds and
signing run on a separate runner from the other jobs, so dependency
installation never runs on the machine that signs images.

## Tests

About 1,650 Vitest cases in the orchestrator, with coverage floors per
package, Playwright end-to-end tests against stubbed infrastructure, and
about 330 Python unit tests for the provisioning modules. A reviewer quick
start runs a demo stack on a laptop, with Proxmox and OpenBao stubbed.

## Public documentation

A publication gate scans the public repository against a deny list built
from the private repositories (addresses, host names, identifiers, secret
paths) and must report zero findings before anything is published.
