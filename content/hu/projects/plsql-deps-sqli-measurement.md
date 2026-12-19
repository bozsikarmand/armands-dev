---
title: "A plsql-deps SQL-injection-ellenőrzőjének mérése"
type: projects
url: /hu/projects/plsql-deps-sqli-measurement/
---
A [plsql-deps](/hu/projects/plsql-deps/) része. A `sqli` alparancs a dinamikus
SQL-t követi — `EXECUTE IMMEDIATE`, `OPEN ... FOR`, `DBMS_SQL.PARSE`, a
`DBMS_XMLGEN` query-API-k és az APEX-megfelelők — vissza az őt elérő értékekig,
és jelzi, hol változtathatja meg támadó által vezérelt bemenet a lefutó
utasítást. Egy ilyen ellenőrző csak akkor hasznos, ha tudjuk, milyen gyakran van
igaza. Ez egy mérés leírása, amivel ezt próbáltam kideríteni, és a mérésből
született négy javításé.

## Módszer: előbb címke, aztán futtatás

A saját eszköz értékelésének kockázata, hogy a saját válaszai alapján
osztályozod. Ennek elkerülésére az alapigazságot **vakon** címkéztem: minden
dinamikus SQL-helynél elolvastam a környező kódot, és rögzítettem egy verdiktet
— `safe`, `low`, `second-order` vagy `injectable` —, mielőtt megnéztem, mit jelez
az eszköz. Csak ezután futtattam és vetettem össze.

A korpusz nyolc nyílt PL/SQL-kódbázis, eltérő stílussal és mérettel:
teszt-keretrendszerek, segédkönyvtárak, egy APEX-biztonsági eszköz és egy
adatbázis-monitorozó csomag. Együtt **212 kézzel címkézett helyet** adtak. Hatot
teljesen címkéztem; a két legnagyobbat determinisztikusan mintáztam (rögzített
random seed minden hely reprodukálható osztályozása felett), így a minta pontosan
újraelőállítható. Egy script minden kódbázison lefuttatja az ellenőrzőt, és
felépít egy tévesztési mátrixot — várt kontra jelzett súlyosság —, plusz a
recallt, a `high`-predikciók precizitását és a pontos egyezés arányait.

Egy szabály tartotta tisztán a mérést: **egy security-tool első mércéje a
recall.** Egy kihagyott injekció sokkal rosszabb, mint egy téves riasztás, ezért
egyetlen javítás sem cserélhetett el valódi találatot tisztább számokért.

## Kiindulás

Az első futás már megmutatta a probléma alakját: a recall gyakorlatilag teljes
volt, a precizitás viszont közepes. Az ellenőrző egyetlen valódi injekciót sem
hagyott ki, ám a `high`-predikcióinak csak kb. **74%-a** volt valódi, és a pontos
súlyosság-egyezés **75%** körül állt. A téves pozitívok nem voltak
véletlenszerűek — csoportokba álltak, és mindegyik egy-egy konkrét gyengeségre
mutatott.

A futás a saját hibámat is elkapta. Egy csomagban tizennégy helyet safe-nek
címkéztem; az eszköz nem értett egyet, és `high`-nak jelezte. Újraolvasva az
eszköznek volt igaza: egy publikus paraméter egy database-link-névbe ágyazva
került a `FROM` záradékba, amit azzal hibáztam el, hogy csak a
bind-placeholdereket néztem. Javítottam az alapigazságot — hogy a címkék és az
eszköz eltértek, pontosan ez hozta felszínre a hibát, ami a két független menet
összevetésének a lényege.

## Négy javítás

1. **A feltételes fordítás direktívái törték a blokk-elemzést.** A `$END` sima
   `END`-ként tokenizálódott, így minden utána deklarált alprogram elvesztette a
   package-scope-ját — két téves-pozitív csoportként mutatkozva (privát helperek
   publikus belépési pontnak nézve, romló package-változó-követés). Javítva a
   direktívák egyetlen tokenként kezelésével; a valódi injekciók `high`-recallja
   90%-ról 97%-ra nőtt.
