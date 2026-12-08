---
title: "Nexus: modular business platform (prototype)"
type: projects
url: /en/projects/nexus/
---
A prototype platform for small organisations that run on volunteers and
shifts. It started as a Laravel 12 + React 19 app for one organisation and is
being moved into a modular, multi-tenant Oracle APEX application, where each
organisation gets only the modules it uses. The code is private.

## From one app to a platform

The original app (Laravel 12, React 19, Laravel Reverb for WebSockets)
covered one organisation's front-of-house staff: performances, sign-ups,
assignments and hours. The same building blocks (users, roles, rotas, hours,
notifications) are needed by other small organisations too, so the port to
APEX was designed as a platform with modules instead of a copy of one app.

## Architecture

- **Three schemas:** `LIB` for shared tables (users, sessions, events, RBAC,
  tenants, modules, configuration), `NXS` for the domain tables, and a parsing
  schema for the APEX workspace.
- **Multi-tenancy:** every table is filtered by tenant; each tenant has its
  own set of enabled modules.
- **RBAC:** permissions grouped into roles in a PL/SQL package, with
  authorisation schemes per module.
- **One app per module:** core, MFA, identity and access management,
  messaging, central login and each business module are separate APEX
  applications that share the session, with one "Modules" menu across them.
- **Source in Git:** the apps are kept in APEXlang, the textual APEX format
  (built on APEX 26.2), so every change is a reviewable diff.

## Modules

- **Shifts and staff:** venues, performances, sign-ups, assignments with
  roles, hours and hours reports, temporary assignments, a calendar, GDPR
  consent and anonymisation, web push notifications with per-user settings,
  a REST API on ORDS, Hungarian and English UI, light and dark theme. A
  scheduler job imports the season's programme from the venue's public JSON
  API with `JSON_TABLE`; it replaced HTML scraping, which was fragile.
- **Animal transport:** volunteers, transports and rescue centres, with
  route times from OSRM (cached for an hour, with a straight-line fallback),
  shortest paths, alternative routes and Nominatim geocoding. It continues
  the [Ambulanc](/en/projects/ambulanc/) idea.
- **MFA:** TOTP, e-mail codes and 8 recovery codes, with a per-user method
  order and e-mail as the fallback.
- **Invoicing:** screens only so far; no connection to the tax authority's
  API yet.

## Decisions

- **Never write to APEX's internal tables.** Changes go through the export
  format and the APEX APIs, because direct DML bypasses APEX's own handling,
  such as encryption.
- **Pitfalls are written down.** Each repository keeps a numbered list of the
  APEX traps found during the port, so they are not found twice.

## Status

A prototype. There is no automated test suite; the apps were checked with
Playwright walkthroughs. Deployment is a GitLab CI job on a self-hosted
runner.
