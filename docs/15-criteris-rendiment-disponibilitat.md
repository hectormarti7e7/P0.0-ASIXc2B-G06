# Criteris de rendiment i disponibilitat, i pla de proves

| | |
|---|---|
| **Projecte** | P0.0 · Desplegament d'infraestructura |
| **Mòdul** | 0379 · Projecte intermodular (ASIX) |
| **Equip** | G06 (ASIXc2B) · identificador N06 |
| **Autor** | Josep Pérez |
| **Versió** | 2.9 · 09/12/2026 · Sprint 3 |

## Índex
1. [Objectiu i abast](#1-objectiu-i-abast)
2. [Definicions](#2-definicions)
3. [Criteris](#3-criteris)
4. [Com es mesura](#4-com-es-mesura)
5. [Estat d'implementació](#5-estat-dimplementació)
6. [Registre de mesures](#6-registre-de-mesures)
7. [Pla de proves](#7-pla-de-proves)
8. [Historial de versions](#8-historial-de-versions)

## 1. Objectiu i abast
Aquest document defineix els criteris de rendiment i de disponibilitat de la infraestructura, amb objectius mesurables i amb la manera de comprovar-los, i recull el pla de proves (apartat 7) amb el resultat de cada prova. Els valors són els objectius de l'equip. Es revisen amb les mesures reals, que es fan quan els serveis estan desplegats (sprints 2 i 3), i els resultats es recullen a l'apartat 6.

## 2. Definicions
| Terme | Significat |
|---|---|
| Disponibilitat | Percentatge del temps que un servei respon correctament durant la finestra de mesura |
| Temps de recuperació | Temps que triga un servei a tornar a funcionar després d'una aturada |
| Latència | Temps que triga a respondre una petició o un `ping` |
| Finestra de mesura | Període en què es mesura, d'1 hora com a mínim i sense aturades provocades a propòsit |

## 3. Criteris
| ID | Criteri | Objectiu | Servei afectat |
|---|---|---|---|
| D1 | Disponibilitat dels serveis | 99 % o més a la finestra de mesura, amb una sonda cada 20 s | Web, BBDD, DNS, FTP i SSH (les cinc sondes del monitor) |
| D2 | Temps de recuperació després d'una caiguda del procés principal d'un contenidor (`kill -9`) | 60 s o menys | Tots els serveis |
| D3 | Arrencada del router fins a l'estat `healthy` | 30 s o menys | Router |
| D4 | Arrencada de la BBDD fins a l'estat `healthy`, en la primera arrencada | 120 s o menys | BBDD |
| P1 | Latència entre equips d'una mateixa xarxa | 5 ms o menys de mitjana i 0 % de paquets perduts | Xarxes |
| P2 | Sortida a Internet des de la intranet pel router | Ruta per defecte pel router (10.213.2.254) i 0 % de paquets perduts | Router i clients |
| P3 | Resposta de la web amb 10 usuaris concurrents | 0 peticions fallides i temps mitjà de 500 ms o menys | Web |
| P4 | Consulta de recompte a la taula carregada | 1 s o menys | BBDD |
| P5 | Càrrega del CSV d'equipaments | 60 s o menys i totes les files carregades | BBDD |
| R1 | Memòria per contenidor | 512 MiB o menys (la BBDD, 1 GiB o menys) | Tots |
| R2 | CPU d'un contenidor en repòs | 5 % o menys | Tots |

## 4. Com es mesura
### Estat i arrencada (D3, D4)
```bash
time docker compose up -d --wait
docker compose ps
docker inspect -f '{{.State.Health.Status}}' R-N06
```

### Recuperació (D2)
Amb `docker kill` o `docker stop`, Docker ho tracta com una parada manual i no aplica `restart: unless-stopped`; per això la caiguda es simula matant el procés principal del contenidor, com si hagués fallat (es va fer així el 26/11/2026). Es compara l'hora dels esdeveniments `die` i `start`, o el moment en què el servei torna a respondre:
```bash
sudo kill -9 $(docker inspect -f '{{.State.Pid}}' S-N06)
docker events --since 5m --until 0s --filter container=S-N06 --filter event=die --filter event=start
```

### Disponibilitat (D1)
Sondes d'Uptime Kuma, una per servei (web, FTP, SSH, MySQL i DNS) i amb interval de 20 s ([document 26](26-monitoritzacio.md)). El DHCP no té sonda. La disponibilitat és el percentatge que mostra el monitor a la finestra de mesura.

### Xarxa (P1, P2)
P1 es mesura des del client Linux (màquina virtual d'Isard) i P2 des d'un contenidor de la intranet, perquè el client surt a Internet per l'equip dels serveis i no pel router ([document dels clients](04-clients-isard.md), apartat 5).
```bash
# Al client Linux (P1)
ping -c 20 10.213.2.254

# A l'equip dels serveis (P2)
docker exec B-N06 ping -c 20 1.1.1.1
docker exec B-N06 ip route show default
```
Ha de mostrar `default via 10.213.2.254` i cap paquet perdut.

### Web i BBDD (P3, P4, P5)
```bash
ab -n 200 -c 10 -A bchecker:bchecker121 https://192.168.50.22/
time mysql -h 10.213.2.10 -ubchecker -pbchecker121 equipaments -e "SELECT COUNT(*) FROM <taula>;"
```
`ab` forma part d'`apache2-utils` i s'instal·la al client de proves. La web demana autenticació i va per HTTPS: sense credencials totes les respostes són 401, de manera que la mesura només és vàlida si a la sortida no apareix `Non-2xx responses`. El temps de càrrega del CSV (P5) és el que triga a executar-se l'script de càrrega.

### Recursos (R1, R2)
```bash
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}'
```

### CPU en repòs (R2)
`docker stats --no-stream` calcula el percentatge amb una finestra de temps molt curta. El 08/12/2026 va mostrar pics aïllats i en un contenidor diferent cada vegada (apartat 6), de manera que es va afegir una segona mesura: la mitjana de CPU durant 300 s, a partir del comptador `usage_usec` de cada contenidor (`/sys/fs/cgroup/system.slice/docker-<id>.scope/cpu.stat`). Es llegeix a l'inici i al final, i la diferència es divideix pels 300 s:
```bash
declare -A A
for c in $(docker ps --format '{{.Names}}'); do id=$(docker inspect -f '{{.Id}}' $c); A[$c]=$(awk '/usage_usec/{print $2}' /sys/fs/cgroup/system.slice/docker-$id.scope/cpu.stat); done
sleep 300
for c in $(docker ps --format '{{.Names}}'); do id=$(docker inspect -f '{{.Id}}' $c); B=$(awk '/usage_usec/{print $2}' /sys/fs/cgroup/system.slice/docker-$id.scope/cpu.stat); awk -v n=$c -v a=${A[$c]} -v b=$B 'BEGIN{printf "%-10s %.2f %%\n", n, (b-a)/(300*1000000)*100}'; done
```
El mètode s'ha ampliat després de veure els pics; el registre de mesures (apartat 6) manté les dues mesures.

## 5. Estat d'implementació
| Element | Estat |
|---|---|
| Política de reinici `restart: unless-stopped` a tots els serveis (`docker-compose.yml`) | Fet |
| `healthcheck` del router (regla `MASQUERADE`) i espera de la BBDD fins que el router és `healthy` | Fet |
| `healthcheck` de la BBDD (`mysqladmin ping` amb l'usuari `bchecker`) | Fet |
| Script de càrrega del CSV (`load_csv.py`), mesurat (P5) | Fet |
| Sondes d'Uptime Kuma per servei | Fet ([document 26](26-monitoritzacio.md)) |
| Prova de caiguda i recuperació de la BBDD (`docker stop` i `docker start`) | Fet (23/11/2026, [document 26](26-monitoritzacio.md)) |
| Prova de recuperació d'un contenidor (D2) | Fet (26/11/2026, apartat 6). Amb `docker kill` el contenidor no es reinicia, perquè Docker ho tracta com una parada manual |
| Proves de càrrega amb `ab` (P3) | Fet (09/12/2026, apartat 6) |

## 6. Registre de mesures
Es completa amb cada mesura feta. S'han mesurat D2, D3, D4, P1, P2, P3, P4, P5, R1 i R2; D1 no s'ha mesurat: es va decidir no fer l'hora d'espera que requereix.

| Data | Criteri | Valor mesurat | Objectiu | Compleix | Observacions |
|---|---|---|---|---|---|
| 16/11/2026 | D4 | 6,8 s | 120 s o menys | Sí | `time docker compose up -d --wait db` amb volum nou, imatge ja construïda i router en marxa |
| 19/11/2026 | P5 | 1,0 s (2.709 files) | 60 s o menys i totes les files | Sí | `time docker exec B-N06 python3 /opt/load_csv.py`; una sola mesura ([càrrega del CSV](03-bbdd-mysql.md#5-càrrega-del-csv)) |
| 25/11/2026 | D3 | 15,1 s | 30 s o menys | Sí | `time` de `docker restart R-N06` fins que l'estat és `healthy`; una sola mesura (`img/evidencia-d3-arrencada-router.png`) |
| 26/11/2026 | D2 | 1 s | 60 s o menys | Sí | `sudo kill -9` del procés principal de `S-N06` i espera que `sshd` torni a respondre; el valor inclou 1 s d'espera fixa de l'ordre. Amb `docker kill` no es reinicia |
| 26/11/2026 | P2 | 20 de 20 paquets, 1,17 ms de mitjana | Ruta pel router i 0 % de paquets perduts | Sí | `docker exec B-N06 ping -c 20 1.1.1.1`; ruta `default via 10.213.2.254` |
| 26/11/2026 | P4 | 0,085 s (2.709 files) | 1 s o menys | Sí | `time docker exec B-N06 mysql ... "SELECT COUNT(*) ..."`; inclou el cost del `docker exec` |
| 08/12/2026 | P1 | 20 de 20 paquets, 0,370 ms de mitjana (mínim 0,260 ms, màxim 1,106 ms) | 5 ms o menys i 0 % de paquets perduts | Sí | `ping -c 20 10.213.2.254` des de `PC-L-N06` (192.168.50.50), amb les regles de `xarxa-clients.sh` actives |
| 26/11/2026 | R1 | 464,6 MiB (`B-N06`); la resta, 215,5 MiB o menys | 512 MiB o menys (BBDD, 1 GiB) | Sí | `docker stats --no-stream`, 3 minuts després d'arrencar l'equip |
| 26/11/2026 | R2 | `B-N06` 5,5 %, `DNS-N06` 5,2 %, `R-N06` 4,6 %, `S-N06` 4,1 %; la resta, 0,33 % o menys | 5 % o menys | No | Una sola mostra, 3 minuts després d'arrencar l'equip i per tant no en repòs; cal repetir-la |
| 08/12/2026 | R2 (`docker stats`) | Cinc mostres, una cada minut (13:01 a 13:05), amb l'equip engegat fa 10 minuts: en cada mostra hi ha un contenidor per sobre del 5 %, sempre un de diferent: `R-N06` 5,93 % i 5,09 %, `B-N06` 7,64 %, `W-N06` 5,02 %, `DNS-N06` 5,24 %, `DHCP-N06` 5,17 %. La resta, 4,57 % o menys; `S-N06` i `F-N06`, 0,02 % o menys | 5 % o menys | No | Pics d'una sola mostra; fora dels pics, la majoria de valors són de 0,73 % o menys (l'excepció és `MON-N06`, amb 4,57 % en una mostra). No s'ha determinat la causa |
| 08/12/2026 | R2 (mitjana de 300 s) | `B-N06` 1,80 %, `R-N06` 1,58 %, `W-N06` 1,47 %, `MON-N06` 1,29 %, `DNS-N06` 1,00 %, `S-N06` 1,00 %, `DHCP-N06` 0,93 %, `F-N06` 0,00 % | 5 % o menys | Sí | De les 13:07:51 a les 13:12:51, amb l'equip engegat fa 17 minuts i sense tocar res (`img/proves-R2-cpu-reposo.png`). `F-N06` es reinicia sol per la fallada de `vsftpd` i no consta si ho va fer durant la mesura, per això el seu 0,00 % no es pot donar per segur |
| 09/12/2026 | P3 | 200 peticions, 0 fallides, cap resposta no 2xx; 32,3 ms de mitjana per petició amb 10 usuaris en paral·lel (309,6 peticions per segon) | 0 peticions fallides i 500 ms o menys | Sí | `ab -n 200 -c 10 -A bchecker:bchecker121 https://192.168.50.22/` des de `PC-L-N06`, pàgina de portada (`img/proves-P3-rendiment-web.png`). Una primera execució amb les credencials buides va donar 401 a les 200 peticions i es va descartar |

## 7. Pla de proves
La columna «Resultat» només s'omple amb el que s'ha executat de veritat; la resta queda com a **Pendent**. Els resultats detallats són als documents de cada servei.

Convencions: `W-N06` web, `F-N06` FTP, `S-N06` SSH, `B-N06` base de dades, `DNS-N06`, `DHCP-N06`, `MON-N06` monitor, `R-N06` router. IP: W 10.213.1.10, F 10.213.1.11, S 10.213.1.12, B 10.213.2.10, MON 10.213.2.20, DNS 10.213.2.53, DHCP 10.213.2.67, router 10.213.2.254.

### 7.1 Proves funcionals
| ID | Prova | Ordre o acció | Resultat esperat | Resultat |
|---|---|---|---|---|
| F1 | Contenidors en marxa | `docker compose ps` | Tots els serveis en estat `running` o `healthy` | Verificat el 23/11/2026 i el 25/11/2026: els vuit `healthy` |
| F2 | Dades carregades | `SELECT COUNT(*)` a la taula carregada | 2.709 files | Verificat (doc 03) |
| F3 | Web per HTTPS amb credencials | `curl -k -u usuari:contrasenya https://<host>/` | `200` | Verificat (doc 06) |
| F4 | Redirecció HTTP a HTTPS | `curl -I http://<host>/` | `301` | Verificat (doc 06) |
| F5 | Llistat FTP | Connexió a `F-N06` pel port 21 | Llistat del directori | Verificat (doc 24) |
| F6 | Resolució DNS del router | `dig @10.213.2.53 r-n06.asix.local` | `10.213.2.254` | Verificat (doc 08) |
| F7 | Concessió DHCP | `nmap --script broadcast-dhcp-discover` i `udhcpc` | Cicle DISCOVER, OFFER, REQUEST, ACK | Verificat (doc 25) |
| F8 | Client Linux arriba als serveis | Ping i SSH des de `PC-L-N06` | Respostes correctes | Verificat (docs 04 i 07) |
| F9 | Client Windows arriba als serveis | Pings a 192.168.50.22, 10.213.2.254 i 10.213.2.10, i `Test-NetConnection` al port 3306 de la BBDD | Respostes correctes | Verificat el 08/12/2026 ([document 04](04-clients-isard.md#6-client-windows-pc-w-n06)): 3 de 3 als tres pings i port 3306 obert |
| F10 | Usuari `bchecker` als contenidors | `docker exec <contenidor> id bchecker` als vuit contenidors | L'usuari existeix i és del grup `sudo` | Verificat el 23/11/2026: `uid=1000` a set contenidors i `uid=1001` a `MON-N06`, tots amb el grup `sudo` |

### 7.2 Proves de seguretat
| ID | Prova | Ordre o acció | Resultat esperat | Resultat |
|---|---|---|---|---|
| S1 | SSH amb clau | `ssh -p 2222 -i <clau> bchecker@<host>` | Accés concedit | Verificat (doc 07) |
| S2 | SSH sense clau | Intent sense clau | Denegat | Verificat (doc 07) |
| S3 | SSH com a `root` | `ssh -p 2222 root@<host>` | Denegat | Verificat (doc 07) |
| S4 | Configuració efectiva de `sshd` | `sshd -T` | `passwordauthentication no` | Verificat (doc 07) |
| S5 | Web sense credencials | `curl -k https://<host>/` | `401` | Verificat (doc 06) |
| S6 | Web amb contrasenya incorrecta | `curl -k -u usuari:malament https://<host>/` | `401` | Verificat (doc 06) |
| S7 | Ruta lliure | `curl -k https://<host>/health` | `200` sense credencials | Verificat (doc 06) |
| S8 | Aïllament DMZ a BD | Des de la DMZ, connexió al port 22 de `B-N06` | Bloquejada pel router | Verificat el 22/11/2026 (doc 06, apartat 5.1: `echo > /dev/tcp/10.213.2.10/22`, la connexió no s'estableix) |
| S9 | Accés DMZ a MySQL | Des de la DMZ, port 3306 de `B-N06` | Permès (regla del router) | Verificat el 22/11/2026 (doc 06, apartat 5.1: la web llegeix 2709 files de la BBDD) |
| S10 | FTP: accessos no permesos | `curl -T` a l'arrel, contrasenya incorrecta i `--user root` | Denegats | Verificat (doc 24: codis 25, 67 i 67) |
| S11 | FTP: sortir de la carpeta | `curl ftp://<host>/../etc/passwd` | No es pot veure | Verificat (doc 24: codi 9) |
| S12 | DNS: nom inexistent del domini intern | `dig nonexistent.asix.local` | `NXDOMAIN`, sense reenviar a Internet | Verificat (doc 08) |

### 7.3 Proves de contingència
| ID | Prova | Procediment | Resultat esperat | Resultat |
|---|---|---|---|---|
| C1 | Caiguda de la BD | `docker stop B-N06` i observar el tauler | La sonda MySQL passa a caiguda | Verificat el 23/11/2026 (doc 26) |
| C2 | Recuperació de la BD | `docker start B-N06` | La sonda torna a estar activa | Verificat el 23/11/2026 (doc 26) |
| C3 | Recreació d'un servei | `docker compose up -d --force-recreate <servei>` | El servei torna a estar actiu | Verificat amb `dns` |
| C4 | Còpia i restauració de la BD | `mysqldump` i restauració | Les files tornen a ser 2.709 | Verificat el 26/11/2026: còpia, restauració en una taula temporal (`equipaments_copia`) i recompte de 2.709 files; `mysqldump` mostra un error de privilegi `PROCESS` que no impedeix la còpia (doc 03, apartat 5.8) |
| C5 | Reinici de l'host | Reiniciar i tornar a executar `xarxa-clients.sh` | Els clients tornen a tenir accés | **Parcial**: l'equip es va reiniciar sol (arrencs del 25/11/2026 a les 16:09 i del 26/11/2026 a les 11:00, segons `uptime -s`); els vuit contenidors van tornar sols i `healthy`, i `comprova.sh` va donar 17 `PASS` el 25/11. Falta comprovar l'accés dels clients |
| C6 | Caiguda d'un contenidor | `sudo kill -9 <PID principal>` de `S-N06` | Es reinicia sol en 60 s o menys | Verificat el 26/11/2026: `sshd` torna a respondre en 1 s. Amb `docker kill` no es reinicia |

### 7.4 Proves de monitorització
| ID | Prova | Resultat esperat | Resultat |
|---|---|---|---|
| M1 | Sonda web | Activa | Verificat (doc 26) |
| M2 | Sonda FTP | Activa | Verificat (doc 26) |
| M3 | Sonda SSH | Activa | Verificat (doc 26) |
| M4 | Sonda MySQL | Activa | Verificat (doc 26) |
| M5 | Sonda DNS | Activa | Verificat (doc 26) |
| M6 | Estat des de l'script | `estat_sondes.py` mostra les cinc sondes | Verificat (doc 26) |

### 7.5 Proves d'automatització
L'script `scripts/comprova.sh` executa part de les proves anteriors i mostra `PASS` o `FAIL` per a cadascuna. Cobreix F1, F3, F4, F6, S4, S5, S6 i S7; també comprova que hi ha taules a la BBDD i que `sshd` té `permitrootlogin no`.

| ID | Prova | Resultat |
|---|---|---|
| A1 | Executar `./scripts/comprova.sh` a l'host | Verificat el 23/11/2026 i el 25/11/2026 (després del reinici): 17 `PASS` i 0 `FAIL` |

### 7.6 Com s'anota un resultat
1. Executar la prova i copiar la sortida real.
2. Afegir-la al document del servei corresponent amb la data real i deixar-ne constància a ProofHub.
3. Canviar «Pendent» per «Verificat» només en aquest moment.

### 7.7 Evidències
Captures de pantalla de les proves, fetes el 7 de desembre de 2026 a l'equip dels serveis (`ubuntu-24`). Cada captura mostra la data i l'hora de l'ordre.

| Proves | Captura | Què mostra |
|---|---|---|
| F1 | ![F1](img/proves-F1-contenidors.png) | `docker compose ps`: els vuit contenidors en estat `healthy` (`F-N06`, reiniciat fa 24 minuts per una caiguda de `vsftpd`, apartat 4 del [document 24](24-servidor-ftp.md)) |
| A1 | ![A1](img/proves-A1-comprova.png) | `./scripts/comprova.sh`: «Totes les proves han passat» (17 `PASS`, 0 `FAIL`) |
| S1 a S4 | ![S1-S4](img/proves-S1-S4-ssh.png) | `sshd -T` amb `permitrootlogin no` i `passwordauthentication no`; els intents d'entrada de `bchecker` i `root` sense clau queden denegats (`Permission denied (publickey)`). L'accés amb clau (S1) no hi surt; es va verificar al [document 07](07-servidor-ssh.md) |
| S5 a S7 | ![S5-S7](img/proves-S5-S7-web.png) | Web: redirecció HTTP a HTTPS `301`; sense credencials `401`; contrasenya incorrecta `401`; amb credencials `200`; `/health` `200` |
| S8, S9 | ![S8-S9](img/proves-S8-S9-dmz-bd.png) | Des de la DMZ: port 22 de la BBDD bloquejat i port 3306 obert |
| S10, S11 | ![S10-S11](img/proves-S10-S11-ftp.png) | FTP: el llistat funciona (`benvinguda.txt` i `pujades`); amb contrasenya incorrecta i amb `root` `curl` acaba amb el codi 56 (error en rebre dades), i no amb el 67 del document 24; en tots dos casos l'accés queda denegat. La prova de sortir de la carpeta (S11) no hi surt |
| F6, S12 | ![F6-S12](img/proves-F6-S12-dns.png) | El DNS resol `r-n06.asix.local` a `10.213.2.254` i respon `NXDOMAIN` per a un nom inexistent |
| C1 | ![C1](img/proves-C1-bd-caiguda.png) | `docker stop B-N06` |
| C2 | ![C2](img/proves-C2-bd-recuperacio.png) | `docker start B-N06` |
| M1 a M5 | ![M1-M5](img/proves-M1-M5-sondes.png) | Uptime Kuma amb les cinc sondes actives (5 «Up», 0 «Down»); a l'historial hi surten la caiguda i la recuperació de la sonda MySQL i de la web del 07/12/2026 entre les 21:32 i les 21:33, durant la prova C1 i C2 |
| C4 | ![C4](img/proves-C4-backup-restauracio.png) | Còpia de seguretat de 1,5 MB, taula esborrada i 2.709 files abans i després de restaurar |
| C5 | ![C5](img/proves-C5-reinici-host.png) | Estat dels contenidors i de `comprova.sh` amb l'equip engegat fa 3 hores (`uptime` a les 21:34): tots tornen `healthy`. La BBDD i el FTP són més recents perquè es van recrear després de l'engegada. L'accés dels clients no es va comprovar |
| R2 | ![R2](img/proves-R2-cpu-reposo.png) | Mitjana de CPU de cada contenidor durant 300 s (de les 13:07:51 a les 13:12:51): 1,80 % o menys |
| F9 | ![F9](img/evidencia-client-windows.png) | Client Windows (`PC-W-N06`, 192.168.50.60): nom, adreça i ping a la BBDD, 3 de 3 |
| P3 | ![P3](img/proves-P3-rendiment-web.png) | `ab` amb 200 peticions i 10 en paral·lel contra la web: 0 fallides, sense respostes no 2xx i 32,3 ms de mitjana |
| W1 i W2 | ![W1](img/proves-W1-navegador-portada.png) ![W2](img/proves-W2-navegador-cerca.png) | Web des del Firefox del client Linux: portada amb 2709 files i cerca de `Gracia` amb 207 files coincidents ([document 06](06-aplicacio-web.md), apartat 5.4) |
| M6 | ![M6](img/proves-M6-estat-sondes.png) | Tauler d'Uptime Kuma en castellà, amb les cinc sondes. **No** és la sortida de `estat_sondes.py` que demana la prova, per això M6 es dona per verificat segons el [document 26](26-monitoritzacio.md) |

La captura `img/proves-P1-rendiment-web.png` no es fa servir perquè mostra temps de 0,000 s, que no són una mesura vàlida; la mesura de P1 (latència) és la del 08/12/2026 de l'apartat 6.

## 8. Historial de versions
| Versió | Data | Canvis |
|---|---|---|
| 1.0 | 15/11/2026 | Primera versió: criteris, mètode de mesura i estat d'implementació |
| 1.1 | 16/11/2026 | `healthcheck` de la BBDD i primera mesura (D4) |
| 1.2 | 17/11/2026 | Les mesures de xarxa es fan des del client Linux, que ara és una màquina virtual |
| 1.3 | 18/11/2026 | P2 es mesura des de la BBDD, perquè el client surt a Internet per Isard |
| 1.4 | 19/11/2026 | Primera mesura de P5 (càrrega del CSV) |
| 2.0 | 23/11/2026 | S'hi integra el pla de proves (abans en un document a part), s'actualitza l'estat de les sondes i s'ajusta D1 a les sondes reals (cinc, cada 20 s) |
| 2.1 | 26/11/2026 | Primeres mesures de D2, D3, P2, P4, R1 i R2; proves C4, C6 i A1; C5 parcial |
| 2.2 | 08/12/2026 | Apartat 7.7 amb les captures de les proves |
| 2.3 | 08/12/2026 | Mesura de P1 (latència des del client Linux) |
| 2.4 | 08/12/2026 | Segona mesura de R2: cinc mostres de `docker stats` (amb pics) i mitjana de 300 s amb el comptador de cgroup |
| 2.5 | 08/12/2026 | F9 verificada amb el client Windows; la prova ja no inclou el ping a `10.213.2.1` (l'adreça de l'equip dels serveis a la intranet, redundant amb `192.168.50.22`) i afegeix el port 3306 |
| 2.6 | 08/12/2026 | D2 i el seu mètode es defineixen amb `kill -9`, que és com es va mesurar (amb `docker kill` el contenidor no es reinicia) |
| 2.7 | 09/12/2026 | Mesura de P3 (web amb 10 usuaris en paral·lel) i mètode de P3 amb HTTPS i autenticació |
| 2.8 | 09/12/2026 | Evidències de la web des del navegador del client Linux (W1 i W2) |
| 2.9 | 09/12/2026 | D1 es dona per no mesurat (no es fa l'hora d'espera) en lloc de pendent |
