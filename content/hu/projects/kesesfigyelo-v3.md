---
title: "Késésfigyelő v3"
type: projects
url: /hu/projects/kesesfigyelo-v3/
---
A budapesti közösségi közlekedés valós idejű késésfigyelője, egy projekt
harmadik, immáron véglegesnek szánt megvalósítása. Percenként gyűjti a BKK
GTFS-RT feedjeit (TripUpdates, VehiclePositions, Alerts), és per vonal
mutatja meg: mikor és hol romlik el a menetrend.

## Harmadszorra sikerül

- **v1**: Oracle APEX alkalmazás
- **v2**: Laravel + SQLite újraépítés
- **v3**: Cloudflare-native: minden a free tieren fut, 0 Ft/hó fenntartási
  költség

A gyűjtő-szemlélet minden újraírást túlélt: nyers réteg + dedup + rebuild. A
collector percenként letölti a feedeket, `feed_timestamp` alapján deduplikál,
a nyers payloadot KV-ba teszi (3 óra TTL), a metaadatokat pedig D1-be
batch-eli (`fetch_log` + `heartbeat`). A szeletelt parse-lánc tiszteli a
10 ms-es Workers CPU-limitet: csúcsidőben egyszerűen a következő perces
tickben folytatódik.

## A free tier kihasználva, de túl nem lépve

| Erőforrás | Free limit | A v3 fogyasztása |
|---|---|---|
| Workers request | 100 000/nap | napi 1440 cron-futás + API (többnyire gyorsítótárból) |
| Workers CPU | 10 ms/invocation | forgó mintavétel a nagy TripUpdates-feedeken; órás összesítés SQL-ben |
| D1 írás | 100 000 sor/nap | ~45–50 ezer sor/nap (mérve) |
| D1 tárhely | 500 MB/adatbázis | ~150 MB; a `line_day` évente ~4 MB-tal nő |
| KV írás | 1000/nap | <100/nap |
| KV olvasás | 100 000/nap | ~3 ezer/nap |

## Egy BKK-sajátosság, amit senki nem dokumentál

A BKK **nem tölti ki** a GTFS-RT `delay` mezőt, és az STU-k mindössze
~14%-ához küld menetrendi horgonyt a realcity kiterjesztésben (1006-os
mező). A késés ezért: *becsült indulás − menetrendi indulás*, ahol a
trip-horgonyt a statikus GTFS-hez igazítva oldja fel a resolver; offline
teszten 99,8%-os feloldással.

## Go-port

A [gtfsrt-delays](/hu/projects/gtfsrt-delays/) ugyanez a gyűjtő folyamatosan
futó Go-szolgáltatásként, az ingyenes csomag korlátai nélkül; a tesztek
ellenőrzik, hogy a kettő ugyanazokat a számokat adja.

## Élőben

A collector státuszoldala már él: percdoboz, üzemidő, top késett vonalak;
a teljes 9 oldalas Astro frontend a 4. fázisban érkezik.
