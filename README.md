# Administration et Accès à Distance Sécurisés : SSH, VNC et RDP

![UCAD ESP](captures/divers/ucad_esp_logo.png)

## Informations Académiques

| Rubrique | Détails |
| :--- | :--- |
| **Étudiant** | Ehi Diamhen Winter |
| **Filière & Niveau** | Licence 3 — Génie Logiciel et Système d'Information (L3 GLSI) |
| **Cours** | Services Réseaux Avancés |
| **Enseignant** | Dr. Gueye |
| **Établissement** | Université Cheikh Anta Diop de Dakar (UCAD) — École Supérieure Polytechnique (ESP), Département Génie Informatique |
| **Année Universitaire** | 2026–2027 |

---

## Vue d'Ensemble des Protocoles Déployés

| Protocole | Port(s) par défaut / utilisé(s) | Mode d'accès | Usage dans les TP |
| :--- | :--- | :--- | :--- |
| **SSH** (Secure Shell) | TCP `22` (tunnels : `1024->80`, `3307->3306`, `5901->5901`) | Ligne de commande (CLI) & tunneling chiffré | Administration Ubuntu, clés RSA 3072 bits, tunnels HTTP, MariaDB et VNC |
| **VNC** (RFB) | TCP `5900` + display `:1` (`5901`) | Bureau graphique distant (XFCE / TigerVNC) | Accès graphique à la VM `ubuntu-rsx` (`192.168.122.116`) encapsulé dans SSH |
| **RDP / VRDP** | TCP/UDP `3389` (RDP natif) ; TCP `3390` (VRDP) | Bureau graphique complet (Windows / VM) | Contrôle de Windows 10 Pro (`192.168.1.10`) et de la VM `winbuntu` (`192.168.1.11`) |

---

## Partie I : Mise en Place du Protocole SSH

- **Serveur SSH** : VM VirtualBox (accès par pont), nom d'hôte `winbuntu`, utilisateur `ehiwinter`, IP `192.168.1.16/24` (`enp0s3`), services `openssh-server`, `apache2`, `mariadb-server`.
- **Client SSH** : PC Windows 10 Pro (`DESKTOP-KOLK3MG`), utilisateur `HP`, réseau local `192.168.1.x`, outils `ssh`, `scp`, `ssh-keygen`, navigateur, MariaDB 13.0.

### 1.1 Installation et vérification du serveur SSH sur Ubuntu

```bash
# 1. Mettre à jour les paquets et installer le serveur SSH
sudo apt update
sudo apt install openssh-server -y

# 2. Vérifier la version installée et activer SSH au démarrage
apt policy openssh-server
sudo systemctl enable ssh

# 3. Démarrer le service et vérifier son état de fonctionnement
sudo systemctl start ssh
sudo systemctl status ssh

# 4. Vérifier l'ouverture du port 22 et afficher l'adresse IP du serveur
sudo ss -tlnp | grep -w 22
ip a
```

![Figure 1.1](captures/tp1_ssh/fig_1_1_install_openssh_server.png)
*Figure 1.1 — Installation du paquet openssh-server et de ses dépendances sur Ubuntu.*

![Figure 1.2](captures/tp1_ssh/fig_1_2_apt_policy_enable_ssh.png)
*Figure 1.2 — Vérification de la version installée (apt policy) et activation au démarrage (systemctl enable ssh).*

![Figure 1.3](captures/tp1_ssh/fig_1_3_systemctl_status_ssh.png)
*Figure 1.3 — Service ssh.service actif (active (running)) et en écoute sur le port 22.*

![Figure 1.4](captures/tp1_ssh/fig_1_4_ss_tlnp_port_22.png)
*Figure 1.4 — Vérification de l'écoute TCP sur le port 22 (0.0.0.0:22 et [::]:22) via ss -tlnp.*

![Figure 1.5](captures/tp1_ssh/fig_1_5_ip_a_enp0s3.png)
*Figure 1.5 — Adresse IPv4 192.168.1.16/24 attribuée à l'interface enp0s3 du serveur Ubuntu.*

