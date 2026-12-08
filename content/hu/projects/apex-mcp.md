---
title: "apex-mcp"
type: projects
url: /hu/projects/apex-mcp/
---
Egy nyílt forrású MCP-szerver forkja, amellyel AI-kliensből lehet Oracle APEX
24.2 alkalmazásokat építeni és módosítani. A szerver és szinte a teljes kód
az eredeti szerzőtől származik (MIT-licenc). Az én részem egy javítás, amitől
saját üzemeltetésű adatbázissal is működik, és egy biztonsági audit.

## Mit csinál a szerver

Alkalmazásokat, oldalakat, régiókat, elemeket, dinamikus akciókat,
diagramokat és megosztott komponenseket hoz létre úgy, hogy ugyanazokat a
`wwv_flow_imp_page` PL/SQL-hívásokat generálja és futtatja, amelyeket az APEX
saját importja is használ. Az eredeti README 86 eszközt sorol fel 15
kategóriában; a jelenlegi kód 120-at regisztrál. Python, FastMCP és az
oracledb thin driver, így nem kell Oracle Instant Client. Stdio-n,
streamable HTTP-n és SSE-n kommunikál.

## Az én változtatásaim

- **Saját üzemeltetésű Oracle.** Az eredeti Oracle Autonomous Database-t
  várt mTLS-wallettel. A wallet most opcionális, így a szerver helyi Oracle
  Free adatbázison is fut, például az
  [Oracle APEX fejlesztői környezetemen](/hu/projects/oracle-apex-dev/).
- **Nincs ping az `is_connected()`-ben.** A hálózat lezárta a tétlen
  TCP-kapcsolatokat, a ping ezután „nincs kapcsolat”-ot jelzett, és
  blokkolta a hívókat. Az ellenőrzés már nem pingel; egy lekérdezés szükség
  esetén újracsatlakozik.

## A biztonsági audit

Az `audit/` mappában leltár, fenyegetésmodell, területenkénti megállapítások
és javítási terv van. Az összesített érettség 28,8% lett. A két kritikus
megállapítás:

1. A HTTP- és SSE-átvitelnek **nincs hitelesítése**.
2. Az `apex_run_sql` **tetszőleges DML-t és DDL-t** futtat.

A magas súlyosságúak között van a csak az aposztrófot escape-elő generált
PL/SQL, az egyetlen közös importmunkamenet, és a kliens-konfigurációban
tárolt hitelesítő adatok. A repóban nincs CI.

## Tanulság

A szerver hasznos rutin APEX-munkához helyi fejlesztői adatbázison. Az audit
megmutatja, mi kellene ahhoz, hogy hálózatra kerülhessen: hitelesítés az
átvitelen, szűkebb SQL-eszköz és rendes escape-elés a generált kódban.
