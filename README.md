# Mise en place d'un serveur DHCP avec ISC Kea (3.0.3), MariaDB et API REST

![ESP UCAD](images/00_esp_ucad_banniere.jpg)

- **Auteur :** Ehi Diamhen Winter
- **Formation :** Licence 3 — Génie Logiciel et Systèmes d'Information (GLSI)
- **Établissement :** École Supérieure Polytechnique — Université Cheikh Anta Diop de Dakar (ESP - UCAD)
- **Année universitaire :** 2026–2027
- **Date du TP :** 3–4 décembre 2026

---

## 1. Présentation et objectifs du TP

Ce dépôt regroupe la documentation (`README.md`), les captures d'écran d'exécution (`images/`) ainsi que des exemples de fichiers de configuration (`configs/`) issus du Travail Pratique portant sur le déploiement d'un serveur DHCP moderne avec **ISC Kea (version 3.0.3)** sous **Ubuntu Server**, la vérification de l'environnement **MariaDB (11.8.6)** et l'administration via l'**API REST** (`kea-ctrl-agent`).

Les objectifs principaux de la séance étaient :
1. **Installation et préparation :** installer `kea-dhcp4-server`, `kea-admin`, `kea-ctrl-agent` et `mariadb-server`, vérifier la version 3.0.3 et désactiver l'ancien service `isc-dhcp-server`.
2. **Configuration réseau et plan d'adressage :** isoler deux machines virtuelles VirtualBox sur le réseau interne `intnet` et configurer l'adresse IP statique `192.168.10.1/24` sur l'interface `enp0s3` du serveur.
3. **Configuration DHCPv4 et réservation :** configurer le sous-réseau `192.168.10.0/24` avec un pool dynamique (`192.168.10.100 - 192.168.10.200`), les options DHCP (routeur, DNS, domaine `glsi.local`, bail de 3600 s) et une réservation statique `192.168.10.50` pour la machine cliente (`winbuntu`).
4. **Validation et observation du trafic :** tester la configuration, activer l'interface cliente, analyser les trames avec `tcpdump` et consulter les journaux `journalctl`.
5. **MariaDB et API REST :** vérifier la disponibilité de MariaDB 11.8.6, de la base `kea` et de l'utilisateur `'kea'@'localhost'`, configurer le socket UNIX `/run/kea/kea4-ctrl-socket` et interroger l'API REST sur `127.0.0.1:8000`.

---

## 2. Architecture et plan d'adressage

| Élément | Paramètre / Valeur | Rôle dans l'architecture |
| :--- | :--- | :--- |
| **VM Serveur (`ubuntu`)** | Utilisateur : `ehiwinter` — MAC : `08:00:27:3B:C8:12` | Héberge Kea DHCPv4 3.0.3, MariaDB 11.8.6 et `kea-ctrl-agent` |
| **VM Cliente (`winbuntu`)** | Utilisateur : `vboxuser` — MAC : `08:00:27:D0:BF:28` | Poste client recevant l'adresse IP réservée par DHCP |
| **Réseau VirtualBox (Adapter 1)** | Mode : *Réseau interne* — Nom : `intnet` | Isole le trafic DHCP du réseau physique hôte |
| **Sous-réseau & Passerelle** | `192.168.10.0/24` — Serveur : `192.168.10.1` | Plan d'adressage local attribué sur l'interface `enp0s3` |
| **Plage dynamique (Pool)** | `192.168.10.100` – `192.168.10.200` | Adresses distribuées dynamiquement aux clients ordinaires |
| **Réservation statique** | `192.168.10.50` (MAC `08:00:27:d0:bf:28`) | Adresse fixe attribuée hors du pool dynamique à `winbuntu` |
| **Options DHCP** | DNS : `1.1.1.1`, `8.8.8.8` — Domaine : `glsi.local` | Paramètres réseau transmis dans l'offre DHCP (bail de `3600 s`) |

---

## 3. Déroulement des manipulations et captures d'écran

### 3.1 Installation des paquets et arrêt de `isc-dhcp-server`

Mise à jour des dépôts et installation des paquets requis :

```bash
sudo apt update
sudo apt install kea-dhcp4-server kea-admin kea-ctrl-agent mariadb-server -y
sudo systemctl stop isc-dhcp-server 2>/dev/null || true
sudo systemctl disable isc-dhcp-server 2>/dev/null || true
kea-dhcp4 -V
```

