---
title: "Késésfigyelő: GTFS-ből NeTEx és SIRI"
type: projects
url: /hu/projects/budapest-transit-delays-siri-netex/
---
Python parancssori eszköz, amely Budapest GTFS- és GTFS Realtime-adatait az
európai közösségi közlekedési szabványokra alakítja: a statikus menetrendet
NeTEx-re, a járatfrissítéseket SIRI Estimated Timetable-re (ET), a
riasztásokat SIRI Situation Exchange-re (SX). Minden kimenetet a hivatalos
XSD-k ellenőriznek.

## Miért

Az EU MMTIS-rendelete (2017/1926, a 2024/490-es módosítással) a nemzeti
hozzáférési pontokon közzétett menetrendi adatokhoz a NeTEx-et, a valós idejű
adatokhoz a SIRI-t nevezi meg. Más formátum akkor fogadható el, ha
bizonyíthatóan teljesen kompatibilis és átjárható velük, például automatikus
konverterrel és validátorral. Sok
szolgáltató, köztük a BKK, GTFS-t és GTFS Realtime-ot közöl. Az eszköz valós
adaton mutatja meg a kettő megfeleltetését, minden döntést leírva.

## Megfeleltetési döntések

- **Megállók → `StopPlace` és `Quay`.** A szülőállomással rendelkező megálló
  az állomás egy `Quay`-e lesz. A szülő nélküli saját megállóhelyet kap: az
  utca két oldalát név alapján összevonni találgatás volna.
- **Járatok → `ServiceJourney` és `ServiceJourneyPattern`.** Vonalanként,
  irányonként és megállósorrendenként egy minta. Az éjfél utáni időpontok
  napeltolást kapnak.
- **`calendar_dates.txt` → dátumhoz kötött `DayTypeAssignment`.** A teljes
  budapesti adatban nincs `calendar.txt`, csak dátumos kivételek.
- **Járatfrissítések → `EstimatedVehicleJourney`.** A tervezett idő a
  menetrendből, a várható idő az adatból jön. A BKK abszolút időt küld, a
  `delay` mezőt üresen hagyja. A GTFS az időt dél mínusz 12 órától számolja,
  ami óraátállításkor számít.
- **Riasztások → `PtSituationElement`.** A GTFS-okok és -hatások SIRI-értékekre
  képeződnek, a BKK HTML-leírásaiból egyszerű szöveg lesz. A menetrend által
  nem ismert vonalakat és megállókat jelzi, nem hagyja el.

## Ellenőrzés

A SIRI 2.2.1 és a NeTEx 1.3.2 sémáit a szabványok saját repóiból tölti le,
nem másolja a projektbe. Az ellenőrzés a NeTEx kulcs- és hivatkozási
megkötéseire is kiterjed, így egy nem létező naptípusra mutató hivatkozás
hibát ad. Ezt teszt is vizsgálja.

## A teljes budapesti adaton

| Futás | Eredmény | Idő |
|---|---|---|
| NeTEx, 4 vonal | 12 050 járat, 214 946 áthaladási idő, érvényes | 132 s |
| NeTEx, 1 vonal | érvényes | 22 s |
| SIRI ET | 4280 járat, érvényes | 24 s |
| SIRI SX | érvényes | 1 s |

A menetrend `stop_times.txt` fájlja 543 MB, ezért a beolvasó folyamatosan
olvas, és csak a kiválasztott vonalakat vagy járatokat tartja meg. A teljes
adat egy olyan hibát hozott elő, amelyet a lerövidített tesztadat nem: a
célállomás-felirattal rendelkező járatoknál egy elem rossz helyre került.
Javítva, és teszt is lefedi.

## Korlátok

Egy fájl, minden keret; az alap sémának megfelel, nemzeti profilra nincs
ellenőrizve. Nincs nyomvonal, díjszabás, átszállás és járműpozíció. A
SIRI-kimenet dokumentum, nem kérés–válasz szolgáltatás.

## MI-támogatott munka

Claude Code-dal készült. Az ágens írta az átalakítót és a teszteket; a hibáit
a sémaellenőrzés és a teljes adaton végzett futás kiszűrte. A megfeleltetési
döntéseket és a közzétett repót én néztem át.
