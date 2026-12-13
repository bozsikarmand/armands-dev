---
title: "Késésfigyelő: ASP.NET Core-változat"
type: projects
url: /hu/projects/budapest-transit-delays-aspnet/
---
A [Laravel-es késésfigyelő](/hu/projects/budapest-transit-delays-a11y/) portja
ASP.NET Core-ra, .NET 11-en. A cél a teljes egyezés: ugyanaz a gyűjtési logika,
ugyanazok a mutatók, a kilenc oldal, az URL-ek és a CSV-exportok, így a két
változat egymással ellenőrizhető.

## Felépítés

| Rész | Választás | Indok |
|---|---|---|
| Gyűjtő | `BackgroundService`-ütemező külön workerben | A Laravel-ütemező és queue worker helyett. Feladatonkénti zár akadályozza meg az átfedő futásokat. |
| Feed-dekódolás | Saját protobuf-olvasó a GTFS-Realtime-hoz | Kicsi, nincs generált kód, kézzel épített üzenetekkel egységtesztelve. |
| Web | Blazor statikus szerveroldali renderelés | Szerveren renderelt HTML, mint a Blade. Nincs WebSocket-kapcsolat és WebAssembly-letöltés. |
| Adatelérés | Dapper és kézzel írt SQL | A mutatók SQL-nehezek. A lekérdezések olvashatók maradnak és közel a Laravel-változathoz. |
| Adatbázis | PostgreSQL 17, beágyazott SQL-migrációk | A statikus GTFS tömeges betöltése bináris `COPY`. Advisory lock miatt a webapp és a worker egyszerre indulva is biztonságosan migrál. |
| Értesítések | ntfy és Web Push | A Web Push titkosítása (aesgcm) és a VAPID-aláírás a .NET saját kriptográfiai API-jaira épül. |

## Mi változott közben

A port nem soronkénti másolat. Ahol az eredeti PHP-ban ciklust futtatott, ott a
.NET-változat egyetlen SQL-utasítást használ: az előrejelzés, a járattérkép és a
menetrendi aggregátumok egy-egy `INSERT … SELECT` utasítással készülnek. Az
eredmény ugyanaz.

Néhány viselkedés szándékosan változott:

- Egy nap budapesti éjféltől a következő budapesti éjfélig tart, így az
  óraátállítás napja 23 vagy 25 órás. A Laravel-változat fix 24 órát használt.
- A nulla értékű órás mediánok megmaradnak. A Laravel csak SQLite-on dobta el
  őket, ezért a PostgreSQL-es viselkedés a mérvadó.
- A nyelvválasztás sütiben tárolódik, nem szerveroldali sessionben.

## Tesztek

98 teszt, egység- és funkcionális tesztek együtt. A funkcionális tesztek valódi
PostgreSQL ellen futnak, amelyet a Testcontainers minden futáshoz elindít.
Lefedik a feed feldolgozását, a GTFS-betöltőt, minden mutatót, az
előrejelzéseket, a Web Push titkosítását, a demóadatot, minden oldalt mindkét
nyelven, a CSV-exportokat és a régi URL-ek átirányítását. A fordítás a
figyelmeztetéseket hibának veszi, a .NET-analizátorok az ajánlott szinten futnak.

## Futtatás

Egy Dockerfile két image-et épít: a webes felületet és a workert. A `docker
compose --profile app up -d` elindítja a PostgreSQL-t, a gyűjtőt és a felületet.
A konténerek maguktól újraindulnak, így a gyűjtés gépújraindítás után is
folytatódik. Nyilvános példány még nincs.
