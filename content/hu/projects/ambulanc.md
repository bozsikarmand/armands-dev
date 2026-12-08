---
title: "Ambulanc: állatmentő szállítási app (szakmai gyakorlat)"
type: projects
url: /hu/projects/ambulanc/
---
2019-es szakmai gyakorlatom projektje az Erdőmentők Alapítványnál:
webalkalmazás az alapítvány által gondozott sérült vadállatok önkéntes
szállításának szervezésére.

## A probléma

Egy mentett állat több szakaszban is utazhat, mindegyiket más önkéntes
vezeti. A sofőröket, a rendszeres útvonalaikat és az átadásokat kézzel
kellett összehangolni.

## Mit tud az app

- **Önkéntesek:** regisztrálnak, megerősítik az e-mail-címüket, egy
  adminisztrátor jóváhagyja őket. Minden önkéntes rögzíti a rendszeres
  útjait: település, nap és időpont.
- **Szállítások:** átadóállomások közötti szakaszokra bomlanak, így egy utat
  több sofőr is lefedhet.
- **Állatok:** faj, szállítóláda-méret, darabszám, és hogy sérült vagy
  veszélyes-e.
- **Adminisztráció:** CRUD-képernyők állatokhoz, állomásokhoz,
  útvonalakhoz, rendszeres utakhoz és szállításokhoz; felhasználó- és
  jogosultságkezelés.

## Hogyan készült

Sima PHP PDO-val és MySQL-lel, e-mailhez PHPMailer. Először az adatbázis
készült el: ER-diagram, relációs séma és normalizálás, a végén 19 táblával. A
munkanapló 325 órát rögzített 2019 augusztusa és novembere között.

Az útvonaltervező nem készült el.

## Később

2021-ben elkezdtem Laravel 8-ban, Jetstreammel és Livewire-rel újraépíteni;
a hivatkozott repó ez az újraépítés, amely a fiókokig és a felhasználói
modellig jutott. Az ötlet a [Nexus](/hu/projects/nexus/) állatszállítási
moduljában tért vissza.
