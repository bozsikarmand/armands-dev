---
title: "Nexus: moduláris üzleti platform (prototípus)"
type: projects
url: /hu/projects/nexus/
---
Prototípus platform önkéntesekkel és beosztásokkal dolgozó kis
szervezeteknek. Egy szervezet Laravel 12 + React 19 appjaként indult, és most
moduláris, több bérlős Oracle APEX-alkalmazásba költözik, ahol minden
szervezet csak a használt moduljait kapja meg. A kód privát.

## Egy appból platform

Az eredeti app (Laravel 12, React 19, Laravel Reverb a WebSockethez) egy
szervezet frontszemélyzetét szolgálta ki: előadások, jelentkezések,
beosztások és munkaórák. Ugyanezekre az építőkockákra (felhasználók,
szerepkörök, beosztás, munkaidő, értesítések) más kis szervezeteknek is
szükségük van, ezért az APEX-átültetés modulos platformként készült, nem egy
app másolataként.

## Architektúra

- **Három séma:** `LIB` a közös tábláknak (felhasználók, munkamenetek,
  események, RBAC, bérlők, modulok, konfiguráció), `NXS` a domaintábláknak, és
  egy parsing séma az APEX-workspace-nek.
- **Több bérlő:** minden tábla bérlőre szűr; minden bérlőnek saját
  bekapcsolt modulkészlete van.
- **RBAC:** szerepkörökbe csoportosított jogosultságok egy PL/SQL-csomagban,
  modulonkénti jogosultsági sémákkal.
- **Modulonként egy app:** a mag, az MFA, a felhasználó- és
  jogosultságkezelés, az üzenetküldés, a központi bejelentkezés és minden
  üzleti modul külön APEX-alkalmazás közös munkamenettel és egy közös
  „Modulok” menüvel.
- **Forrás Gitben:** az appok APEXlangban, az APEX szöveges formátumában
  élnek (APEX 26.2-n), így minden változás átnézhető diff.

## Modulok

- **Beosztás és személyzet:** helyszínek, előadások, jelentkezések,
  szerepkörös beosztások, munkaórák és munkaóra-riport, ideiglenes
  beosztások, naptár, GDPR-hozzájárulás és anonimizálás, web push értesítések
  felhasználónkénti beállítással, REST API ORDS-en, magyar és angol felület,
  világos és sötét téma. Egy ütemezett job `JSON_TABLE`-lel importálja az
  évad műsorát a helyszín nyilvános JSON API-jából; ez váltotta a HTML-ből
  kaparást, ami törékeny volt.
- **Állatszállítás:** önkéntesek, szállítások és mentőközpontok, OSRM-ből
  számolt menetidővel (egy órára gyorsítótárazva, légvonalas tartalékkal),
  legrövidebb úttal, alternatív útvonalakkal és Nominatim-geokódolással. Az
  [Ambulanc](/hu/projects/ambulanc/) ötletét folytatja.
- **MFA:** TOTP, e-mailes kód és 8 helyreállító kód, felhasználónkénti
  módszer-sorrenddel és az e-maillel mint tartalékkal.
- **Számlázás:** egyelőre csak a képernyők; az adóhatósági API-hoz még nincs
  kapcsolat.

## Döntések

- **Soha nem írunk az APEX belső tábláiba.** A változások az
  exportformátumon és az APEX API-kon mennek át, mert a közvetlen DML
  megkerüli az APEX saját kezelését, például a titkosítást.
- **A buktatók le vannak írva.** Minden repó számozott listát vezet az
  átültetés közben talált APEX-csapdákról, hogy ne kelljen kétszer
  megtalálni őket.

## Állapot

Prototípus. Nincs automatikus tesztkészlet; az appokat Playwrightos
végigjárással ellenőriztem. A telepítés egy GitLab CI job saját runneren.
