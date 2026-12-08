---
title: "Homelab Kubernetes-klaszter"
type: projects
url: /hu/projects/homelab-k3s/
---
Egycsomópontos k3s klaszter Argo CD-vel, a
[Homelab Orchestrator](/hu/projects/homelab-orchestrator/) egyik
szolgáltatásaként telepítve. Ez a homelab GitOps-része: ami rajta fut, az
Gitben van deklarálva, és az Argo CD tartja szinkronban.

## Hogyan épül fel

- **Egy VM**, amelyet az OpenTofu Proxmoxon provizionál, mint bármely más
  szolgáltatást, telepítéskor beállított teljes lemeztitkosítással és
  virtuális TPM-mel.
- **k3s** rögzített verziójú, ellenőrzőösszeggel ellenőrzött binárisból, a
  beépített Traefik kikapcsolva, mert a bejövő forgalmat a homelab saját
  Traefikje és a Cloudflare Tunnel kezeli.
- **Argo CD** rögzített verzióban, a hivatalos manifestekből.
- **Hozzáférés:** az Argo CD felülete csak Cloudflare Accessen át érhető el.

## Mi fut rajta

Az első Argo CD-alkalmazás a **Falco** futásidejű biztonsági monitorozás, Helm
chartból, automatikus szinkronnal, törléssel és önjavítással. A homelab többi
szolgáltatása VM-ként vagy konténerként fut, közvetlenül az orchestrator
kezelésében.

## Egy kernelrészlet

Az Oracle Linux 9 alapértelmezett kerneléből (UEK) hiányoznak a k3s-hez
szükséges iptables-matchek, ezért a VM a Red Hat-kompatibilis kernellel indul.
