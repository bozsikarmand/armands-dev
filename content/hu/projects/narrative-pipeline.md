---
title: "Narrative Pipeline"
type: projects
url: /hu/projects/narrative-pipeline/
---
Unity-csomag, amely egy narratív játék szövegét a forgatókönyvtől a
lokalizált, tesztelt buildig viszi, egy kis játszható demóval angolul és
magyarul.

## A probléma

Egy narratív játékban a szöveg a fejlesztés végéig változik, és minden
változtatás elronthat egy fordítást: egy sor elveszíti a fordítását, egy
hosszabb magyar mondat már nem fér el a dobozában, vagy egy ág, amit senki
sem játszik végig, hibával ér véget. Ezek a hibák általában kézzel, későn
derülnek ki.

## Mit csinál

- **Stabil sorkulcsok:** az Ink-forgatókönyv minden sora kulcsot kap, amely
  túléli a szerkesztést, így a fordítás a sorához kötve marad.
- **Lokalizációs kör:** a szöveg PO-fájlként megy a fordítókhoz (Poedit-tel
  szerkeszthető), és Unity String Table-ökként jön vissza.
- **Ellenőrzések:** helyőrzők, hosszkorlátok és TextMeshPro-renderellenőrzés a
  játék minden szövegméretében, így a dobozából kilógó sor hibát ad.
- **Végigjátszási tesztek:** minden történet minden ága automatikusan lefut
  minden nyelven; a riport felsorolja a befejezéseket, és jelenettérképet rajzol.
- **Fordítási QA:** offline eszköz, amely a forrással veti össze a fordítást
  (szójegyzék, helyőrzők, hossz, írásjelek), és egy helyi modelltől
  megkérdezheti a megszólítást, a hangnemet és a jelentést. A modell csak
  jelez, sosem ír át.
- **Történetgenerátor:** egy modell briefből Ink-történetet ír, a kód minden
  lépést ellenőriz, és az eredmény ugyanazon a pipeline-on megy át, mint egy
  kézzel írt történet.

Minden lépés parancssorból fut, és a CI minden pushnál lefuttatja őket GitHub
Actionsön és GitLab CI-on is.

## A demó

Két rövid, elágazó történet, egy történetmenüből választva, billentyűzettel
vagy egérrel játszható. A beállítások menüben állítható a szöveg sebessége és
mérete, bekapcsolható a magas kontraszt, és váltható a nyelv; a történet
ugyanattól a sortól folytatódik az új nyelven.

## Döntések

- **Ink és PO** saját formátum helyett: az írók és a fordítók a már ismert
  eszközeiket használhatják.
- **Kódos ellenőrzés minden modell előtt:** a determinisztikus ellenőrzések a
  golden készletben minden beültetett szójegyzék-, helyőrző- és hosszhibát
  megtalálnak téves riasztás nélkül; egy 8B-s helyi modell a 112 helyes sorból
  27-et jelölt meg, ezért a kimenete olvasnivaló lista, nem kapu.
- **A modell szerepe rögzítve van:** a generált történet fejléce megnevezi a
  modellt, a briefet és a dátumot.

## Közreműködők

AI kódolási asszisztenssel (Claude Code) készült az irányításom alatt; a
döntéseket én hoztam, az eredményt én néztem át és teszteltem. A második
történetet, a *Night Ferry*-t a történetgenerátor írta. Külső részek: Ink
(inkle), Unity-csomagok és az Atkinson Hyperlegible Next betűtípus. A
demóban a betűtípuson kívül nincs grafika vagy zene.
