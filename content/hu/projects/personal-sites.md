---
title: "Személyes oldal-rendszer"
type: projects
url: /hu/projects/personal-sites/
---
Az armands.dev, az armands.site, az armands.cv, az armands.blog, a
labs.armands.dev és a status.armands.dev nem hat különálló weboldal, hanem egy
rendszer közös dizájnréteggel, egyetlen CV-adatforrással és külső
monitorozással.

## Az oldalak

- **[armands.dev](https://armands.dev)**: ez a projektportfólió, kliensoldali
  kereséssel és nyelvfüggő 404-oldallal
- **[armands.site](https://armands.site)**: a személyes landingoldal
- **[armands.cv](https://armands.cv)**: az interaktív önéletrajz, generált,
  nyomtatható PDF-fel
- **[armands.blog](https://armands.blog)**: a blog (zzo téma-fork), EN/HU,
  teljes szöveges keresés
- **[labs.armands.dev](https://labs.armands.dev)**: kísérletek és demók
  gyűjtőoldala, mindegyik a saját aldomainjén
- **[status.armands.dev](https://status.armands.dev)**: a fentiek
  státuszoldala

Mind Hugo-oldal, elsődlegesen angol, másodikként magyar nyelvvel.

## Egy dizájnréteg: armands-ui

Az [armands-ui](https://gitlab.com/bozsikarmand/armands-ui) Hugo
téma-komponens, minden oldalban git submodule-ként. Benne van a dizájnréteg
egyetlen CSS-fájlban (tokenek, a sötét és a világos paletta, `.au-*`
primitívek), a közös szkriptek (téma, nyelvváltás, vissza a tetejére), az
Iconoir ikonok és az `icon.html` partial, a zászlók, faviconok, betűtípusok,
a közös navigáció, lábléc és közösségi partialok, és egy generált
megosztási kép.

- **Egy szerkesztés, minden oldal.** A változás egyszer készül el az
  armands-ui-ban, majd minden oldal frissíti a submodule-mutatóját. Az
  oldalakban nincs másolat a rétegből, a szkriptekből, az ikonokból vagy a
  betűtípusokból.
- **Kétféle bekötés.** Az armands.dev, az armands.site és a labs második
  témaként használja a saját témája mögött, így az oldal bármit felülírhat. A
  CV és a blog Sass-t fordít, ezért Hugo-modulként csak a szükséges
  mountokat importálja.
- **Szerződés.** A réteg birtokolja a térköz-, sarokkerekítés-, betűméret- és
  színtokeneket; az oldalak saját tokeneket adhatnak hozzá, de ezeket nem
  írják felül.
- **Nincs inline JavaScript.** Az oldalak `script-src 'self'` szabállyal
  futnak, ezért minden közös szkript külső fájl.

## Egyetlen igazságforrás

Az önéletrajz-tartalom a `data/*.json`-ban él, és mindent ez hajt: a
CV-oldalt, a kétoldalas dizájnolt PDF-eket (CI-ben, headless Chromiummal
épülnek), és a blog bemutatkozó oldalait (GitLab-pipeline szinkronizálja).

## Közös kapcsolati csővezeték

Minden kapcsolati űrlap egyetlen Cloudflare Workerre küld, amely ellenőrzi a
Turnstile-tokent, és a Zoho Mail API-n át továbbítja az üzenetet. Az
oldalakon sehol nem szerepel e-mail-cím.

## Monitorozás kívülről

A status.armands.dev a [Vivace](/hu/projects/vivace/) egy példánya. A
Cloudflare Worker csak megjelenít; nincs cron-triggere. Egy ütemezett GitLab
CI job kívülről ellenőriz nyolc oldalt, a demókkal együtt, betolja az eredményeket a Worker
ingest-végpontjára, és ha egy ellenőrzés hibát ad, a job is elbukik, amiről
e-mail-riasztás jön. A mérés és a megjelenítés külön infrastruktúrán fut.

## Minden változásnál tesztelve

Az armands.dev és a labs közös tesztkészletet használ: egy vizuális
regressziós teszt négy szélességben, mindkét témában veti össze a
képernyőképeket a commitolt alapképekkel (2%-nál több eltérő pixel hibát ad),
egy elrendezés-audit pedig 16 szélességen ellenőrzi a vízszintes
túlcsordulást, a fejléc magasságát, az érintési célokat és az űrlapok
térközeit. A Hugo verziója rögzített, és ellenőrzőösszeggel töltődik le, így
a helyi, a CI- és a Cloudflare-build ugyanazt a verziót használja.

## Infrastruktúra

Az oldalak minden GitLab-pushnál a Cloudflare-re települnek. Az armands.dev
Workere csak a 404-oldalt szolgálja ki: az útvonalból vagy az
`Accept-Language` fejlécből választ nyelvet, és átirányítás nélkül, 404-es
státusszal adja vissza a témázott, kereshető 404-oldalt. Az egész rendszer a
repókból reprodukálható.
