---
title: "budapest-transit-delays-n8n"
type: projects
url: /hu/projects/budapest-transit-delays-n8n/
---
n8n-workflow, amely figyeli a kiválasztott budapesti vonalakat, és
[ntfy](https://ntfy.sh)-n keresztül push-értesítést küld, ha késnek, ha
helyreállnak, és ha BKK-közlemény érinti őket. Az adatok a
[Késésfigyelő v3](/hu/projects/budapest-transit-delays-v3/) nyilvános API-jából jönnek.

## Működés

A workflow 5 percenként lekéri a vonallistát, az aktuális BKK-közleményeket
és a figyelt vonalak percenkénti mediánkésését. Egy Code node a legfrissebb
5 adatot tartalmazó perc mediánját veti össze a küszöbbel (alapból 180 mp).
Minden eseményről egyszer szól: a tartósan késő vonalat nem ismétli, a
helyreálláshoz pedig a küszöb kétharmada alá kell csökkennie a késésnek, így
a riasztás nem billeg. Az állapotot a workflow static datája tárolja.

## Döntések

- **A logika a szerkesztőn kívül.** A döntési logika tiszta függvény az
  `src/evaluate.js`-ben, egységtesztekkel. Egy build-szkript ágyazza be a
  Code node-ba, így a workflow-fájl generált, és a CI ellenőrzi, hogy egyezik.
- **Az adathiány nem helyreállás.** Ha egy vonal legfrissebb perce 10 percnél
  régebbi, megtartja a korábbi állapotát.
- **Csendes első futás.** Az első futás csak felírja a már kint lévő
  közleményeket, így a publikálás után nem érkezik meg az egész napi lista.

## Tesztek

- **Egységtesztek:** késés és helyreállás hiszterézissel, elavult és ritka
  adat, közlemények, magyar és angol szövegek.
- **End-to-end:** n8n 3.5.5 és ntfy Dockerben. A workflow 1 perces
  ütemezéssel publikálódik; négy futás után minden értesítésnek pontosan
  egyszer kell megérkeznie, ami igazolja, hogy az állapot megmarad a futások
  között.
- **Amit a teszt talált:** az API percei UTC-ben vannak, nem budapesti
  időben. Helyi idővel a workflow minden vonalat elavultnak látott, és nem
  szólt.

## Köszönet

Claude Code-dal készült. A workflow-t én terveztem, és minden változtatást
átnéztem.
