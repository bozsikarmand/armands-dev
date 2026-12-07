---
title: "AI Database Insights"
type: projects
url: /hu/projects/ai-db-insights/
---
Oracle APEX-alkalmazás, amelyben természetes nyelven lehet kérdezni egy
adatbázisról, és egyben biztonsági labor a hitelesítési és adatvédelmi
funkciókhoz. 28 oldal és 4 bejelentkezési oldal; a teljes rendszer helyben,
konténerekben fut (Oracle AI Database 26ai Free, ORDS, APEX 26.2).

## Kérdezd az adatot: LLM védőkorlátok mögött

A felhasználó beír egy kérdést, például „összbevétel üzletenként”. Egy LLM
SQL-t ír belőle, az app lefuttatja, megmutatja az első 50 sort, és egy
mondatban válaszol. A modellben sosem bízik vakon; minden utasítás egy PL/SQL
csomag rétegzett ellenőrzésein megy át:

1. **Szándékszűrő**: a romboló műveletet kérő kérdések el sem jutnak a modellig.
2. **Kötött prompt**: a modell csak a dokumentált sémát és a szabályokat látja (csak SELECT, egy utasítás, sorkorlát).
3. **Biztonsági ellenőrzés**: a kimenetnek `SELECT`-tel kell kezdődnie, és nem lehet benne DML, DDL vagy jogosultságkezelő kulcsszó.
4. **Sorkorlát** a lekérdezésen.
5. **Szintaktikai ellenőrzés** `DBMS_SQL`-lel futtatás előtt.
6. **Tartalék út**: ha a modell nem elérhető vagy egy ellenőrzés elbukik, determinisztikus kulcsszavas keresés fut, és az oldal jelzi, melyik út adta a választ.

Minden kérdés naplózva van, és visszanézhető.

## Biztonsági labor

- TOTP alapú többfaktoros hitelesítés, minden bejelentkezésnél új második faktorral
- Bejelentkezés helyreállító kóddal
- Argon2 jelszóhash, erős jelszó generátor és pontos jelszócsere-diagnosztika
- `DBMS_CRYPTO` titkosítási demó, kiszivárgott jelszó ellenőrzése és proof-of-work demó
- Hozzáférés-kezelés, audit-böngésző és eseménynapló

## Operatív modul

Állatszállítás-szervezés: önkéntesek önregisztrációja ellenőrzéssel,
állatnyilvántartás, szállítás-kiosztás és útvonaltervező, amely összefűzi az
önkéntesek útvonalait, és OSRM-mel valódi utakra illeszti őket.

## Technológiák

Oracle APEX (APEXlang bontott export), PL/SQL csomagok, `DBMS_SQL`,
`DBMS_CRYPTO`, `APEX_AI.GENERATE` OpenAI-kompatibilis szolgáltatáson (Groq)
keresztül, OSRM; PL/SQL tesztek a védőkorlátokra és az app által használt
könyvtárra.
