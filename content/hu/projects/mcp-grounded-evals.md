---
title: "mcp-grounded-evals"
type: projects
url: /hu/projects/mcp-grounded-evals/
---
Python-csomag és parancssori eszköz, amely azt méri, mennyire jól használ egy
nyelvi modell egy MCP-szervert. Minden ellenőrzés determinisztikus: a
válaszokat a szerver rögzített adataihoz méri, nem egy másik modell pontozza.
Telepítés: `pip install mcp-grounded-evals`.

## Miért

Egy MCP-szerver adhat helyes adatot úgy is, hogy a modell rossz eszközt
választ, rossz argumentumot ad át vagy kitalál egy számot. Egy LLM-bíró lassú,
pénzbe kerül, és ugyanígy tévedhet. Itt az ellenőrzések egyszerű kódok, így
egy eredmény újrapontozható és megismételhető.

## Hogyan működik

A suite-fájl megadja a szervert, az etalon kérdéssort és a referenciaadatokat.
A szerver futhat folyamaton belül, stdio-n vagy HTTP-n. Az elvárt értékek
nincsenek beírva a kérdéssorba; mindegyik a rögzített adatokra mutat
(`fájl.kulcs|0`), így az adatok újbóli rögzítése után is helyesek maradnak.

Minden válasznál ellenőrzött:

- **eszközválasztás és argumentumok**
- **tények** tűréshatáron belül, a származtatott értékek (darabszám, arány)
  is
- **megalapozottság:** a válasz minden tizedes száma szerepeljen valamelyik
  eszköz kimenetében
- **elutasítás**, ha nincs adat, és „nem található” ismeretlen névnél
- **a válasz nyelve** (beépítve magyar és angol)

## Parancsok

- `validate`: a kérdéssort a sémához és a referenciaadatokhoz méri, mielőtt
  bármilyen modell futna.
- `run`: bármely OpenAI-kompatibilis végponton futtatja a suite-ot (Groq,
  Ollama, Gemini, OpenAI, OpenRouter), gyorsítótárral, amelynek kulcsa a
  modell, az eset, valamint a szerverkód és az adatok ujjlenyomata.
- `rescore`: egy ellenőrzés módosítása után újrapontozza a tárolt válaszokat,
  új modellhívás nélkül.
- `report`: Markdown-táblázatok modellenként és ellenőrzésenként.

Egy szkriptelt modell rögzített eszközhívásokat és válaszokat játszik le, így
a CI LLM nélkül teszteli a teljes folyamatot. Pluginekkel projektspecifikus
számított értékek, megjelenített nevek és előkészítés adhatók hozzá.

## Eredmények

A mellékelt időjárás-példa 12 esetből áll, és offline fut:

| Modell | Hol | Sikeres |
|---|---|---|
| gpt-oss-120b | Groq | 10/12 |
| qwen3:8b | Ollama, helyi CPU | 10/12 |

Mindkét modell elbukik a két ismeretlen városra vonatkozó eseten: azt
mondják, nincs adat, ahelyett hogy jeleznék, hogy a város nem létezik.

## Első felhasználó

A [budapest-transit-delays-mcp](/hu/projects/budapest-transit-delays-mcp/) kiértékelése
projektspecifikus eszközként indult, és ebből lett ez a csomag. Abban a
repóban már csak az etalon kérdéssor (46 eset), egy suite-fájl és egy plugin
maradt. A tárolt eredmények újrapontozása ugyanazt adja, mint az eredeti
eszköz.

## Korlátok

A megalapozottságot csak a tizedes számoknál ellenőrzi, mert az egész számok
túl gyakran ártalmatlanok (darabszám, évszám, vonalszám). A „nincs adat” és a
„nem található” kifejezéslisták heurisztikák, amelyeket a suite bővíthet.
Eszközhívásra nem képes modell nem értékelhető.

## Tesztek

26 teszt; a CI ruffot, szigorú módú mypy-t, pytestet és a példa szkriptelt
futtatását végzi Python 3.12-n és 3.13-on. A kiadások trusted publishinggel
kerülnek a PyPI-ra.

## Közreműködők

Claude Code-dal készült. Az ellenőrzéseket és a suite-formátumot én
terveztem, és minden változtatást átnéztem.
