---
title: "gtfsrt-delays"
type: projects
url: /hu/projects/gtfsrt-delays/
---
Go-szolgáltatás, amely percenként letölti a GTFS Realtime feedeket, és
vonalanként rögzíti a késéseket. A perces és órás statisztikákat SQLite-ban
tárolja, HTTP-n szolgálja ki, és Prometheus-metrikákat ad. A
[Késésfigyelő v3](/hu/projects/budapest-transit-delays-v3/) gyűjtőjének portja; az
eredeti Cloudflare Workerként fut.

## Miért port

A Worker felépítése az ingyenes csomaghoz igazodik: futásonként 10 ms CPU,
nincs memória két futás között, és napi írási keret van. A nagy feedekből
mintát vesz, a menetrendi feloldást külön lépésben végzi, az órás
percentiliseket pedig a perces értékekből közelíti. Egy folyamatosan futó
Go-folyamatnak ezek a korlátai nincsenek, ezért:

- minden feed minden entitását dekódolja;
- a menetrendi idő nélküli járatok késését ugyanabban a percben számolja ki,
  közvetlenül a GTFS zipből;
- az óra megfigyeléseit memóriában tartja, így az órás medián és p90 pontos;
- a szolgáltatási napot a GTFS meghatározása szerint dél mínusz 12 órától
  számolja, ami az óraátállítás két napján számít.

## Hogyan működik

Percenként párhuzamosan letölti a három feedet, az ismétléseket a fejléc
időbélyege alapján kihagyja. Egy egymenetes dekóder csak a statisztikához
szükséges mezőket olvassa, köztük a menetrendi időket, amelyeket Budapest a
`delay` mező helyett a realcity kiterjesztésben küld. A menetrendi idő nélküli
járatokat a statikus menetrendben keresi meg, amelyet éjszakánként újratölt. A
vonalankénti statisztikát és a letöltési naplót egy tranzakcióban írja.

## Tesztek

- **Egyezés a Workerrel:** egy szkript ugyanazokon a feedeken futtatja a
  TypeScript-dekódert, -aggregátort és -feloldót; a Go-kimenet egy teljes
  budapesti pillanatképen egyezik velük (4,9 MB, 251 vonal, 2980 menetrendből
  feloldott járat).
- **A hivatalos GTFS Realtime bindingok ellen,** mezőről mezőre.
- Fuzz-teszt, race detector, staticcheck, govulncheck; a végponttól végpontig
  tartó tesztek a percciklust egy helyi szerver ellen futtatják, majd
  lekérdezik az API-t. A lefedettség kb. 82%.

## Teljesítmény

| A 4,9 MB-os feed dekódolása | Idő | Memória | Allokáció |
|---|---|---|---|
| ez a dekóder | 20–23 ms | 1,3 MB | 43 000 |
| generált bindingok | 69 ms | 46,7 MB | 1 380 000 |

Egy élő perc a budapesti feedekkel 240 ms volt, ennek nagy része a letöltés.
A Docker-image 27 MB (distroless, nem root felhasználóval fut).

## Korlátok

Egy folyamat és egy SQLite-fájl. Újraindítás után a folyamatban lévő óra az
azóta látott percekből épül újra.

Ugyanezen adatok átalakítását az európai NeTEx- és SIRI-szabványokra a
[GTFS-ből NeTEx és SIRI](/hu/projects/budapest-transit-delays-siri-netex/) oldal mutatja be.

## Köszönet

Claude Code-dal készült. A portot én terveztem, és minden változtatást
átnéztem.
