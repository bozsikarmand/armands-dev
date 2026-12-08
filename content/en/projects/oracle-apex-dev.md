---
title: "Oracle APEX developer environment"
type: projects
url: /en/projects/oracle-apex-dev/
---
A containerised Oracle stack for PL/SQL and APEX development and training:
Oracle AI Database 26ai Free, APEX 24.2, ORDS 25.4, SQLcl and SQL*Plus, started
with one install script. It runs on Linux, macOS (Intel and ARM) and WSL2, and
is documented in English and Hungarian.

It is a development and training environment, not a production setup.

## What is in it

- **Docker Compose** with two services: the database and an Oracle Linux 9
  management container with ORDS, SQLcl and the client tools.
- **Reverse proxy:** Traefik by default, with Caddy or Nginx Proxy Manager as
  alternatives. ORDS runs standalone or on Tomcat.
- **Secrets:** passwords come from Bitwarden, Vaultwarden, Infisical, Podman
  secrets or manual entry, checked against a password policy.
- **PL/SQL library:** 12 `lib_*` packages (authentication, sessions, MFA,
  crypto, password, mail, logging and others) and numbered migrations.
- **AI tooling:** an SQLcl-based MCP server over `docker exec`, and Claude
  Code agents for APEX security review and PL/SQL tuning.
- **Deployment examples:** Proxmox VM provisioning with OpenTofu and
  cloud-init, SOPS/age, Cloudflare Tunnel, a Helm chart and production Compose
  files.

## Decisions

- **One command, then work.** `install.sh` builds and starts everything, with
  `--clean` and `--no-cache` for a fresh start.
- **No credentials on the command line.** A security pass replaced `eval` on
  secrets output, moved `CONNECT` into `/nolog` wrapper files so passwords stay
  out of the process list, restricted temporary SQL files to the owner, and
  moved the MFA encryption key into a configuration table.

## Limits

There is no test suite. CI builds the images and publishes them on version
tags.
