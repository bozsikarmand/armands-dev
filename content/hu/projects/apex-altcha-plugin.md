---
title: "apex-altcha-plugin"
type: projects
url: /hu/projects/apex-altcha-plugin/
---
Oracle APEX oldalelem-plugin, amely külső CAPTCHA-szolgáltatás nélkül védi
az űrlapokat az automatikus beküldésektől. Az adatbázis aláírt SHA-256
feladványt ad ki, a böngésző a másodperc töredéke alatt megoldja, az elem
validációja pedig ellenőrzi a munkabizonyítékot, az aláírást, a lejáratot és
az egyszeri felhasználást. Az [ALTCHA](https://altcha.org) v1
payload-formátumát használja.

## Miért

A reCAPTCHA és a hCaptcha harmadik félnek küldi a látogató adatait, és az
EU-ban hozzájárulás kell hozzájuk. A munkabizonyíték teljes egészében az
APEX-példányon belül fut: nincs süti, nincs követés, nincs képes feladvány.

## Döntések

- **HMAC DBMS_CRYPTO nélkül.** A HMAC-SHA256 `STANDARD_HASH`-ből és
  `UTL_RAW`-ból épül, így a parsing sémának nem kell extra jog. Egy pár
  kattintással importálható pluginhoz ne kelljen DBA.
- **Állapotmentes a beküldésig.** A challenge-eket aláírja, nem tárolja. A
  hamisított challenge az aláírás-ellenőrzésen bukik el, a módosított
  lejárat a hash-ellenőrzésen. Az elfogadott aláírások lejáratig egy kis
  táblába kerülnek, így egy megoldás csak egyszer használható.
- **Saját widget az ALTCHA web component helyett.** Kb. 140 sor JavaScript,
  így az elem ugyanúgy viselkedik, mint bármely APEX-elem: oldalbeküldés,
  hibamegjelenítés a témán keresztül, szövegüzenetek a fordításhoz. A
  keresés Web Workerben fut; ha a Content Security Policy tiltja a `blob:`
  workert, a fő szálon.

## Tesztek

- **29 PL/SQL-teszt:** SHA-256- és HMAC-vektorok (FIPS 180-2, RFC 4231),
  kibocsátás, megoldás, manipulált payloadok, lejárat és replay.
- **Node-tesztek:** a böngészőoldali megoldó.
- **CI:** mindent lefuttat Oracle Database 23ai Free ellen, és ellenőrzi,
  hogy a generált plugin-fájl egyezik a forrásokkal.
- **Böngészős teszt:** egy valódi APEX-bejelentkező oldalon futó
  Playwright-teszt olyan hibát talált, amelyet az egységtesztek nem
  foghattak meg. Az APEX újratöltés nélkül jeleníti meg a validációs
  hibákat, így a widgetben felhasznált megoldás maradt. Most minden
  beküldés után új challenge-et kér.

## Korlátok

A munkabizonyíték minden beküldés költségét megemeli, de nem választja szét
az embert a géptől. Bejelentkező oldalon az APEX bejelentkezés-fékezése mellé
való.

Bővebben a blogposztban: [Munkabizonyíték-alapú CAPTCHA Oracle APEX-hez](https://armands.blog/hu/posts/munkabizonyitek-captcha-oracle-apex-hez/).

## Köszönet

Claude Code-dal készült. A plugint én terveztem, és minden változtatást
átnéztem.
