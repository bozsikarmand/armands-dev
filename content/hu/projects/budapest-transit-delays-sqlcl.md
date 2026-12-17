---
title: "Késésfigyelő: SQLcl Projects és CI/CD"
type: projects
url: /hu/projects/budapest-transit-delays-sqlcl/
---
A késésfigyelő [Oracle APEX-változata](/hu/projects/budapest-transit-delays-apex/)
SQLcl-projektként kezelve. A séma és az APEX-app forrásként él gitben. Minden
változás feature-ágon és verziózott kiadáson megy át, a telepítést Liquibase
végzi. A CI minden commitot üres adatbázison bizonyít.

## Életciklus

| Lépés | Eszköz | Eredmény |
|---|---|---|
| A fejlesztői séma módosítása | SQL, App Builder | |
| `project export` | SQLcl | objektumonként egy fájl az `src/`-ben, az app APEXLangban |
| `project stage` | SQLcl | az ág changesetjei, a `main`-hez képest |
| `project stage add-custom` | SQLcl | kézzel írt adatváltozások |
| `project release` | SQLcl | lezárt, számozott kiadás a `dist/`-ben |
| `vX.Y.Z` tag | git, GitHub Actions | CI, majd GitHub Release az artefaktummal |

## Mit ellenőriz a CI

1. **Friss telepítés.** Nulláról elindítja az Oracle Database Free-t, az ORDS-t
   és az APEX-et, és üres sémára telepíti a commitot. Utána lefuttatja a
   PL/SQL-tesztkészletet, és HTTP-n ellenőrzi, hogy az app válaszol.
2. **Frissítés.** Telepíti az előző kiadást, majd rá a commitot, és ugyanazokat
   a teszteket futtatja.
3. **Drift.** Kiexportálja a frissített sémát, és hibát jelez, ha a gitben
   lévő forrás megváltozik. A kiadási előzményekből felépített adatbázisnak
   egyeznie kell a forrással.

## Döntések

- **A seedek custom changesetek, nem adatexportok.** A konfigurációs tábla
  API-kulcsot tárol, az adatexport pedig nem tud sorokat kihagyni.
- **Az előkészítés nem alkalmazáskód.** A felhasználót, a jogosultságait, a
  hálózati ACL-t és az APEX-workspace-t telepítés előtt kell létrehozni, és az
  export kihagyja őket.
- **Az ütemezett jobok kikapcsolva kerülnek ki.** A telepítés soha nem indít
  külső API-hívásokat.
- **Minden SQLcl-munkamenet UTC-ben fut.** A jobok kezdési ideje időzóna
  nélkül exportálódik. Ha a telepítés és az export más zónában futott, az
  értékek egy órával elcsúsztak; ezt a drift-ellenőrzés találta meg.

## Heti PDF-riport

Az 1.2.0-s kiadás PDF-riportot hozott, amelyet az APEX Office Print (AOP)
készít egy Word-sablonból és egy SQL-adatforrásból.

- **A séma nem függ az AOP-tól.** Az AOP kereskedelmi termék, ezért kimarad a
  repóból. A csomag dinamikus SQL-lel hívja, így a séma lefordul, és a CI is
  fut nélküle.
- **Naponta egy generálás.** Az app nyilvános, az ingyenes AOP-csomagnak havi
  kerete van, ezért a nap első kérése generálja a PDF-et, a többi egy
  cache-táblából kapja.
- **Az AOP-hívást a CI nem látja.** Az 1.2.0 minden ellenőrzésen átment, és
  mégis elbukott az első valódi kulcsos hívásnál. Az 1.2.1 ugyanazon az
  életcikluson át javította.

## MI-támogatott munka

A repót Claude Code-dal építettem. Az ágens futtatta a SQLcl-t, írta a
changeseteket és a CI-t, és hibázott is; ezeket az ellenőrzések még pusholás
előtt elkapták. Ilyen volt egy kommentsor, amelyet a Liquibase
changeset-fejlécnek olvasott, az időzóna-csúszás, és a kézzel írt APEXLang,
amely minden friss telepítésnél eltért a forrástól. Az ágens csak helyi környezetben
dolgozik, kiadás csak sikeres ellenőrzés után kap taget, és minden push előtt
ember nézi át a változást. A repó minden tanulságot dokumentál.
