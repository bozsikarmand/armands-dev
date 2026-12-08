---
title: "Cloudflare Tunnel ingress"
type: projects
url: /hu/projects/cloudflare-tunnels/
---
A homelab webes felületei Cloudflare Tunnelen keresztül érhetők el. A hálózat
peremén egyetlen bejövő port sincs nyitva, és az otthoni kapcsolat IP-címe
egyetlen DNS-rekordban sem szerepel.

## Hogyan működik

- **Egy edge VM** systemd-szolgáltatásként futtatja a `cloudflared`-t. Ez
  kimenő kapcsolatot tart a Cloudflare felé; a kérések ezen jönnek vissza a
  hálózaton belüli Traefikhez.
- **A DNS-rekordok** a tunnelre mutatnak, nem IP-címre. A
  [Homelab Orchestrator](/hu/projects/homelab-orchestrator/) egy szolgáltatás
  telepítésekor létrehozza a rekordot és a tunnel-útvonalat.
- **Cloudflare Access** védi az admin felületeket (az orchestrator, az Argo
  CD, a Grafana, az OpenBao, a GitLab és mások): e-mail-engedélylista
  egyszer használatos PIN-kóddal és 24 órás munkamenettel. Az
  identitásszolgáltatónál csak az adminkonzol védett, hogy a bejelentkezési
  végpontok elérhetők maradjanak az alkalmazások számára.
- **Minden más**, például az SSH, a container registry és az adatbázisok,
  csak WireGuardon vagy jump hoston át érhető el, kizárólag kulcsos SSH-val.

## Miért

Egy otthoni hálózat ne fogadjon kapcsolatot az internetről. A tunnel a
bejövő forgalmat kimenő kapcsolattá alakítja, az Access pedig
identitás-ellenőrzést tesz minden kérés elé, mielőtt bármely szolgáltatáshoz
érne.
