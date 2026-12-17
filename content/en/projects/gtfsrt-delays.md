---
title: "gtfsrt-delays"
type: projects
url: /en/projects/gtfsrt-delays/
---
A Go service that downloads GTFS Realtime feeds every minute and records how
late each route runs. It stores per-minute and per-hour statistics in SQLite
and serves them over HTTP, with Prometheus metrics. It is a port of the
[Budapest Transit Delays v3](/en/projects/budapest-transit-delays-v3/) collector, which runs as a
Cloudflare Worker.

## Why a port

The Worker's design follows the free tier: 10 ms of CPU per run, no memory
between runs and a daily write budget. It samples large feeds, looks up the
timetable in a second step and builds hourly percentiles from per-minute ones.
A long-running Go process has none of these limits, so it:

- decodes every entity of every feed;
- works out the delay of trips without a scheduled time in the same minute,
  straight from the GTFS zip;
- keeps the hour's observations in memory, so hourly median and p90 are exact;
- starts the service day at noon minus 12 hours, as GTFS defines it, which
  matters on the two days of a daylight saving change.

## How it works

Every minute the three feeds are downloaded in parallel and repeats are
skipped by their header timestamp. A one-pass decoder reads only the fields
the statistics need, including the scheduled times Budapest sends in the
realcity extension instead of the `delay` field. Trips without a scheduled
time are looked up in the static timetable, which is reloaded every night.
Per-route statistics and the fetch log are written in one transaction.

## Tests

- **Parity with the Worker:** a script runs the TypeScript decoder, aggregator
  and resolver on the same feeds; the Go output matches on a full Budapest
  snapshot (4.9 MB, 251 routes, 2980 trips resolved from the timetable).
- **Against the official GTFS Realtime bindings,** field by field.
- Fuzzing, race detector, staticcheck, govulncheck; end-to-end tests run the
  minute loop against a local server and query the API. Coverage is about 82%.

## Performance

| Decoding the 4.9 MB feed | Time | Memory | Allocations |
|---|---|---|---|
| this decoder | 20–23 ms | 1.3 MB | 43,000 |
| generated bindings | 69 ms | 46.7 MB | 1,380,000 |

A live minute against the Budapest feeds took 240 ms, most of it the download.
The Docker image is 27 MB (distroless, non-root).

## Limits

One process and one SQLite file. After a restart, the running hour is rebuilt
from the minutes seen since.

The same feeds, converted to the European NeTEx and SIRI standards, are shown in
[GTFS to NeTEx and SIRI](/en/projects/budapest-transit-delays-siri-netex/).

## Credits

Built with Claude Code. I designed the port and reviewed every change.