> **Note :** Lors de `sudo apt update`, les dépôts `resolute-updates`, `resolute-backports` et `resolute-security` ont affiché l'avertissement `Release file is not valid yet` lié à l'horloge des métadonnées.

![Installation Kea et MariaDB](images/02_apt_update_et_install_kea_mariadb.png)
*Figure — Exécution de `apt update` et installation de `kea-dhcp4-server`, `kea-admin`, `kea-ctrl-agent` et `mariadb-server`.*

![Arrêt de isc-dhcp-server](images/03_arret_desactivation_isc_dhcp_server.png)
*Figure — Arrêt et désactivation de l'ancien service `isc-dhcp-server`.*

![Version Kea 3.0.3](images/11_version_kea_3_0_3_et_statut_service.png)
*Figure — Vérification de la version Kea 3.0.3 (`kea-dhcp4 -V`) et état du service.*

---

### 3.2 Configuration réseau VirtualBox (`intnet`) et adressage de `enp0s3`

Configuration de l'**Adapter 1** en mode **Réseau interne** (`intnet`) sur les deux machines virtuelles, puis attribution de `192.168.10.1/24` à l'interface `enp0s3` du serveur :

```bash
sudo ip addr flush dev enp0s3
sudo ip addr add 192.168.10.1/24 dev enp0s3
ip -br a
```

![VirtualBox ubuntu intnet](images/04_virtualbox_vm_ubuntu_intnet_mac_0800273bc812.png)
*Figure — Configuration de l'interface réseau interne `intnet` sur la VM serveur `ubuntu` (MAC `08:00:27:3B:C8:12`).*

![VirtualBox winbuntu intnet](images/05_virtualbox_vm_winbuntu_intnet_mac_080027d0bf28.png)
*Figure — Configuration de l'interface réseau interne `intnet` sur la VM cliente `winbuntu` (MAC `08:00:27:D0:BF:28`).*

![Adresse IP enp0s3](images/06_ip_addr_enp0s3_192_168_10_1_24.png)
*Figure — Affectation de l'adresse `192.168.10.1/24` à l'interface `enp0s3` du serveur.*

---

### 3.3 Configuration de Kea DHCPv4, permissions et validation

Sauvegarde de la configuration initiale et écriture de `/etc/kea/kea-dhcp4.conf` (voir également [configs/kea-dhcp4.conf.example](configs/kea-dhcp4.conf.example)) :

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
sudo ls -la /etc/kea/
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server --no-pager
```

![Configuration kea-dhcp4.conf](images/07_configuration_kea_dhcp4_conf.png)
*Figure — Sauvegarde de `kea-dhcp4.conf.bak` et écriture de la configuration DHCPv4.*

![Avertissement socket sans IPv4](images/08_journalctl_avertissement_no_ipv4_socket.png)
*Figure — Journaux `journalctl` montrant `DHCPSRV_OPEN_SOCKET_FAIL` avant l'affectation de l'adresse IPv4 sur `enp0s3`.*

![Permissions /etc/kea](images/09_permissions_dossier_etc_kea.png)
*Figure — Vérification des droits (`_kea:_kea`, `drwxr-x---`) et du contenu de `/etc/kea` avec `sudo`.*

![Test syntaxe et statut Kea](images/10_test_syntaxe_et_statut_kea_dhcp4_server.png)
*Figure — Test de syntaxe, redémarrage et vérification de l'état actif de `kea-dhcp4-server`.*

![Affichage complet kea-dhcp4.conf](images/12_affichage_complet_kea_dhcp4_conf.png)
*Figure — Affichage complet du fichier `/etc/kea/kea-dhcp4.conf`.*

---

### 3.4 Attribution des baux côté client (`winbuntu`) et capture `tcpdump`

Activation de l'interface réseau sur `winbuntu` et vérification de l'adresse réservée et de la route par défaut :

```bash
sudo nmcli device up enp0s3
ip -br a
ip route
```

Capture des échanges DHCP sur le serveur :

```bash
sudo tcpdump -i enp0s3 -n port 67 or port 68
```

![Client winbuntu IP et route](images/13_client_winbuntu_ip_192_168_10_50_et_route.png)
*Figure — Activation de `enp0s3` sur `winbuntu` et confirmation de l'attribution de `192.168.10.50/24` (passerelle `192.168.10.1`).*

![Capture tcpdump](images/14_tcpdump_capture_trames_dhcp_enp0s3.png)
*Figure — Capture réseau `tcpdump` sur `enp0s3` montrant les échanges BOOTP/DHCP.*

![dhclient sans sudo](images/15_dhclient_sans_sudo_permission_denied.png)
*Figure — Exécution de `dhclient` sans privilèges `root`/`sudo` entraînant une erreur `Permission denied`.*

---

### 3.5 Vérification de MariaDB et configuration de l'API REST (`kea-ctrl-agent`)

Contrôle du service MariaDB 11.8.6, de la base `kea` et de l'utilisateur `'kea'@'localhost'` :

```bash
which mariadb mysql python3 curl jq
systemctl status mariadb --no-pager
sudo mariadb -e "SHOW DATABASES LIKE 'kea'; SELECT User, Host FROM mysql.user WHERE User='kea';"
```

Configuration du socket UNIX `/run/kea/kea4-ctrl-socket` et interrogation de l'API REST sur `127.0.0.1:8000` (voir [configs/kea-ctrl-agent.conf.example](configs/kea-ctrl-agent.conf.example)) :

```bash
sudo mkdir -p /run/kea
sudo chown _kea:_kea /run/kea
sudo systemctl restart kea-dhcp4-server

