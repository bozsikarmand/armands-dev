---
title: "apex-mcp"
type: projects
url: /en/projects/apex-mcp/
---
My fork of an open-source MCP server that builds and changes Oracle APEX 24.2
applications from an AI client. The server and almost all of its code come
from the upstream author (MIT licence). My part is a fix that makes it work
with a self-hosted database, and a security audit.

## What the server does

It creates applications, pages, regions, items, dynamic actions, charts and
shared components by generating and running the same `wwv_flow_imp_page`
PL/SQL calls that APEX's own import uses. The upstream README lists 86 tools
in 15 categories; the current code registers 120. Python, FastMCP and the
oracledb thin driver, so no Oracle Instant Client is needed. It speaks stdio,
streamable HTTP and SSE.

## My changes

- **Self-hosted Oracle.** Upstream expected Oracle Autonomous Database with an
  mTLS wallet. The wallet is now optional, so the server also runs against a
  local Oracle Free database, such as my
  [Oracle APEX developer environment](/en/projects/oracle-apex-dev/).
- **No ping in `is_connected()`.** Idle TCP connections were closed by the
  network, the ping then reported "disconnected" and blocked callers. The
  check no longer pings; a query reconnects when it needs to.

## The security audit

The `audit/` folder holds an inventory, a threat model, findings per area
and a remediation plan. Overall maturity came out at 28.8%. The two critical
findings:

1. The HTTP and SSE transports have **no authentication**.
2. `apex_run_sql` runs **arbitrary DML and DDL**.

High findings include generated PL/SQL that escapes only single quotes, a
single shared import session, and credentials kept in client configuration
files. The repository has no CI.

## Takeaway

The server is useful for routine APEX work on a local development database.
The audit shows what it would need before it could face a network: transport
authentication, a narrower SQL tool and proper escaping in generated code.
