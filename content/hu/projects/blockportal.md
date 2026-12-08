---
title: "BlockPortal: blokkszerkesztős portál Oracle APEX-ben (prototípus)"
type: projects
url: /hu/projects/blockportal/
---
Oracle APEX 26.2 portálalkalmazás, amelynek oldalai az appba épített,
Gutenberg-stílusú blokkszerkesztővel készülnek: egy app, amely önmagát
demózza. A kód privát; nyílt forrású párja az
[openportal](/hu/projects/openportal/).

## Hogyan működik

A látogató egy kész mintaintranetet lát. Fejlesztőként belépve bárki
blokkokat adhat hozzá, húzhat, beállíthat, és új verziót publikálhat. Egy új
blokktípus egyetlen PL/SQL-eljárás, a WordPress pluginblokkjának APEX-es
megfelelője.

- **Az oldalak sorok.** Az oldalak, a blokkok és JSON-beállításaik táblákban
  vannak; egyetlen dinamikus APEX-oldal rendereli az összes oldalt a
  Universal Theme rácsára egy PL/SQL-renderelőn át.
- **Piszkozat és publikált** állapot, verzió-pillanatképekkel a
  visszaállításhoz.
- **Lekérdezéstár:** a diagramok és riportok csak a fejlesztő által
  regisztrált lekérdezéseket olvassák.

## Döntések

- **Válogatott blokkkönyvtár, nem teljes Gutenberg:** egy általános
  oldalépítő az APEX-en belül üzemeltetési teher lenne; egy portálhoz elég
  egy rögzített blokktípus-készlet JSON-beállításokkal.
- **A felhasználó sosem ír SQL-t vagy HTML-t.** Regisztrált blokktípusokból
  és jóváhagyott lekérdezésekből választ.
- **Az app a szöveges `.apx` formátumban él**, így minden változás olvasható
  diff.
- **Tanulság:** egy APEX Ajax callback, amelynek PL/SQL-je nem fordul le, üres
  HTTP 200 választ ad, nem hibát.

## Állapot

Működő demóalkalmazás, automatikus tesztek nélkül. A következő ötlet a
blokkok natív APEX-oldalakká fordítása.
