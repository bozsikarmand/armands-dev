---
title: "Saját üzemeltetésű GitLab"
type: projects
url: /hu/projects/selfhosted-gitlab/
---
GitLab CE saját runnerekkel és container registryvel, a
[Homelab Orchestrator](/hu/projects/homelab-orchestrator/) katalógusának
szolgáltatásaként telepítve. Az orchestrator saját pipeline-ja (tesztek,
képépítés, aláírás) ezen fut.

## Felépítés

- **GitLab CE** külön VM-en, rootless Podmanben, Keycloakos egyszeri
  bejelentkezéssel és a beépített container registryvel.
- **Két runner:** egy általános a validáló jobokhoz, és egy külön
  build-runner, amely csak képeket épít, szkennel és ír alá. A jobcímkék
  szétválasztják a kettőt, így függőségtelepítés sosem fut azon a gépen,
  amelyen az aláírókulcs van.
- **Hozzáférés:** a webes felület Cloudflare Accessen át érhető el; a
  registry és az SSH-s git csak VPN-en.
- **Mentés:** ütemezett `gitlab-backup` helyi megőrzéssel (alapból 7 nap) és
  opcionális, titkosított külső másolattal resticcel.

## Miért saját

A pipeline konténerképeket ír alá. Ha az építő és aláíró jobok a saját
runnereimen futnak, az aláírókulcs nem hagyja el az infrastruktúrámat. Az ár:
a kulcs nélküli cosign-aláírás nem működik, mert a nyilvános aláíró hatóság
nem fogad el identitástokent saját üzemeltetésű GitLabtól, ezért a képeket
kezelt kulcspár írja alá.

Az oldalon szereplő nyilvános repók továbbra is a gitlab.com-on vannak,
GitHub-tükörrel.
