---
title: "Oracle APEX fejlesztői környezet"
type: projects
url: /hu/projects/oracle-apex-dev/
---
Konténerizált Oracle-környezet PL/SQL- és APEX-fejlesztéshez és oktatáshoz:
Oracle AI Database 26ai Free, APEX 24.2, ORDS 25.4, SQLcl és SQL*Plus, egyetlen
telepítőszkripttel indítva. Linuxon, macOS-en (Intel és ARM) és WSL2-n fut,
angol és magyar dokumentációval.

Fejlesztői és oktatási környezet, nem éles üzemre készült.

## Mi van benne

- **Docker Compose** két szolgáltatással: az adatbázis és egy Oracle Linux 9
  menedzsmentkonténer ORDS-szel, SQLcl-lel és a klienseszközökkel.
- **Reverse proxy:** alapból Traefik, alternatívaként Caddy vagy Nginx Proxy
  Manager. Az ORDS önállóan vagy Tomcaten fut.
- **Titkok:** a jelszavak Bitwardenből, Vaultwardenből, Infisicalból,
  Podman-titkokból vagy kézi megadásból jönnek, jelszóházirend szerint
  ellenőrizve.
- **PL/SQL-könyvtár:** 12 `lib_*` csomag (hitelesítés, munkamenetek, MFA,
  titkosítás, jelszó, levelezés, naplózás és mások) és számozott migrációk.
- **AI-eszközök:** SQLcl-alapú MCP-szerver `docker exec`-en át, és Claude
  Code-agentek APEX-biztonsági átnézéshez és PL/SQL-hangoláshoz.
- **Telepítési példák:** Proxmox VM-ek OpenTofuval és cloud-inittel,
  SOPS/age, Cloudflare Tunnel, Helm chart és éles Compose-fájlok.

## Döntések

- **Egy parancs, aztán munka.** Az `install.sh` mindent felépít és elindít;
  a `--clean` és a `--no-cache` tiszta újrakezdést ad.
- **Nincs jelszó a parancssorban.** Egy biztonsági kör kivette az `eval`-t a
  titkok kimenetéről, a `CONNECT`-et `/nolog` burkolófájlokba tette, hogy a
  jelszó ne látsszon a folyamatlistában, a tulajdonosra korlátozta az
  ideiglenes SQL-fájlokat, és konfigurációs táblába költöztette az MFA
  titkosítókulcsát.

## Korlátok

Nincs tesztkészlet. A CI felépíti a képeket, és verziócímkéknél publikálja
őket.
