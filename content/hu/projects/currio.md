---
title: "currio: tanulótárs egy egyetemi szakhoz (prototípus)"
type: projects
url: /hu/projects/currio/
---
Kétnyelvű (magyar és angol) tanulótárs egyetemi tantervekhez: tárgyankénti
útmutatók, kvízek, tanulókártyák, interaktív algoritmus-vizualizációk,
haladáskövetés és helyi AI-tutor. A pilot a Szegedi Tudományegyetem
programtervező informatikus BSc szakát fedi le, mind a hat félévet, nappali
és levelező tagozaton. Nem hivatalos egyetemi oldal. A kód privát.

## Funkciók

- **Szaknézet:** félévrácsok, kreditösszesítők és előfeltétel-térkép.
- **Tárgyoldalak:** miről szól a tárgy, mire épül, vizsgatippek.
- **Gyakorlás:** kvízek magyarázattal, tanulókártyák SM-2 ismétléssel, többféle
  feladattípus és rendezőalgoritmusok lépésenkénti vizualizációja.
- **Haladás:** kreditszámláló 180-ig, kvízelőzmények.
- **AI-tutor:** a tananyagból válaszol forrásmegjelöléssel, visszakereséssel
  (pgvector) és helyi modellel Ollamán.
- **Teljes szöveges keresés**, világos és sötét mód.

## Döntések

- **Teljesen saját üzemeltetésű:** a Next.js 15, a PostgreSQL 16 pgvectorral
  és az Ollama Docker Compose-ban fut; nem kell felhőszolgáltatás vagy
  API-kulcs.
- **A tartalom TypeScript-fájlokban**, nem az adatbázisban, így a kóddal
  együtt verziózott.
- **Nyelvfüggetlen kártyakulcsok,** így az ismétlési ütemezés nyelvváltáskor
  is megmarad.
- **A tutor nem omlik össze:** Ollama nélkül kulcsszavas keresésre vált, és
  megmondja, hogyan indítható a modell.
- **Saját hitelesítés:** sütialapú JWT-munkamenetek és argon2id
  jelszó-hash-ek.

## Állapot

Prototípus (0.1.0-s verzió) nagy mennyiségű tartalommal, automatikus tesztek
még nincsenek.