2. **Egy ref-cursor overloadot string-sinknek vett.** A
   `DBMS_XMLGEN.NEWCONTEXT`/`GETXML` egyik overloadjának argumentuma lefordított
   kurzor, nem SQL-string. A ref-cursor érték string-taint nélküli kezelése hat
   téves riasztást szüntetett meg, a valódi string-overloadokat érintetlenül
   hagyva.
3. **Egy konstans eredményű builder „átmoshatta" az argumentum-taintet.** Egy
   rögzített sablont visszaadó — argumentumait bindelő, nem konkatenáló — helper
   pusztán azért kapott `high`-t, mert publikus értéket adtak át neki. A
   visszatérés előbbi ellenőrzése, és a hívás safe-nek vétele, ha a visszatérés
   tainten mentes, megoldja az általános esetet a konkatenáló eset gyengítése
   nélkül.
4. **A kézi `ENQUOTE_LITERAL` idiómát nem ismerte fel.** A kód gyakran kézzel
   escape-el (`'...'' || replace(x, '''', '''''') || ''''`) a `DBMS_ASSERT` hívása
   helyett. Ez helyes hatástalanítás, és most felismeri — de csak ha az
   aposztrófokat tényleg duplázza; a duplázás nélküli körbezárás továbbra is
   jelzett.

A scope-javítás hozta a legtanulságosabb pillanatot: a helyretétel *felfedett*
egy valódi false negative-et, amit a bug addig elfedett — egy valódi injekciót,
amit a hibás elemzés rossz okból kapott el. Egy parser-bugra épülő „detektálás"
nem detektálás, ezért megtartottam a javítást, és dokumentáltam a korlátot a
véletlen eredmény megőrzése helyett.

Minden javításhoz regressziós teszt tartozik, és mindegyiket egy **kilencedik, a
mérésben nem szereplő kódbázison** validáltam, hogy a változás általánosodjon, ne
a megnézett nyolchoz illeszkedjen. Ott a parser-fix tizenhét félre-scope-olt
alprogramot javított, egyetlen verdiktet sem változtatott, és függetlenül
reprodukálta a ref-cursor téves pozitívot.

## Hol állt meg a mérés

| | Kiindulás | Négy javítás után |
|---|---|---|
| Recall a valódi injekciókra | 100% | 100% |
| — ebből `high`-ként jelezve | 90% | 97% |
| Téves `high` a safe helyeken | 18 | 7 |
| `high`-predikciók precizitása | 74% | 87% |
| Pontos súlyosság-egyezés | 75% | 84% |

A maradó téves pozitívoknak közös okuk van, és ezt meghagytam: egy publikus
paraméter lokális SQL-builderbe jut, de csak bind-változóként vagy korlátos
számként, soha szövegként konkatenálva. Ennek bizonyításához teljes eljárásközi
adatfolyam kellene, ami precizitást vesz recall-kockázat árán — egy
security-ellenőrzőnél rossz csere. A tisztességes kimenet ezeket az eszköz
konzervatív precizitás-plafonjaként megnevezni, nem elfinomkodni.

## Mit vittem el belőle

- **A vak címkézés megéri az árát.** A legértékesebb eredmény nem egy
  eszköz-javítás volt, hanem a saját tizennégy mislabelem elkapása — ami csak
  azért történt meg, mert a címkék és az eszköz egymástól függetlenül készültek.
- **Egy tiszta javítás elrejtett bugot leplezhet le.** A parser-hiba eltávolítása
  egy véletlen detektálást látható false negative-vé fordított: előrelépés, de
  csak ha megméred, és nem ragaszkodsz a szerencsés eredményhez.
- **A precizitás és a recall nem szimmetrikus egy security-toolnál.** Három
  javítás recall-veszteség nélkül szüntetett meg téves pozitívokat; a negyediket
  éppen azért hagytam meg, mert az eltávolítása recall-kockázatot vitt volna be.

A négy javítás külön, egyenként átnézhető változásként született meg, mindegyikhez
saját teszttel, és mostanra mind beolvadt az eszköz fő ágába. A mérési keret — a
címkék, az összevető script és az eredmények — az eszköz mellett marad, hogy a
számok reprodukálhatók legyenek, és a következő változás ugyanígy mérhető legyen.

## Köszönet

AI segítségével készült. A mérést én terveztem, az alapigazságot én címkéztem, és
minden változtatást átnéztem.
