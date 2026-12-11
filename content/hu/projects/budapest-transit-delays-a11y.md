---
title: "Késésfigyelő: akadálymentességi esettanulmány"
type: projects
url: /hu/projects/budapest-transit-delays-a11y/
---
A Késésfigyelő v2 webalkalmazás (Laravel, 9 oldal, Chart.js-diagramok,
Leaflet-térkép és AI-asszisztens) akadálymentességi auditja és javítása. A cél
a WCAG 2.2 AA megfelelés minden oldalon, világos és sötét témában is, és ennek
megtartása minden pushnál lefutó automatikus ellenőrzéssel.

## Kiinduló állapot

Az élő oldal axe-core vizsgálata valós adattal háromféle súlyos hibát talált:

| Szabály | WCAG | Elemek | Oldalak |
|---|---|---|---|
| Célterület mérete | 2.5.8 | 1076 | térkép |
| Színkontraszt | 1.4.3 | 46 | mind a 9 |
| Billentyűzettel nem elérhető görgethető régió | 2.1.1 | 4 | 2 |

A kód átnézése többet mutatott, mint amit a szkenner lát: nem volt ugrólink és
egységes fókuszjelzés, az AI-párbeszédablak nem kapta meg és nem tartotta meg a
fókuszt, a kezdőlap percenként újratöltötte magát gépelés közben is, az
üzemidő-számláló 50 ms-onként frissült megállítási lehetőség nélkül, a
diagramoknak és a térképnek nem volt szöveges megfelelője, a vonalválasztó
pedig már a kiválasztáskor új oldalt töltött be.

## Mi változott

- **Színek:** külön szövegszín a márkaszínhez (világosban `#0f766e`, sötétben
  `#5eead4`) és sötétebb állapotszínek, így minden szöveg eléri a 4,5:1 arányt
  mindkét témában.
- **Navigáció:** ugrólink, `aria-current` az aktuális oldalon, állapotát
  jelző menügomb, amely Escape-re visszaadja a fókuszt, és mindenhol jól
  látható, 3 px-es fókuszkeret.
- **AI-asszisztens:** valódi dialógus szerep, a fókusz belép és bent marad,
  Escape-re bezárul és visszaadja a fókuszt, a válaszokat a képernyőolvasó
  bejelenti, a beviteli mezőnek van címkéje.
- **Időzítés:** látható lapon nincs automatikus újratöltés, helyette
  „Frissítés” link mutatja az adatok idejét; csökkentett mozgás beállításnál a
  számláló másodpercenként frissül.
- **Diagramok és térkép:** minden diagram alatt adattábla, a térkép alatt
  megállónkénti és vonalankénti táblázat, az állapot szóval is kiírva; a
  járműjelölők 24 × 24 px-esek, és a több ezer jelölő nem kerül a
  tab-sorrendbe, mert a táblázatok ugyanazt az információt adják.
- **Űrlapok:** a vonal kiválasztása önmagában nem küldi el az űrlapot.

## Amit csak a képernyőolvasó mutatott meg

Az automatikus tesztek után kézzel is végigmentem az oldalon az Orca
képernyőolvasóval. Négy dolog derült ki, amit egyik szkenner sem jelzett:

- A kezdőlap percenkénti újratöltése felolvasás közben megszakította az Orcát.
  Az első változat csak gépelés és nyitott párbeszédablak alatt szüneteltette,
  de a böngésző nem tudja, hogy épp képernyőolvasó dolgozik. Ezért látható
  lapon az automatikus újratöltés megszűnt.
- A számkártyák egyetlen szövegtömbként hangzottak el, minden címke kétszer.
  Listák és címsorok lettek belőlük.
- A díszítő ikonokat és a hosszú tizedes számokat szó szerint felolvasta.
- A diagramokat egyáltalán nem olvasta fel, és a lenyitható adattáblát sem
  nyitotta ki. Minden diagram kapott egy szöveges összefoglalót (legkisebb,
  legnagyobb és utolsó érték), az adattáblát pedig egy állapotát jelző gomb
  nyitja.

## Hogy ne romoljon el újra

Két Playwright-szkript fut a GitHub Actionsben minden pushnál, a Dockerben
elindított alkalmazáson:

- az `audit.mjs` axe-core vizsgálatot futtat mind a 9 oldalon, mindkét
  témában, és súlyos vagy kritikus hibánál megállítja a buildet;
- a `keyboard.mjs` az ugrólinket, a párbeszéd fókuszcsapdáját, az Escape-et és
  a fókusz visszaadását, valamint a mobilmenüt ellenőrzi.

## Eredmény

| | Előtte | Utána |
|---|---|---|
| Súlyos axe-hibák, helyi példány | 42 | 0 |
| Súlyos axe-hibák, élő oldal | 1126 | 0 (702 járművel és 552 megállóval a térképen) |
| Teljesülő billentyűzetes ellenőrzések | | 13 / 13 |

A teljes audit, minden javítás a hozzá tartozó WCAG-feltétellel, a repóban
található: `docs/a11y/baseline.md`.

AI-asszisztenssel készült (Claude Code): a hatókört és a javításokat én
választottam, és minden változtatást átnéztem.
