[English](README.md) · **Magyar**

# armands.dev

Bozsik Armand Viktor projektportfóliója: <https://armands.dev>.
Statikus [Hugo](https://gohugo.io)-oldal (alapnyelv az angol, második a magyar)
projektoldalakkal és kliensoldali kereséssel, statikus eszközöket kiszolgáló
Cloudflare Workerrel. A Worker (`worker.js`) kizárólag a nyelvfüggő 404-es
oldalt szolgálja ki.

**Állapot:** aktív; az első commit 2019-es, a legutóbbi változások 2026-osak.

## Funkciók

- **Projektoldalak:** nyelvenként 26 projekt a `content/{en,hu}/projects/`
  alatt, a kártyák adatai a `data/{en,hu}/projects.json`-ban, kategóriaszűrővel
  (`static/assets/scripts/project-filter.js`).
- **Keresés:** a Hugo nyelvenként `searchindex.json`-t állít elő (egyedi
  `SearchIndex` kimeneti formátum); a 404-es oldal ebben keres Fuse.js-sel.
- **Nyelvfüggő 404:** a `worker.js` az útvonalból (`/en/`, `/hu/`), gyökérszintű
  útvonalnál az `Accept-Language` fejlécből választ nyelvet, és a témázott
  404-es oldalt 404-es státusszal adja vissza, átirányítás nélkül.
- **Kapcsolati űrlap:** az armands.site Workerének küld, Cloudflare
  Turnstile-lal védve.
- **3D-elemek:** részecske-hero (`hero3d.js`) és laptop/telefon mockupok,
  amelyek csak kattintásra töltődnek be (`mockup-loader.js`), így nem lassítják
  az első megjelenítést. A three.js a `static/assets/vendor/` alatt, saját
  kiszolgálásból érkezik.
- **Biztonsági fejlécek:** szigorú Content Security Policy (`script-src 'self'`,
  inline szkript nélkül), HSTS és társai a `static/_headers`-ben. A gyökér
  301-gyel a `/en/`-re irányít (`static/_redirects`).
- **Közös UI:** a navigáció, a lábléc, az ikonok (Iconoir) és a dizájnréteg az
  [armands-ui](https://gitlab.com/bozsikarmand/armands-ui) submodule-ból jön.

## Gyors indulás bírálóknak

Követelmények: Git, Node.js 20+ és npm, Linux x64/arm64-en vagy macOS-en
(a build-szkript a megfelelő Hugo-binárist tölti le).

```sh
git clone --recursive https://gitlab.com/bozsikarmand/armands-dev.git
cd armands-dev
npm install                 # playwright-core + jpeg-js, csak a tesztekhez
npm run build               # rögzített Hugo extended -> public/
npm run serve               # http://localhost:1313/en/
npm run setup:browser       # egyszeri: a Playwright headless Chromiuma (~100 MB)
npm test                    # vizuális regresszió + reszponzív audit
```

- **Hugo-verzió:** a [`.hugo-version`](.hugo-version) rögzíti (a Dart Sasst a
  `.dart-sass-version`). A `scripts/with-latest-hugo.sh` pontosan ezt a
  verziót tölti le a `.tools/` alá (ellenőrzőösszeggel, gyorsítótárazva), és
  azzal futtatja a megadott parancsot; minden npm-szkript ezen megy át. A
  `PATH`-on lévő Hugót nem használja. Ha a fájlba `latest` kerül, visszaáll a
  régi „mindig a legújabb kiadás” viselkedés.
- **Kimaradt a `--recursive`?** Futtasd: `git submodule update --init --recursive`
  (a build-szkript is megteszi, ha a `themes/armands-ui` üres).
- **Tesztek:** az `npm run test:visual` a `public-visual/` alá buildel, a
  `127.0.0.1:8791`-en kiszolgálja, és a képernyőképeket (oldalanként 4
  szélesség × 2 téma) a `visual/baseline/`-ban commitolt alapképekkel veti
  össze; 2%-nál több eltérő pixel hibát jelent. Az `npm run test:audit`
  (8792-es port) elrendezési invariánsokat ellenőriz (nincs vízszintes
  túlcsordulás, fejlécmagasság, menügomb, űrlap-térköz, érintési célok)
  16 szélességen. Egyszerre csak az egyiket futtasd. Szándékos vizuális
  változás után: `npm run test:visual:update`, nézd át a képeket, majd
  commitold őket. Az alapképek a rögzített Hugóval és a Playwright headless
  Chromiumával készültek Linuxon; más rendszeren vagy böngészőben a betűk
  kissé eltérhetnek. A böngészőt a `CHROMIUM_PATH=/útvonal/chrome` írja felül.

### Ami csak Cloudflare-en működik

- **Kapcsolati űrlap:** az armands.site Workerének küld
  (`https://armands.site/api/contact`), amely csak az éles originöket fogadja
  el. Lokálisan az űrlap megjelenik, de nem küld.
- **404-kezelés:** a `worker.js` végzi (`not_found_handling = "none"`); az
  `npm run serve` a Hugo saját 404-viselkedését mutatja. A Worker futtatása:
  `npm run build && npx wrangler dev`.
- **Telepítés:** Cloudflare Workers Builds, a GitLab-repóba történő push
  indítja. Build-parancs: `bash scripts/with-latest-hugo.sh hugo`, utána
  `wrangler deploy` a [`wrangler.toml`](wrangler.toml) alapján (eszközök a
  `public/`-ból).

## Szerkezet

| Útvonal | Tartalom |
|---|---|
| `config/_default/` | Hugo-konfiguráció, nyelvek, menük |
| `content/{en,hu}/projects/` | projektoldalak |
| `data/` | projektkártyák adatai |
| `themes/hugo-theme-armands-dev/` | az oldal layoutjai (a keresőindexszel együtt) és i18n |
| `themes/armands-ui/` | közös UI-komponens (git submodule, [armands-ui](https://gitlab.com/bozsikarmand/armands-ui)); ez az oldal a referencia-felhasználója |
| `static/` | oldalspecifikus CSS, JS és képek |
| `worker.js`, `wrangler.toml` | Cloudflare Worker |
| `visual/` | vizuális regressziós futtató, reszponzív audit, alapképek |
| `scripts/with-latest-hugo.sh` | rögzített Hugo + Dart Sass letöltése és wrapper |

A teljes armands ökoszisztémára vonatkozó közreműködői jegyzetek (magyarul) az
[AGENTS.md](AGENTS.md)-ben vannak.

## Licenc

- **Kód** (layoutok, stílusok, szkriptek, konfiguráció): MIT, lásd [LICENSE](LICENSE).
- **Tartalom** (a `content/` alatti szövegek, fotók, rajzok, egyéb média): minden jog a szerzőké; az MIT-licenc nem vonatkozik rá.

## Szerző

Bozsik Armand Viktor – <https://armands.dev>
