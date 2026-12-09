# P0.0 · Desplegament d'infraestructura

Infraestructura multicapa per a una aplicació web, desplegada amb **Docker** i descrita amb els fitxers d'aquest repositori. Pràctica P0.0 del mòdul 0379 · Projecte intermodular (ASIX).

| | |
|---|---|
| **Equip** | G06 (ASIXc2B) · identificador `N06` |
| **Integrants** | Josep Pérez i Hèctor Martí |
| **Mòdul** | 0379 · Projecte intermodular d'administració de sistemes informàtics en xarxa |
| **Durada** | 6 setmanes (fins al 18/11/2026), en 3 sprints quinzenals |

## Què descriu el projecte
Un router (`R-N06`) connecta tres xarxes i fa de firewall:

| Xarxa | Subxarxa | Serveis |
|---|---|---|
| DMZ | 10.213.1.0/24 | Web, FTP i SSH |
| Intranet | 10.213.2.0/24 | BBDD MySQL, DNS, DHCP, monitor i clients (Linux i Windows) |
| NAT | 10.213.3.0/24 | Sortida a Internet |

Cada servei és un contenidor Docker; els dos clients (Linux i Windows) són màquines virtuals al laboratori d'Isard, a la xarxa `itb 6`, que arriben a la intranet a través de l'equip dels serveis. El diagrama, l'adreçament IP i la política del firewall són a l'[arquitectura](docs/01-arquitectura.md). Tots els equips tenen l'usuari `bchecker` (contrasenya `bchecker121`), tal com demana l'enunciat.

## Estat
| Sprint | Contingut | Estat |
|---|---|---|
| 1 | Imatge base, xarxes, router i firewall base, diagrama, estudis previs i documentació | Tancat |
| 2 | Serveis: BBDD, web, SSH, DHCP, DNS, FTP, monitor i clients | Desplegats i clients configurats |
| 3 | Integració, proves, documentació final i defensa | En curs: proves de rendiment mesurades (D1, la disponibilitat d'una hora sense aturades, no s'ha mesurat) i documentació de client i d'administrador feta |

El `docker-compose.yml` desplega els vuit contenidors: el **router** (`R-N06`), la **web** (`W-N06`), el **FTP** (`F-N06`), el **SSH** (`S-N06`), la **base de dades** (`B-N06`), el **monitor** (`MON-N06`), el **DNS** (`DNS-N06`) i el **DHCP** (`DHCP-N06`). Els clients (Linux i Windows) són màquines virtuals d'Isard. El detall és al [pla del projecte](docs/16-pla-projecte.md) i els resultats de les proves, al [document 15](docs/15-criteris-rendiment-disponibilitat.md).

## Posada en marxa
Requisits: Linux amb Docker Engine 24 o superior, Docker Compose v2 i Git. El procediment complet és al [manual d'instal·lació i administració](docs/02-desplegament-client.md).

```bash
git clone git@github.com:hectormarti7e7/P0.0-ASIXc2B-G06.git
cd P0.0-ASIXc2B-G06
cp .env.example .env
docker compose up -d --build
docker compose ps
```

Per als clients d'Isard (xarxa `itb 6`), després d'aixecar els contenidors s'executa `sudo ./scripts/xarxa-clients.sh` (vegeu [clients](docs/04-clients-isard.md)).

Comprovació ràpida, a l'equip dels serveis: el script mostra `PASS` o `FAIL` per a cada prova.

```bash
./scripts/comprova.sh
```

Per aturar la infraestructura: `docker compose down`.

## Estructura del repositori
```
.
├── docker-compose.yml     xarxes i els vuit serveis
├── .env.example           variables d'entorn (identificador de l'equip i adreça passiva del FTP)
├── scripts/               xarxa-clients.sh (connexió dels clients d'Isard) i comprova.sh (proves)
├── images/base/           imatge base comuna (Dockerfile i entrypoint.sh)
├── services/              configuració de cada servei
│   ├── router/init.sh     reenviament, NAT i firewall
│   ├── db/                MySQL: init.sh i init.sql
│   └── dhcp, dns, ftp, monitor, ssh, web   configuració de la resta de serveis
├── docs/                  documentació (vegeu l'índex)
├── tests/                 proves (sprints 2 i 3)
└── .github/               plantilla de Pull Request
```

## Documentació
L'[índex de la documentació](docs/README.md) llista tots els documents. Els més útils per començar:

- [Arquitectura](docs/01-arquitectura.md)
- [Manual d'instal·lació i administració](docs/02-desplegament-client.md)
- [Base de dades MySQL i càrrega del CSV](docs/03-bbdd-mysql.md)
- [Clients a Isard (itb 6)](docs/04-clients-isard.md)
- [Router i firewall (a l'arquitectura)](docs/01-arquitectura.md#6-política-del-firewall)
- [Control de versions amb Git i GitHub](docs/14-control-versions.md)
- [Criteris de rendiment i disponibilitat](docs/15-criteris-rendiment-disponibilitat.md)
- [Pla del projecte](docs/16-pla-projecte.md)

## Com col·laborem
`main` és la branca estable i s'hi arriba per Pull Request. Cada tasca de ProofHub té la seva branca de vida curta (per exemple `sprint2/bbdd-mysql`). Les regles i les comandes són a la [guia de control de versions](docs/14-control-versions.md).
