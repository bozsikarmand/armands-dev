---
title: "Budapest Transit Delays: ASP.NET Core edition"
type: projects
url: /en/projects/budapest-transit-delays-aspnet/
---
A port of the [Laravel transit delay tracker](/en/projects/budapest-transit-delays-a11y/)
to ASP.NET Core on .NET 11. The goal is full parity: the same collection logic,
metrics, nine pages, URLs and CSV exports, so the two versions can be checked
against each other.

## Architecture

| Part | Choice | Reason |
|---|---|---|
| Collector | `BackgroundService` scheduler in a separate worker | Replaces the Laravel scheduler and queue worker. A lock per job prevents overlapping runs. |
| Feed decoding | Own protobuf reader for GTFS-Realtime | Small, no generated code, and unit-tested against hand-built messages. |
| Web | Blazor static server-side rendering | Server-rendered HTML like Blade. No WebSocket circuit and no WebAssembly download. |
| Data access | Dapper and hand-written SQL | The metrics are SQL-heavy. The queries stay readable and close to the Laravel version. |
| Database | PostgreSQL 17, embedded SQL migrations | Bulk loads of the static GTFS use binary `COPY`. An advisory lock lets the web app and the worker migrate safely at the same start. |
| Notifications | ntfy and Web Push | Web Push encryption (aesgcm) and VAPID signing are implemented on .NET's own crypto APIs. |

## What changed on the way

The port is not a line-by-line copy. Where the original looped in PHP, the .NET
version uses one SQL statement: the forecast, the trip map and the scheduled
aggregates are single `INSERT … SELECT` statements. The results stay the same.

Some behaviour changed on purpose:

- A day runs from Budapest midnight to the next Budapest midnight, so a day at a
  DST change has 23 or 25 hours. The Laravel version used a fixed 24 hours.
- Hourly medians of zero are kept. Laravel dropped them only on SQLite, so the
  PostgreSQL behaviour is the reference.
- The language choice is stored in a cookie, not in a server session.

## Tests

98 tests, unit and feature tests together. The feature tests run against a real
PostgreSQL that Testcontainers starts for each test run. They cover feed
parsing, the GTFS loader, every metric, predictions, Web Push encryption, demo
data, all pages in both languages, CSV exports and the legacy redirects. The
build treats warnings as errors, with the .NET analysers at the recommended
level.

## Running it

One Dockerfile builds two images, the web UI and the worker. `docker compose
--profile app up -d` starts PostgreSQL, the collector and the UI. The
containers restart on their own, so collection continues after a reboot. There
is no public instance yet.
