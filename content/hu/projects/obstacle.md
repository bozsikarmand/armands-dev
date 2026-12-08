---
title: "Akadálypálya (multimédia kurzus, 2019)"
type: projects
url: /hu/projects/obstacle/
---
Böngészős játék, 2019-ben készült egy egyetemi multimédia kurzusra. A
játékos három pályán át összeszedi a kék dobozokat, és kikerüli a pirosakat.

## A feladat

A kurzus legalább három pályás játékot kért életekkel, pontozással,
bónuszelemmel, animációkkal, hangeffekttel, háttérzenével és névbeírásos
ranglistával. A jQuery megengedett volt.

## Amit építettem

- **Canvas-alapú játékciklus** sima JavaScriptben, a körülötte lévő oldalhoz
  jQuery.
- **Játékos:** szemes narancssárga golyó.
- **Irányítás:** W/A/S/D vagy a nyilak.
- **Pályák:** három, az aktuális pálya a canvason látszik.
- **Pontszám és ranglista:** a játék számolja az összeszedett dobozokat és a
  haláleseteket; a név és a pontszám a böngésző `localStorage`-ában marad, és
  táblázatban jelenik meg.
- **Hang:** Rolemusic zenéje és CC0-s effektek a Freesoundról.

## Visszatekintve

A pontszám a dobozok és a halálok hányadosa, így egy halál nélküli kör
nullával oszt.
