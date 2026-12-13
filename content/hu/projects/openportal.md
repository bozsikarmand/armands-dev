---
title: "openportal: ingyenes, saját szerveren futó low-code platform"
type: projects
url: /hu/projects/openportal/
---
Metaadat-vezérelt, APEX-stílusú low-code platform nyílt forrású komponensekből: a motor
PL/pgSQL PostgreSQL 16-ban, egy vékony FastAPI-réteg a HTTP-adapter, a
szerkesztő MIT-licencű JavaScript. A [BlockPortal](/hu/projects/blockportal/)
PostgreSQL-es párja: ugyanaz az „az oldalak sorok, egy motor rendereli őket”
felépítés, Oracle-licenc nélkül. A kód privát.

## A probléma

Az Oracle APEX megmutatja, meddig vihető a „minden az adatbázisban”
felépítés, de sokakat eltántorít a licencköltsége. Az openportal azt
próbálja ki, megáll-e ugyanez az architektúra egy olyan stacken, amelyet
bárki ingyen futtathat.

## Mit tud

A látogató egy kész mintaintranetet lát. Fejlesztői fiókkal bármelyik oldal
átalakítható a böngészőben: blokkok hozzáadása, húzása, beállítása, új
verzió publikálása és egy régi visszaállítása egy kattintással. Egy új
blokktípus egyetlen PL/pgSQL-függvény.

- **Riportblokkok:** interaktív riport (keresés, szűrők, rendezés,
  összesítések, mentett riportok, CSV-letöltés, állapot az URL-ben),
  kártyák, diagramok, facetták és naptár.
- **Adatbevitel:** engedélylistára szűkített táblákra író űrlapok,
  értéklisták, és szerkeszthető rács, amely sor-ellenőrzőösszeggel veszi észre
  az elveszett módosításokat.
- **Platform:** szerepkörök, CSV-import, számított oszlopok, sorelőzmények,
  workflow-motor, HMAC-aláírt webhookok, app-export és -import,
  témabeállítások, auditnapló-böngésző, magyar és angol felület.
- **REST API v1** hatókörös API-kulcsokkal, HMAC-hash-ként tárolva.
- **Telepítési lehetőségek:** Docker Compose, menedzselt PostgreSQL vagy VPS,
  és PHP-adapter osztott tárhelyhez; opcionális PDF-szolgáltatás headless
  Chromiummal; parancssori eszköz Git-alapú kiadásokhoz.

## Döntések

- **A motor az adatbázisban él.** Egy oldal renderelése egyetlen kör, a
  HTTP-réteg nem tartalmaz üzleti szabályt, így a termék változása nélkül
  cserélhető.
- **Row-Level Security a bérlőkhöz**, nem alkalmazásszintű fegyelem: minden
  bérlős táblán kikényszerített RLS-szabály van, így egy API-rétegbeli hiba
  sem szivárogtathatja ki egy másik bérlő adatait.
- **Hitelesítés az adatbázisban**, `SECURITY DEFINER` függvényekkel, csúszó
  munkamenetekkel és zárolással ismételt sikertelen belépés után.
- **A szerkesztő soronkénti átültetése** a BlockPortalból, annak
  bizonyítására, hogy az architektúra sosem az APEX sajátja volt. A PL/SQL-motor
  PL/pgSQL-re vitele három visszatérő különbségbe ütközött: PostgreSQL-ben
  az `a || NULL` NULL, a `DBMS_SQL`-ből `EXECUTE format()` lesz, az Oracle
  JSON-ból pedig `jsonb`.
- **Szigorú CSP**, inline szkriptek nélkül.

## Tesztek és állapot

Két smoke-tesztkészlet fut a Compose-környezet ellen: adatbázistesztek az
RLS-sel korlátozott alkalmazásszerepkörrel, és end-to-end API-tesztek, csak a
Python standard könyvtárával. Az 1-es verziónak szándékos korlátai vannak,
például lapos blokklista és csak oldalszintű szerepkörök.
