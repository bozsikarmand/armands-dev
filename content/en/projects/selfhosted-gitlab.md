---
title: "Self-hosted GitLab"
type: projects
url: /en/projects/selfhosted-gitlab/
---
GitLab CE with its own runners and container registry, deployed as a
catalogue service of the [Homelab Orchestrator](/en/projects/homelab-orchestrator/).
The orchestrator's own pipeline (tests, image builds, signing) runs on it.

## Set-up

- **GitLab CE** on a dedicated VM in rootless Podman, with single sign-on
  through Keycloak and the built-in container registry.
- **Two runners:** a general runner for validation jobs, and a separate build
  runner that only builds, scans and signs images. Job tags keep the two sets
  apart, so installing dependencies never happens on the machine that holds
  the signing key.
- **Access:** the web UI goes through Cloudflare Access; the registry and SSH
  git access are available only over the VPN.
- **Backups:** a scheduled `gitlab-backup` with local retention (7 days by
  default) and an optional encrypted off-site copy with restic.

## Why self-hosted

The pipeline signs container images. With the build and signing jobs on my
own runners, the signing key never leaves my infrastructure. The
trade-off: keyless cosign signing does not work, because the public signing
authority does not accept identity tokens from a self-hosted GitLab, so
images are signed with a managed key pair.

The public repositories on this site are still hosted on gitlab.com, with
GitHub as a mirror.
