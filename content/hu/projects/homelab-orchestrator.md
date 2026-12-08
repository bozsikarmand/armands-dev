---
title: "Homelab Orchestrator"
type: projects
url: /hu/projects/homelab-orchestrator/
---
Saját üzemeltetésű webalkalmazás infrastruktúra futtatására a saját
hardveremen. Az operátor felvesz egy hypervisor-hostot, a rendszer megerősíti,
majd a webes felületen egy katalógusból lehet szolgáltatásokat telepíteni.
Minden telepítés virtuális gépeket vagy konténereket hoz létre, beállítja a
DNS-t és a bejövő forgalmat, a generált hitelesítő adatokat pedig titoktárba
teszi.

A kód privát, mert a platformból termék lehet. Az architektúrát, a döntéseket
és a CI-pipeline-t a nyilvános
[homelab-architecture](https://gitlab.com/bozsikarmand/homelab-architecture)
repó írja le; a kódhoz kérésre hozzáférést adok a bírálóknak.

## Architektúra

- **Vezérlősík:** TypeScript monorepo (pnpm, Turborepo). React és Vite
  webes felület, Express API, Prisma PostgreSQL-en, és megszakítható,
  sorba állított jobok Redisen (BullMQ) a telepítésekhez, mentésekhez,
  rotációkhoz és szkennelésekhez.
- **Provizionálás:** minden telepítés saját workspace-ben futtatja az
  OpenTofut a Proxmox API ellen, majd rövid életű kulcsokkal SSH-n fejezi be a
  konfigurálást. A hostokat és VM-eket cloud-init és Ansible erősíti meg.
- **Katalógus:** 349 deklaratív szolgáltatásdefiníció. A legtöbb importált
  konténersablon; az alapszolgáltatásokat, például a GitLabot, a Keycloakot,
  az OpenBaót, a Traefiket, a Prometheust és az adatbázisokat kézzel írtam.
- **Bejövő forgalom:** Cloudflare Tunnel és Access, belül Traefik.

## Döntések

Hat architekturális döntési rekord (ADR); a fontosabbak:

- **A titkokat generáljuk, nem begépeljük.** OpenBaóban (KV v2) élnek, az
  érzékeny adatbázis-oszlopokat OpenBao Transit titkosítja. Az orchestrator
  sosem használja a root tokent. Minden VM-nek saját AppRole-ja és egy
  agentje van, amely csak a saját titkait olvashatja.
- **Két belépési mód, egy munkamenet.** A helyi fiókok (argon2, opcionális
  TOTP) és a Keycloak OIDC ugyanabba a httpOnly-sütis munkamenetbe torkollik;
  a refresh tokenek hash-elve tárolódnak, az MFA külön lépés korlátozott
  tokennel.
- **Több bérlő szervezetenként**, közös middleware-ben és a
  repository-rétegben kikényszerítve, így az útvonalak és a jobkezelők
  ugyanazokat a szabályokat alkalmazzák.
- **Lemeztitkosítás telepítéskor.** VM-enkénti LUKS2 virtuális TPM-mel,
  telepítés közben beállítva. Először a futó VM-ek átalakításával
  próbálkoztam, de elvetettem, mert a kézzel épített bootlánc folyton újabb
  hibákat hozott elő.

## Ellátási lánc

A GitLab-pipeline saját runnereken fut. A képeket cosign írja alá, és SLSA
provenance-t kapnak, amelyet egy pipeline-job kiadás előtt ellenőriz.
Kulcs nélküli aláírás nincs, mert a nyilvános aláíró hatóság nem fogad el
identitástokent saját üzemeltetésű GitLabtól. További kapuk: CycloneDX SBOM
licencellenőrzéssel, Trivy (kritikus találatnál bukik), Semgrep, TruffleHog,
YARA-alapú kártevőkeresés és Renovate. A képépítés és az aláírás külön
runneren fut, mint a többi job, így függőségtelepítés sosem fut azon a
gépen, amely a képeket aláírja.

## Tesztek

Az orchestratorban kb. 1650 Vitest-eset csomagonkénti lefedettségi
minimummal, Playwright end-to-end tesztek csonkolt infrastruktúra ellen, és
kb. 330 Python-egységteszt a provizionáló modulokhoz. Egy bírálói gyorsindítás
laptopon futtat demókörnyezetet, csonkolt Proxmoxszal és OpenBaóval.

## Nyilvános dokumentáció

Egy publikálási kapu a privát repókból épített tiltólista (címek, gépnevek,
azonosítók, titokútvonalak) alapján átvizsgálja a nyilvános repót, és csak
nulla találat esetén lehet publikálni.
