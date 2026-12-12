---
title: "Budapest Transit Delays v3"
type: projects
url: /en/projects/budapest-transit-delays-v3/
---
A real-time delay tracker for Budapest's public transit, the third
incarnation of a project that keeps coming back better. It collects the BKK
GTFS-RT feeds (TripUpdates, VehiclePositions, Alerts) every minute and turns
them into per-line delay statistics: which lines run late, when and where.

## Third time's the charm

- **v1**: Oracle APEX application
- **v2**: Laravel + SQLite rebuild
- **v3**: Cloudflare-native: everything runs on the free tier, 0 Ft/month
  maintenance cost

The collector philosophy survived every rewrite: deduplicate, keep a
minute-level record, rebuild the statistics from it.

Every minute the collector fetches the three feeds in parallel and skips
repeats by their `feed_timestamp` (recorded in D1). It decodes them in memory;
on large TripUpdates feeds it decodes a rotating sample of entities, so every
run stays within the 10 ms Workers CPU limit. Trips without a scheduled time
are resolved in the same minute from a static timetable artifact kept in KV.
Each minute becomes one digest row in D1, written with the fetch log and the
heartbeat; hourly and daily statistics are rolled up from the digests in SQL.
Frequent writes go to D1, not KV, because KV allows only 1,000 writes a day.

## The free tier, pushed but not over

| Resource | Free limit | v3 usage |
|---|---|---|
| Workers requests | 100,000/day | 1,440 cron runs/day + API (mostly served from cache) |
| Workers CPU | 10 ms/invocation | rotating sampling on large TripUpdates feeds; hourly rollups in SQL |
| D1 writes | 100,000 rows/day | ~45–50k rows/day (measured) |
| D1 storage | 500 MB/database | ~150 MB; `line_day` grows ~4 MB/year |
| KV writes | 1,000/day | <100/day |
| KV reads | 100,000/day | ~3k/day |

## A BKK quirk nobody documents

BKK does **not** populate the GTFS-RT `delay` field, and only ~14% of
stop-time-updates carry a schedule anchor (in the realcity extension, field
1006). The delay is therefore computed as *estimated departure − scheduled
departure*, resolving trip anchors against the static GTFS feed. The
offline-tested resolver solves 99.8% of trips.

## Go port

[gtfsrt-delays](/en/projects/gtfsrt-delays/) is the same collector as a
long-running Go service, without the free-tier limits; tests check that both
give the same numbers.

## Live

The collector's status page is already live with per-minute uptime boxes and
top-delayed lines. The full 9-page Astro frontend arrives in phase 4.
