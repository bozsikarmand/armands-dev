---
title: "openportal: self-hosted low-code platform"
type: projects
url: /en/projects/openportal/
---
A metadata-driven, APEX-style low-code platform built on open-source components: the
engine is PL/pgSQL in PostgreSQL 16, a thin FastAPI layer is the HTTP
adapter, and MIT-licensed JavaScript is the editor. It is the PostgreSQL
counterpart of [BlockPortal](/en/projects/blockportal/): the same "pages are
rows, one engine renders them" design, without an Oracle licence. The code is
private.

## The problem

Oracle APEX shows how far an "everything in the database" design can go, but
its licence cost puts many people off. openportal tests whether the same
architecture holds on open-source components, without an Oracle
licence.

## What it does

A visitor sees a finished sample intranet. A developer account can reshape
any page in the browser: add blocks, drag them, change their settings,
publish a new version, and restore an old one in one click. A new block type
is one PL/pgSQL function.

- **Reporting blocks:** an interactive report (search, filters, sorting,
  aggregates, saved reports, CSV download, state in the URL), cards, charts,
  facets and a calendar.
- **Data entry:** forms limited to an allow-list of tables, lists of values,
  and an editable grid that detects lost updates with row checksums.
- **Platform:** roles, CSV import, computed columns, row history, a workflow
  engine, HMAC-signed webhooks, app export and import, theme settings, audit
  browser, English and Hungarian UI.
- **REST API v1** with scoped API keys stored as HMAC hashes.
- **Deployment options:** Docker Compose, managed PostgreSQL or a VPS, and a
  PHP adapter for shared hosting; an optional PDF service with headless
  Chromium; a CLI for Git-based releases.

## Decisions

- **The engine lives in the database.** Rendering a page is one round trip,
  and the HTTP layer holds no business rules, so it can be replaced without
  changing the product.
- **Row-Level Security for tenants**, not application discipline: every
  tenant table has forced RLS policies, so a bug in the API layer cannot leak
  another tenant's data.
- **Authentication in the database** through `SECURITY DEFINER` functions,
  with sliding sessions and a lockout after repeated failed logins.
- **A line-by-line port of the editor** from BlockPortal, to show that the
  architecture never depended on APEX. Porting the PL/SQL engine to PL/pgSQL
  hit three recurring differences: `a || NULL` is NULL in PostgreSQL,
  `DBMS_SQL` becomes `EXECUTE format()`, and Oracle JSON becomes `jsonb`.
- **Strict CSP**, no inline scripts.

## Tests and status

Two smoke suites run against the Compose stack: database tests as the
RLS-restricted application role, and end-to-end API tests using only the
Python standard library. Version 1 has deliberate limits, such as a flat
block list and page-level roles only.
