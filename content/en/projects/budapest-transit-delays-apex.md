---
title: "Budapest Transit Delays: Oracle APEX edition"
type: projects
url: /en/projects/budapest-transit-delays-apex/
---
Budapest Transit Delays, built so that everything runs inside one
Oracle 26ai database: the collector, the processing, the storage and the web
app. There is no separate application server that could fail.

## How it works

Scheduler jobs inside the database do all the work:

| Job | Runs | Does |
|---|---|---|
| `KFG_FETCH_RT` | every minute | fetches the BKK GTFS-Realtime feeds with `UTL_HTTP` into a raw BLOB table |
| `KFG_PARSE_RT` | every minute | decodes the protobuf payload with a PL/SQL decoder into processed tables |
| `KFG_FETCH_STATIC` | daily | loads the static GTFS timetable |
| `KFG_BUILD_METRICS` | hourly | builds the reliability metrics |
| `KFG_PROBE_APIS` | every 15 min | records API health |
| `KFG_DIGEST` | daily | writes a daily digest and sends a push notification |

The APEX app has 9 pages (overview, line, map, analysis, comparison,
calendar, data quality and more) and an AI assistant that answers questions
over the live data.

## Decisions

- **Raw and processed data are kept apart**: if parsing fails, everything can
  be rebuilt from the raw payloads.
- **Deduplication** at feed level (unique key, check before fetch) and at
  parse level, so the same data cannot be loaded twice.
- **Fault tolerance**: a failed fetch never stops the collector; every call is
  logged, gaps are visible, and a watchdog restarts collection when needed.
- **Retention** keeps raw data for hours and aggregates forever, so the 20 GB
  Always Free limit lasts for months.
- **Reliability score instead of "minutes late"**: median, P90 and the share
  over 5 minutes, so one stuck vehicle cannot distort a whole line; on
  frequent lines the irregularity of headways is measured instead, as extra
  waiting time.

## Evidence

- 64 automated PL/SQL tests for the core logic (protobuf decoding, delay
  calculation, deduplication, aggregation).
- A data-quality page shows that collection runs without gaps.
- The whole system runs locally in containers (Oracle 26ai Free, ORDS, APEX
  26.2) with synthetic demo data and no external calls.

The Laravel version of the same project is the subject of the
[accessibility case study](/en/projects/budapest-transit-delays-a11y/); the Cloudflare
version is [Budapest Transit Delays v3](/en/projects/budapest-transit-delays-v3/).

How changes to this app are released and tested, from git to an empty
database, is shown in [SQLcl Projects and CI/CD](/en/projects/budapest-transit-delays-sqlcl/).
