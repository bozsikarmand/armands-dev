---
title: "budapest-transit-delays-wp"
type: projects
url: /hu/projects/budapest-transit-delays-wp/
---
WordPress-plugin, amely megmutatja, mennyire pontosak a budapesti közösségi
közlekedés vonalai. A [Késésfigyelő v3](/hu/projects/budapest-transit-delays-v3/)
nyilvános API-ját olvassa, és két blokkot ad: egyet egy vonalhoz, egyet a
teljes hálózathoz.

![Az áttekintő blokk, egy villamos- és egy buszvonal egy WordPress-oldalon](/assets/images/projects/budapest-transit-delays-wp.webp)

## Mit mutat

- **Vonal pontossága:** a legalább 5 percet késő megfigyelések aránya, az
  átlagos késés, a legutóbbi óra mediánja és 90. percentilise, óránkénti
  medián grafikon és a legnagyobb átlagos késésű megállók. Időablak: 1–72 óra.
- **A hálózat most:** hálózati medián késés, hány vonal késik, az aktuális perc
  járműpozíciói, a legrosszabb vonal és a gyűjtő rendelkezésre állása, 24 órás
  trenddel.

Mindkettő shortcode-ként is elérhető (`[kesesfigyelo_line line="1"]`,
`[kesesfigyelo_overview]`). WP-CLI-parancsok ellenőrzik az API-t, kiírják egy
vonal számait és frissítik a gyorsítótárat. A vonal megadható rövid névvel
(`1`, `M2`, `7E`) vagy BKK route-azonosítóval.

## Felépítés

- **Szerveroldali renderelés, front-end JavaScript nélkül.** A látogató HTML-t
  kap, beágyazott SVG-grafikonnal. Az API-t a szerver hívja, így a látogatók
  IP-címe nem jut el hozzá.
- **Kiesésnél az utolsó jó adat marad.** A válaszok egy napig transientekben
  maradnak, és az API saját gyorsítótár-ideje után frissülnek (áttekintés 1,
  vonal 5, vonallista 60 perc). Ha a frissítés nem sikerül, a régi példány
  jelenik meg, figyelmeztetéssel. Egy 30 másodperces zár megakadályozza, hogy
  párhuzamos oldalletöltések ugyanazt a kulcsot frissítsék.
- **A hibaüzenet a szerkesztőknek szól.** Ha nincs adat, a látogató nem lát
  semmit, a szerkesztő látja az okát.
- **Nincs build-lépés.** A szerkesztői szkript a WordPress `wp.*` globálisait
  használja. A vonalválasztót egy csak szerkesztőknek elérhető REST-végpont
  tölti fel.

## Tesztek

- 27 PHPUnit-teszt a WordPresst nem igénylő osztályokra: API-kliens,
  gyorsítótár, statisztika, vonalfeloldás és HTML-escape. PHP 8.1–8.4 alatt
  futnak GitHub Actionsön és GitLab CI-on.
- WordPress Coding Standards és PHPCompatibilityWP; a WordPress Plugin Check
  nem talál hibát a kiadott zipben.
- Kézzel, WordPress 7.2-n, bekapcsolt `WP_DEBUG` mellett: mindkét blokk a
  szerkesztőben és az oldalon, a shortcode-ok, a WP-CLI-parancsok, a magyar
  fordítás és az eltávolításkori takarítás.

## Kipróbálás

A klónban a `./bin/demo.sh` Dockerben elindít egy WordPresst a pluginnal és
egy demóoldallal; a `./bin/demo.sh stop` eltávolítja. Meglévő oldalra a
[kiadási oldalról](https://github.com/bozsikarmand/budapest-transit-delays-wp/releases)
letölthető zip tölthető fel.

## Korlátok

Az adat annyit fed le, amennyit a BKK valós idejű feedje jelent; egyes
metróvonalak keveset vagy semmit. A plugin még nincs fent a WordPress.org
könyvtárában.

## Készítés

Claude Code-dal készült. A plugint én terveztem, és minden változtatást
átnéztem.