curl -s -X POST http://127.0.0.1:8000/   -H "Content-Type: application/json"   -d '{"command":"config-get"}' | jq '.[0].result'
```

![Statut MariaDB 11.8.6](images/16_statut_service_mariadb_11_8_6.png)
*Figure — Vérification des utilitaires installés et de l'état actif du service MariaDB 11.8.6.*

![Vérification SQL base kea](images/17_verification_sql_base_kea_et_utilisateur.png)
*Figure — Vérification SQL de l'existence de la base `kea` et de l'utilisateur `'kea'@'localhost'`.*

![Réservations et control-socket](images/18_configuration_reservations_et_control_socket.png)
*Figure — Vérification de la réservation `192.168.10.50` et du bloc `control-socket` dans `/etc/kea/kea-dhcp4.conf`.*

![Statut Kea et test API result 1](images/19_statut_kea_et_test_api_curl_result_1.png)
*Figure — Vérification des droits `_kea:_kea` sur `/run/kea` et réponse `result: 1` lorsque le socket n'est pas encore joignable.*

![Test API version-get et MariaDB](images/20_test_api_version_get_et_verification_mariadb.png)
*Figure — Tests d'interrogation via `curl` et vérification active de MariaDB et de la base `kea`.*

![Journaux allocation DHCP et config-get](images/01_journalctl_dhcp4_allocation_et_api_config_get.png)
*Figure — Journaux d'attribution DHCP (`DHCPREQUEST`, `DHCP4_LEASE_ALLOC`, `DHCPACK`) et retour `0` de `config-get` via l'API REST.*

---

## 4. Synthèse des difficultés rencontrées et solutions

| Difficulté rencontrée | Cause identifiée | Solution appliquée |
| :--- | :--- | :--- |
| Avertissement `DHCPSRV_OPEN_SOCKET_FAIL` | L'interface `enp0s3` n'avait pas encore d'adresse IPv4 dans `192.168.10.0/24` | Exécution de `sudo ip addr add 192.168.10.1/24 dev enp0s3` puis redémarrage de Kea |
| `Permission denied` sur `/etc/kea` et `dhclient` | Dossier `/etc/kea` détenu par `_kea:_kea` (`750`) et `dhclient` nécessitant les privilèges `root` | Utilisation systématique de `sudo` pour les commandes d'administration et de test |
| Erreurs de syntaxe / chemin de fichier | Guillemet coupé dans une commande en ligne et tilde (`~`) ajouté au chemin `kea-dhcp4.conf~` | Correction de la syntaxe JSON et validation propre sur `/etc/kea/kea-dhcp4.conf` |
| Erreur API REST (`result: 1`) | Répertoire `/run/kea` absent ou sans droits `_kea:_kea`, ou adresse IP erronée (`172.0.0.1`) | Création de `/run/kea` avec `chown _kea:_kea /run/kea`, écoute sur `127.0.0.1:8000` et redémarrage de `kea-dhcp4-server` |

---

## 5. Structure de l'archive

```text
.
├── README.md
├── images/
│   ├── 00_esp_ucad_banniere.jpg
│   ├── 01_journalctl_dhcp4_allocation_et_api_config_get.png
│   ├── ... (21 images extraites du rapport)
│   └── 20_test_api_version_get_et_verification_mariadb.png
└── configs/
    ├── kea-dhcp4.conf.example
    └── kea-ctrl-agent.conf.example
```