### 1.2 Connexion SSH à distance depuis Windows 10

```cmd
# Se connecter au serveur Ubuntu depuis Windows 10
ssh ehiwinter@192.168.1.16

# Vérifier le nom de la machine et l'utilisateur connecté
hostname
whoami

# Fermer proprement la session SSH
exit
```

![Figure 2.1](captures/tp1_ssh/fig_2_1_premiere_connexion_ssh_windows.png)
*Figure 2.1 — Première connexion SSH depuis Windows 10 vers ehiwinter@192.168.1.16 après validation de l'empreinte.*

![Figure 2.2](captures/tp1_ssh/fig_2_2_hostname_whoami_exit.png)
*Figure 2.2 — Vérification du nom d'hôte (winbuntu), de l'utilisateur (ehiwinter) et fermeture par exit.*

### 1.3 Authentification par clés RSA (Connexion sans mot de passe)

```cmd
# SUR LE CLIENT WINDOWS 10
ssh-keygen -t rsa
dir /a
cd .ssh && dir
scp id_rsa.pub ehiwinter@192.168.1.16:/home/ehiwinter
```

```bash
# SUR LE SERVEUR UBUNTU
ls -la
mkdir -p ~/.ssh
cat ~/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
```

```cmd
# TEST FINAL DEPUIS WINDOWS 10
ssh ehiwinter@192.168.1.16
```

![Figure 3.1](captures/tp1_ssh/fig_3_1_ssh_keygen_rsa_3072.png)
*Figure 3.1 — Génération de la paire de clés RSA 3072 bits sur Windows 10 via ssh-keygen -t rsa.*

![Figure 3.2](captures/tp1_ssh/fig_3_2_windows_dir_a_ssh.png)
*Figure 3.2 — Présence du dossier .ssh dans le profil utilisateur Windows (dir /a).*

![Figure 3.3](captures/tp1_ssh/fig_3_3_windows_id_rsa_files.png)
*Figure 3.3 — Fichiers id_rsa (2 610 octets) et id_rsa.pub (573 octets) dans C:\Users\HP\.ssh.*

![Figure 3.4](captures/tp1_ssh/fig_3_4_scp_id_rsa_pub.png)
*Figure 3.4 — Transfert de id_rsa.pub vers /home/ehiwinter sur Ubuntu avec scp.*

![Figure 3.5](captures/tp1_ssh/fig_3_5_ubuntu_ls_la_id_rsa_pub.png)
*Figure 3.5 — Vérification de la réception de id_rsa.pub (573 octets) sur Ubuntu (ls -la).*

![Figure 3.6](captures/tp1_ssh/fig_3_6_authorized_keys_chmod.png)
*Figure 3.6 — Ajout dans ~/.ssh/authorized_keys et application des permissions 700 / 600.*

![Figure 3.7](captures/tp1_ssh/fig_3_7_connexion_ssh_sans_mot_de_passe.png)
*Figure 3.7 — Connexion SSH réussie sans aucune demande de mot de passe.*

### 1.4 Tunnels SSH locaux (-L) : Apache2 (HTTP) et MariaDB

```bash
# 1. Sur Ubuntu : démarrer Apache2 et MariaDB et vérifier les ports 80 et 3306
sudo systemctl enable --now apache2 mariadb && sudo ss -tlnp | grep -E '80|3306'

# 2. Sur Ubuntu : créer l'utilisateur SQL 'ehiwinter'
sudo mariadb -e "CREATE USER IF NOT EXISTS 'ehiwinter'@'localhost' IDENTIFIED BY 'Passer123'; GRANT ALL PRIVILEGES ON *.* TO 'ehiwinter'@'localhost'; FLUSH PRIVILEGES;"
```

