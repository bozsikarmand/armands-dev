---
title: "plsql-deps"
type: projects
url: /hu/projects/plsql-deps/
---
Parancssori eszköz Oracle PL/SQL-sémákhoz és a rájuk épülő APEX-alkalmazásokhoz.
Egy változtatás élesítése előtt három kérdésre válaszol: mit érint, mit nem
használ semmi, és hol juthat el felhasználói bemenet dinamikus SQL-ig.

## Miért nem elég az adatszótár

Az Oracle már nyilvántartja az objektumszintű függőségeket. Azt viszont nem,
hogy **melyik alprogram** mit hív vagy olvas, és hogy **mire hivatkozik az
APEX-alkalmazás és az ütemezett jobok**. A plsql-deps mindkettőt hozzáteszi:

| Forrás | Él |
|---|---|
| `DBA_DEPENDENCIES` | objektum függ objektumtól |
| PL/Scope `DBA_IDENTIFIERS` | alprogram hív alprogramot |
| `DBA_IDENTIFIERS` + `DBA_STATEMENTS` | alprogram táblát olvas vagy ír |
| `DBA_SCHEDULER_JOBS` | job alprogramot futtat |
| APEX-export | oldal, folyamat vagy régió objektumra hivatkozik |

A [Késésfigyelő APEX-változat](/hu/projects/budapest-transit-delays-apex/) sémáján (14
csomag, 28 tábla, 9 nézet, 9 ütemezett job, 12 oldalas APEX-app) egy tábla
módosítása 13 egységet érint; csak az objektumszintű függőségek alapján 27
lenne.

## Parancsok

- `snapshot`: JSON-fájlba menti az adatszótár metaadatait, így a többi
  parancs adatbázis nélkül fut.
- `impact OBJEKTUM[.ALPROGRAM]`: mit érint a változás, mélységkorláttal.
- `graph`: JSON, Mermaid, DOT vagy önálló HTML-oldal, objektum- vagy
  alprogramszinten.
- `unused`: amire semmi nem hivatkozik, átnézendő jelöltként.
- `sqli`: dinamikus SQL-injection kereső (a 0.2.0 újdonsága).

Az APEX-bemenet lehet az olvasható `.apx` export (APEX 24.2+) vagy a klasszikus
szétbontott export.

## Az `sqli` parancs

Megkeresi az `EXECUTE IMMEDIATE`, `OPEN ... FOR`, `DBMS_SQL.PARSE`, `APEX_EXEC`
hívásokat és az APEX „SQL-t visszaadó függvénytörzseit”, majd az SQL-szöveg
minden részét visszaköveti a helyi változókon és értékadásokon át.

| Honnan jön az érték | Súlyosság |
|---|---|
| Publikus alprogram paramétere | magas: bármely hívó dönt az SQL szövegéről |
| APEX munkamenet-állapot (`:P1_X`, `V('P1_X')`, `&P1_X.`) | magas: a felhasználó gépeli be |
| Privát vagy beágyazott alprogram paramétere | a hívóit követi; alacsony, ha minden hívó konstanst ad át |
| Táblából vagy kurzorból olvasott érték | közepes: másodrendű injection |
| Adatszótár-nézetből vett objektumnév | alacsony |
| Implicit dátumkonverzió | alacsony: oldalirányú injection az NLS-formátumon át |

- **Szanitizálók**, például a `DBMS_ASSERT.ENQUOTE_LITERAL`, a
  `SIMPLE_SQL_NAME` és az `APEX_ESCAPE.ENQUOTE_LITERAL`, valamint a literálok és
  a kötött változók biztonságosnak számítanak. A `DBMS_ASSERT.NOOP`-ot jelzi,
  mert az semmit sem ellenőriz.
- **APEX-helyettesítések:** egy `&ITEM.` sztring PL/SQL-ben vagy SQL-ben magas
  súlyosságú, azzal a tanáccsal, hogy a `:ITEM` kötött változó kerüljön a
  helyére.
- **Elérhetőség:** snapshottal minden találat felsorolja azokat az
  APEX-komponenseket és ütemezett jobokat, amelyek a hívási gráfon át elérik.
- **Kimenet:** szöveg, JSON vagy SARIF 2.1.0, a `--fail-on` kapcsolóval
  CI-kapuként is; a README a GitHub code scanningbe való feltöltést is
  bemutatja.

A Késésfigyelő sémáján egy találatot ad: egy beágyazott, kötegelt törlő
segédeljárást, amelynek mind a hat hívási helye konstanst ad át. A mellékelt
demócsomag 10 találatot ad: 6 magas, 2 közepes, 2 alacsony.

A `sqli`-t nyolc nyílt PL/SQL-kódbázison mértem, vakon címkézett alapigazsággal; a
leírás és a belőle született négy javítás itt:
[A `sqli` ellenőrző mérése](/hu/projects/plsql-deps-sqli-measurement/).

## Korlátok

Az `sqli` statikus ellenőrzés egy kis PL/SQL-olvasóval, nem teljes parser és
nem adatfolyam-motor. Az értékeket egy forrásegységen belül követi, a
csomagok között átadottakat nem. A dinamikus SQL láthatatlan az adatszótár
számára, ezért az `unused` jelölteket ad, nem ítéletet. A találatok
átnézendő tételek.

## Tesztek

A tesztek egy fixture-sémán futnak adatbázis nélkül; egy integrációs
tesztkészlet Oracle AI Database 26ai Free konténer ellen fut. A CI ruffot,
szigorú módú mypy-t és pytestet futtat.

## Közreműködők

AI-támogatással készült. Az elemzést én terveztem, és minden változtatást
átnéztem.
