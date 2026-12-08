---
title: "wispr-assist"
type: projects
url: /hu/projects/wispr-assist/
---
Kis linuxos segédprogram, amely kéz nélkülivé teszi a Wispr Flow diktálást:
ébresztőszó indítja, csend állítja le, és a szöveget Enterrel elküldi, ha a
megfelelő ablak van fókuszban. Nem hivatalos segédprogram, a Wisprhez nincs
köze.

## A probléma

Egy kódoló agentnek diktálni még mindig három billentyűnyomást kívánt: egyet
az indításhoz, egyet a leállításhoz és egyet a küldéshez. Ha a kéz épp mással
foglalt, ez üzenetenként három megszakítás.

## Hogyan működik

1. **Ébresztőszó:** az openWakeWord offline figyeli a „hey jarvis” szót.
   Semmi nem hagyja el a gépet.
2. **Indítás:** egy virtuális billentyűzet (Linux `uinput`) lenyomja a Wispr
   Flow diktálóbillentyűjét.
3. **Leállítás:** energiaalapú csendérzékelés újra lenyomja a billentyűt.
4. **Küldés:** amikor az átirat megjelenik a vágólapon, és a fókuszban lévő
   ablak egyezik a céllal (alapból az OpenCode terminál), Entert nyom. A
   fókuszban lévő ablakot a Wispr GNOME-bővítményéből olvassa D-Buson.

systemd felhasználói szolgáltatásként fut.

## Döntések

- **`uinput` a kijelzőszerver API-ja helyett:** így a billentyűinjektálás
  Waylanden és X11-en is ugyanúgy működik.
- **Teljes billentyűkiosztás a virtuális eszközön:** a csak két billentyűs
  eszközt a libinput és a Chromium nem tekinti billentyűzetnek.
- **Szükség esetén a Wispr Flow újraindítása, legfeljebb percenként egyszer:**
  a Wispr Flow csak induláskor keres billentyűzeteket, így a később
  létrehozott virtuális billentyűzetet nem látja.

## Állapot

Egyetlen Python-szkript (numpy, SoundCard, python-uinput, openWakeWord, ONNX
Runtime) a saját GNOME-os környezetemre. Tesztek nincsenek.