```cmd
# 3. Sur Windows 10 : tunnel SSH pour Apache2 (port local 1024 -> 127.0.0.1:80)
ssh -L 1024:127.0.0.1:80 ehiwinter@192.168.1.16

# 4. Sur Windows 10 : tunnel SSH pour MariaDB (port local 3307 -> 127.0.0.1:3306)
ssh -L 3307:127.0.0.1:3306 ehiwinter@192.168.1.16

# 5. Sur Windows 10 : connexion MariaDB via le tunnel (port 3307)
"C:\Program Files\MariaDB 13.0in\mariadb.exe" -h 127.0.0.1 -P 3307 -u ehiwinter -p
SHOW DATABASES;
```

![Figure 4.1](captures/tp1_ssh/fig_4_1_apache2_mariadb_actifs.png)
*Figure 4.1 — Services apache2 (*:80) et mariadb (127.0.0.1:3306) actifs et en écoute sur Ubuntu.*

![Figure 4.2](captures/tp1_ssh/fig_4_2_tunnel_ssh_http_1024_80.png)
*Figure 4.2 — Ouverture du tunnel SSH HTTP redirigeant le port local 1024 vers 127.0.0.1:80.*

![Figure 4.3](captures/tp1_ssh/fig_4_3_apache2_localhost_1024.png)
*Figure 4.3 — Affichage de la page par défaut Apache2 Ubuntu sur http://localhost:1024 sous Windows.*

![Figure 4.4](captures/tp1_ssh/fig_4_4_creation_utilisateur_mariadb.png)
*Figure 4.4 — Création et attribution des privilèges à l'utilisateur SQL ehiwinter sur MariaDB.*

![Figure 4.5](captures/tp1_ssh/fig_4_5_mariadb_tunnel_3307_show_databases.png)
*Figure 4.5 — Connexion réussie depuis Windows via le port 3307 et exécution de SHOW DATABASES;.*

---

## Partie II : Configuration et Utilisation de VNC

- **Serveur VNC** : `ubuntu-rsx` (VM KVM/virt-manager), Ubuntu 24.04 LTS, IP `192.168.122.116` (réseau NAT libvirt), utilisateur `vboxuser`, `tigervnc-standalone-server`, `xfce4`, `dbus-x11`.
- **Client VNC** : `HIRA` (machine hôte), Ubuntu (Linux), IP `192.168.122.1` (passerelle libvirt), utilisateur `k4izen404`, `tigervnc-viewer`, client SSH.

### 2.1 Installation et configuration du serveur VNC

```bash
# 1. Mise à jour et installation de TigerVNC + XFCE + dbus-x11
sudo apt update && sudo apt upgrade -y
sudo apt install tigervnc-standalone-server -y
which vncserver
sudo apt install xfce4 xfce4-goodies dbus-x11 -y
which startxfce4

# 2. Définir le mot de passe VNC (et mot de passe lecture seule optionnel)
vncpasswd

# 3. Initialiser puis arrêter le display :1 (port 5901) avant configuration avancée
vncserver :1
vncserver -kill :1

# 4. Éditer ~/.vnc/xstartup (sans sudo, pour conserver la propriété vboxuser)
nano ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
ls -l ~/.vnc/xstartup
```

Contenu final de `~/.vnc/xstartup` :

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
```

![Figure 5.1](captures/tp2_vnc/fig_5_1_which_startxfce4.png)
*Figure 5.1 — Vérification de startxfce4 (/usr/bin/startxfce4) sur le serveur ubuntu-rsx.*

![Figure 5.2](captures/tp2_vnc/fig_5_2_which_vncserver.png)
*Figure 5.2 — Vérification du binaire vncserver (/usr/bin/vncserver).*

![Figure 5.3](captures/tp2_vnc/fig_5_3_vncpasswd_setup.png)
*Figure 5.3 — Définition des mots de passe VNC (accès complet et view-only) via vncpasswd.*

![Figure 5.4](captures/tp2_vnc/fig_5_4_vncserver_start_display_1.png)
*Figure 5.4 — Démarrage de TigerVNC sur le display :1 (port TCP 5901).*

![Figure 5.5](captures/tp2_vnc/fig_5_5_vncserver_kill_display_1.png)
*Figure 5.5 — Arrêt propre de l'instance :1 via vncserver -kill :1.*

![Figure 5.6](captures/tp2_vnc/fig_5_6_xstartup_dbus_startxfce4.png)
*Figure 5.6 — Contenu de ~/.vnc/xstartup utilisant exec dbus-launch --exit-with-session startxfce4.*

![Figure 5.7](captures/tp2_vnc/fig_5_7_chmod_x_xstartup.png)
*Figure 5.7 — Attribution des droits d'exécution à ~/.vnc/xstartup (chmod +x) et vérification ls -l.*

### 2.2 Connexion depuis la machine cliente (HIRA)

```bash
# Sur le serveur ubuntu-rsx : démarrer le display :1 en acceptant les connexions distantes
vncserver :1 -localhost no

