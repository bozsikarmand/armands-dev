---
title: "Késésfigyelő: Oracle APEX-változat"
type: projects
url: /hu/projects/budapest-transit-delays-apex/
---
A budapesti közösségi közlekedés késésfigyelője úgy építve, hogy minden egyetlen
Oracle 26ai adatbázison belül fusson: a gyűjtő, a feldolgozás, az adattárolás
és a webes felület is. Nincs külön alkalmazásszerver, amely kieshetne.

## Hogyan működik

Az adatbázison belüli ütemezett jobok végzik a munkát:

| Job | Gyakoriság | Feladat |
|---|---|---|
| `KFG_FETCH_RT` | percenként | `UTL_HTTP`-vel letölti a BKK GTFS-Realtime feedjeit egy nyers BLOB-táblába |
| `KFG_PARSE_RT` | percenként | PL/SQL dekóderrel feldolgozza a protobuf-adatot |
| `KFG_FETCH_STATIC` | naponta | betölti a statikus GTFS-menetrendet |
| `KFG_BUILD_METRICS` | óránként | elkészíti a megbízhatósági mutatókat |
| `KFG_PROBE_APIS` | 15 percenként | rögzíti az API-k állapotát |
| `KFG_DIGEST` | naponta | napi összefoglalót ír és push értesítést küld |

Az APEX-app 9 oldalas (áttekintő, vonal, térkép, elemzés, összehasonlítás,
naptár, adatminőség és mások), és egy AI-asszisztens válaszol az élő adatokról.

## Döntések

- **A nyers és a feldolgozott adat külön van**: ha a feldolgozás hibázik, a
  nyers adatból minden újraépíthető.
- **Deduplikáció** feed-szinten (egyedi kulcs, ellenőrzés letöltés előtt) és
  feldolgozási szinten, így ugyanaz az adat kétszer nem tölthető be.
- **Hibatűrés**: egy kiesett lekérdezés sosem állítja le a gyűjtőt; minden
  hívás naplózva van, a lyukak kimutathatók, és egy felügyeleti folyamat szükség esetén
  újraindítja a gyűjtést.
- **Retenció**: a nyers adat órákig, az aggregátumok véglegesen maradnak meg,
  így a 20 GB-os Always Free keret hónapokra elég.
- **Megbízhatósági pontszám a „hány perc késés” helyett**: medián, P90 és az
  5 percnél nagyobb késések aránya, így egy elakadt jármű nem torzítja az egész
  vonal képét; sűrű vonalon a követési szabálytalanságot mérem, plusz
  várakozási percben.

## Bizonyítékok

- 64 automatizált PL/SQL-teszt a kulcslogikára (protobuf-dekódolás,
  késésszámítás, duplikátumszűrés, aggregálás).
- Az adatminőség-oldal mutatja, hogy a gyűjtés megszakítás nélkül fut.
- A teljes rendszer helyben, konténerekben is fut (Oracle 26ai Free, ORDS,
  APEX 26.2) szintetikus demóadattal, külső hívások nélkül.

Ugyanennek a projektnek a Laravel-változata az
[akadálymentességi esettanulmány](/hu/projects/budapest-transit-delays-a11y/) tárgya; a
Cloudflare-változat a [Késésfigyelő v3](/hu/projects/budapest-transit-delays-v3/).

Az app változtatásainak kiadását és tesztelését a gittől az üres adatbázisig
az [SQLcl Projects és CI/CD](/hu/projects/budapest-transit-delays-sqlcl/) oldal mutatja be.
