---
title: "budapest-transit-delays-mcp"
type: projects
url: /hu/projects/budapest-transit-delays-mcp/
---
Csak olvasó MCP-szerver, amelyen keresztül egy AI-asszisztens élő adatból
válaszol arra, mennyire megbízható a budapesti közösségi közlekedés. Kiértékelő
rendszer is tartozik hozzá, amely azt méri, mennyire jól használják a
különböző modellek.

## Honnan jön az adat

Az adatot a [Késésfigyelő v3](/hu/projects/budapest-transit-delays-v3/) gyűjti: percenként
olvassa a BKK GTFS-Realtime feedjeit, és vonalanként, óránként és naponként
összesíti a késéseket. Az MCP-szerver csak a Késésfigyelő nyilvános JSON
API-ját hívja. Nem kell hozzá adatbázis-hozzáférés, fiók vagy kulcs.

## Eszközök

Hat eszköz, mind csak olvasóként jelölve:

| Eszköz | Mire válaszol |
|---|---|
| `find_routes` | Vonal keresése név és járműtípus szerint |
| `get_network_overview` | A hálózat medián késése, a legtöbbet késő vonalak, óránkénti trend |
| `get_line_report` | Egy vonal napi és óránkénti késései, hol gyűlik a késés, a mai percenkénti mediánok |
| `get_alerts` | A ma rögzített forgalmi értesítések, akár egy vonalra szűrve |
| `get_live_vehicles` | Az éppen pozíciót küldő járművek |
| `get_data_quality` | A gyűjtő üzemideje, a feedletöltések, a menetrendi feloldás, a forrás állapota |

A késés percben értendő, a negatív érték korai indulást jelent, az időpontok
UTC-ben és budapesti időben is szerepelnek. Ha egy időszakra nincs adat, az
eredmény ezt kimondja, így a modellnek nincs oka találgatni.

A szerver stdio-n, streamable HTTP-n vagy offline, rögzített fixture-ökből
fut. Python 3.12, FastMCP, httpx; a válaszokat végponttól függően 30
másodperctől egy óráig gyorsítótárazza a memóriában.

## Kiértékelés

Az etalon kérdéssor 46 magyar és angol kérdésből áll: tények, keresések,
adat nélküli kérdések és nem létező vonalak. Az elvárt értékek nincsenek
beégetve; mindegyik a rögzített fixture-ökre mutat, így a fixture-ök újbóli
rögzítése után is helyesek maradnak.

Minden válasznál ellenőrzött:

- **eszközválasztás és argumentumok**
- **tények** tűréshatáron belül
- **megalapozottság:** a válasz minden tizedes száma szerepeljen valamelyik
  eszköz kimenetében
- **elutasítás**, ha nincs adat, és „nem található” ismeretlen vonalnál
- **a válasz nyelve**

A kiértékelő ma már az [mcp-grounded-evals](/hu/projects/mcp-grounded-evals/)
csomag. Bármely OpenAI-kompatibilis végponttal működik. Csak ingyenes
lehetőségeket használtam: a Groq ingyenes keretét és egy helyi Ollamát.
Eredmények a 46 esetre (a fixture-ök 2026. december 1-jén rögzítve):

| Modell | Hol | Sikeres | Medián idő |
|---|---|---|---|
| gpt-oss-120b | Groq | 42/46 | 14 s |
| qwen3:8b | Ollama, helyi CPU | 41/46 | 137 s |

## Amit a kiértékelés megváltoztatott

- **Kisebb válaszok.** A vonaljelentés kb. 19 KB volt, egyetlen kérésben több
  a Groq ingyenes keretének percenkénti 8000 tokenjénél. Az alapértelmezés
  most 6 óra és óránként 3 megálló, kb. 5 KB.
- **Előbb a beállítás, aztán a modell.** Az első futás néhány hibáját nem a
  modellek okozták, hanem a beállítás: a szerver utasításai nem jutottak el a
  modellhez, és a visszaadott mezők nem voltak dokumentálva. A kettő javítása
  a két végigfutott modellnél egy, illetve három esettel javította az
  eredményt.

## Tesztek és korlátok

15 teszt fut a rögzített fixture-ökön, hálózat nélkül; a CI ruffot, szigorú
módú mypy-t és pytestet futtat. LLM-hívás sosem fut a CI-ban. A válaszok
csak annyira jók, amennyire a Késésfigyelő adatai: a gyűjtő 2026. november
végén kiesett néhányszor, és megállószintű késés csak 2026. november 30-tól
van.

## Közreműködők

Claude Code-dal készült. Az eszközöket és a kiértékelési módszert én
terveztem, és minden változtatást átnéztem.