# Sur la machine cliente HIRA : installer tigervnc-viewer et lancer le client
sudo apt install tigervnc-viewer -y
vncviewer 192.168.122.116:1
```

![Figure 5.8](captures/tp2_vnc/fig_5_8_install_tigervnc_viewer_hira.png)
*Figure 5.8 — Installation de tigervnc-viewer sur la machine cliente HIRA.*

![Figure 5.9](captures/tp2_vnc/fig_5_9_vnc_viewer_cible_192_168_122_116.png)
*Figure 5.9 — Saisie de la cible 192.168.122.116:1 dans la fenêtre VNC Viewer.*

![Figures 5.10 & 5.11](captures/tp2_vnc/fig_5_10_5_11_bureau_xfce_terminal_thunar.png)
*Figures 5.10 & 5.11 — Affichage du bureau XFCE distant (ubuntu-rsx:1) et utilisation interactive du terminal et du gestionnaire de fichiers Thunar.*

### 2.3 Sécurisation de la connexion VNC par tunnel SSH

```bash
# 1. Ouvrir le tunnel SSH chiffré depuis la machine cliente
ssh -L 5901:localhost:5901 vboxuser@192.168.122.116

# 2. Connecter le client VNC sur localhost:5901
vncviewer localhost:5901

# 3. Dans la session VNC distante, vérifier l'adresse IP de ubuntu-rsx
ip -br a
ip a
```

![Figure 5.12](captures/tp2_vnc/fig_5_12_vnc_viewer_tunnel_5901.png)
*Figure 5.12 — Connexion VNC via le tunnel configuré sur le port 5901.*

![Figure 5.13](captures/tp2_vnc/fig_5_13_ip_br_a_enp1s0.png)
*Figure 5.13 — Vérification de l'adresse IPv4 192.168.122.116/24 (interface enp1s0) depuis la session VNC.*

![Figure 5.14](captures/tp2_vnc/fig_5_14_journaux_ssh_sshd.png)
*Figure 5.14 — Journaux SSH confirmant les connexions authentifiées (ssh2) de vboxuser depuis 192.168.122.1.*

---

## Partie III : Configuration et Utilisation de RDP (et VRDP)

- **Serveur RDP natif** : `DESKTOP-KOLK3MG`, Windows 10 Pro (22H2, Build 19045.6456), IPv4 `192.168.1.10` (Wi-Fi), utilisateur `HP`, TCP/UDP `3389`.
- **Client Linux / VM** : `winbuntu`, Ubuntu (VM VirtualBox en accès par pont), IPv4 `192.168.1.11/24` (`enp0s3`), utilisateur `ehiwinter`, Remmina (client) & VRDP port `3390`.

### 3.1 Activer le Bureau à Distance sur le serveur Windows 10 Pro

```cmd
# Vérification / activation du service TermService et du Bureau à distance sous Windows
sc config TermService start= auto
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
net start TermService
```

![Figure 6.1](captures/tp3_rdp/fig_6_1_windows_10_pro_22h2_specs.png)
*Figure 6.1 — Vérification de l'édition Windows 10 Pro (22H2, Build 19045.6456) dans Informations système.*

![Figure 6.2](captures/tp3_rdp/fig_6_2_ipconfig_192_168_1_10.png)
*Figure 6.2 — Relevé réseau via ipconfig : IPv4 192.168.1.10, masque 255.255.255.0, passerelle 192.168.1.1.*

![Figure 6.3](captures/tp3_rdp/fig_6_3_remote_desktop_users_hp.png)
*Figure 6.3 — Activation de Remote Desktop et confirmation des droits pour l'utilisateur HP.*

![Figure 6.4](captures/tp3_rdp/fig_6_4_pare_feu_windows_defender_rdp.png)
*Figure 6.4 — Règles Remote Desktop et Remote Desktop (WebSocket) cochées dans le Pare-feu Windows Defender.*

### 3.2 Connexion au serveur RDP depuis un client Windows (mstsc)

![Figure 6.5](captures/tp3_rdp/fig_6_5_mstsc_connexion_hp.png)
*Figure 6.5 — Fenêtre Remote Desktop Connection (mstsc) configurée avec l'utilisateur HP.*

### 3.3 Connexion au serveur RDP depuis un client Linux (Remmina)

```bash
sudo apt update && sudo apt install remmina remmina-plugin-rdp -y
which remmina
```

![Figure 6.6](captures/tp3_rdp/fig_6_6_install_remmina_plugin_rdp.png)
*Figure 6.6 — Installation de remmina et remmina-plugin-rdp via APT sur Ubuntu.*

![Figure 6.7](captures/tp3_rdp/fig_6_7_which_remmina.png)
*Figure 6.7 — Vérification de la présence de /usr/bin/remmina.*

![Figure 6.8](captures/tp3_rdp/fig_6_8_remmina_profil_rdp.png)
*Figure 6.8 — Création du profil de connexion RDP dans Remmina (serveur 192.168.1.10, utilisateur HP).*

![Figure 6.9](captures/tp3_rdp/fig_6_9_remmina_certificat_tls.png)
*Figure 6.9 — Détails et validation du certificat TLS auto-signé de DESKTOP-KOLK3MG dans Remmina.*

### 3.4 Activation du serveur RDP sous VirtualBox (VRDP) pour la VM

![Figure 6.10](captures/tp3_rdp/fig_6_10_virtualbox_vrdp_3390_tls.png)
*Figure 6.10 — Configuration VRDP de la VM dans Affichage > Bureau à distance sur le port 3390 (TLS).*

![Figure 6.11](captures/tp3_rdp/fig_6_11_mstsc_avertissement_certificat_3390.png)
*Figure 6.11 — Avertissement de certificat lors de la connexion mstsc vers 192.168.1.10:3390.*

![Figure 6.12](captures/tp3_rdp/fig_6_12_mstsc_controle_vm_winbuntu.png)
*Figure 6.12 — Prise de contrôle graphique de la VM Ubuntu winbuntu depuis Windows via mstsc.*

![Figure 6.13](captures/tp3_rdp/fig_6_13_winbuntu_ip_a_192_168_1_11.png)
*Figure 6.13 — Commande ip a confirmant l'adresse IPv4 192.168.1.11/24 de l'interface enp0s3.*

### 3.5 Synthèse Comparative et Bonnes Pratiques de Sécurité

| Critère | RDP natif (Windows / Remmina) | Serveur VRDP (Oracle VirtualBox) |
| :--- | :--- | :--- |
| **Couche d'exécution** | Système d'exploitation (OS invité démarré et configuré) | Hyperviseur (accès à l'écran de la VM dès le démarrage) |
| **Port TCP utilisé** | `3389` | `3390` (personnalisé pour éviter le conflit avec l'hôte Windows) |
| **Sécurité & authentification** | Comptes utilisateurs Windows (`HP`) + TLS / NLA | Paramètres VirtualBox (Null, External, Guest) + TLS |

- Activer l'authentification au niveau du réseau (NLA) en production et éviter les méthodes d'authentification nulles sur VRDP.
- Imposer des mots de passe robustes, restreindre les IP autorisées via le pare-feu et emprunter un tunnel SSH ou un VPN pour tout accès distant.
