# TP : Configuration et utilisation de VNC et noVNC

**Cours :** Services Réseaux Avancés, L3 GLSI, DGI-ESP / UCAD 2026-2027
**Enseignant :** Dr GUEYE
**Réalisé par :** Sokhna Aichatou Amanatoulaye Fall et El Hadji Mamadou Thiam

## Environnement

| Élément | Valeur |
|---|---|
| Serveur | Ubuntu 24.04 dans VirtualBox, hôte `serveur-ssh`, utilisateur `mame` |
| Client | Windows, TigerVNC Viewer 1.16.2 |
| Adresses IP du serveur | `192.168.1.47` puis `172.20.10.3` (changement de réseau) |
| Serveur VNC | TigerVNC, bureau XFCE |

---

# Partie 1 : Installation et configuration du serveur VNC

## 1. Mise à jour du système
```bash
sudo apt update && sudo apt upgrade -y
```
Une installation interrompue a nécessité `sudo dpkg --configure -a`.

![Mise à jour](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/01-update.png)

## 2. Installation de TigerVNC
```bash
sudo apt install tigervnc-standalone-server -y
vncserver -version
```
![Installation TigerVNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/02-install-tigervnc.png)

## 3. Installation de XFCE
```bash
sudo apt install xfce4 xfce4-goodies -y
which startxfce4
```
![Installation XFCE](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/03-install-xfce.png)

## 4. Initialisation du serveur VNC et mot de passe
```bash
vncserver :1
vncpasswd
```
Le display `:1` correspond au port 5901.

![Premier lancement](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/04-vncserver-premier-lancement.png)

## 5. Arrêt du serveur
```bash
vncserver -kill :1
```

## 6. Fichier `~/.vnc/xstartup`

Contenu final, après correction des problèmes décrits en fin de document :
```bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec dbus-launch --exit-with-session startxfce4
```
```bash
chmod +x /home/mame/.vnc/xstartup
sudo apt install dbus-x11 -y
```
![xstartup](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/06-xstartup.png)

## 7. Relance du serveur VNC
```bash
vncserver :1
vncserver -list
```
![Relance](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/07-vncserver-relance.png)

Par défaut, TigerVNC n'écoute qu'en local (127.0.0.1). Pour autoriser le réseau :
```bash
vncserver -kill :1
vncserver :1 -localhost no
```
![Écoute réseau](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/07b-vncserver-ecoute-reseau.png)

---

# Partie 2 : Connexion depuis une machine cliente

Le client RealVNC Connect Viewer 8.6.2 impose un compte et ne propose pas de connexion directe par adresse IP. Le client **TigerVNC Viewer**, cité dans le TP, a donc été utilisé.

Test de connectivité :
```cmd
ping 192.168.1.47
```
![Ping](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/08a-ping-serveur.png)

Connexion à `192.168.1.47:1` avec le mot de passe VNC :

![Connexion TigerVNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/08-connexion-tigervnc.png)
![Test des interactions](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/08b-test-interactions.png)

---

# Partie 3 : Sécurisation avec un tunnel SSH

## 1. Création du tunnel (sur le client)
```cmd
ssh -L 5901:localhost:5901 mame@192.168.1.47
```
![Tunnel SSH](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/09-tunnel-ssh.png)

## 2. Connexion via le tunnel
Dans TigerVNC Viewer, connexion à `localhost:5901`.

![VNC via le tunnel](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/10-vnc-via-tunnel.png)

## 3. Vérification du chiffrement
```bash
sudo tail -n 15 /var/log/auth.log
```
La ligne `Accepted password for mame` prouve que la connexion est passée par SSH.

![auth.log](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/11-verification-auth-log.png)

---

# TP noVNC : accès par navigateur

## Étape 1 : Installation de noVNC
```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
ls /opt/noVNC
```
![Clonage noVNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/12-clone-novnc.png)

## Étape 2 : Installation de Websockify
```bash
sudo apt install websockify -y
which websockify
```
Sur Ubuntu 24.04, `pip3` est bloqué (environnement géré par le système), donc `apt` a été utilisé à la place.

![Websockify](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/13-install-websockify.png)

## Étape 3 : Session VNC
```bash
vncserver -list
```
![Session VNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/14-session-vnc.png)

## Étape 4 : Lancement de noVNC
```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5901
```
noVNC écoute sur le port 6080.

![Lancement noVNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/15-lancement-novnc.png)

## Étape 5 : Accès par le navigateur
Le serveur ayant changé d'adresse, test avec `172.20.10.3` :

Navigateur : `http://172.20.10.3:6080/vnc.html`

![noVNC navigateur](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/16-novnc-navigateur.png)

## Étape 6 : Tunnel SSH pour noVNC
```cmd
ssh -L 6080:localhost:6080 mame@172.20.10.3
```
![Tunnel noVNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/17-tunnel-novnc.png)

Navigateur : `http://localhost:6080/vnc.html`

![noVNC via tunnel](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/18-novnc-via-tunnel.png)

## Étape 7 : Démarrage automatique (systemd)

Service VNC `/etc/systemd/system/vncserver@.service` :
```ini
[Unit]
Description=TigerVNC server on display %i
After=network.target

[Service]
Type=forking
User=mame
ExecStartPre=-/usr/bin/vncserver -kill :%i
ExecStart=/usr/bin/vncserver :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```
![Service VNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/19-service-vnc.png)

Service noVNC `/etc/systemd/system/novnc.service` :
```ini
[Unit]
Description=noVNC web client
After=network.target vncserver@1.service
Wants=vncserver@1.service

[Service]
Type=simple
User=mame
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5901
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
![Service noVNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/20-service-novnc.png)

Activation :
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@1.service
sudo systemctl enable --now novnc.service
```
![Statut du service VNC](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/21a-status-vnc.png)
![Services actifs](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/21-services-actifs.png)

## Test après redémarrage
```bash
sudo reboot
ss -tln | grep -E "5901|6080"
```
![Reboot](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/22-reboot.png)
![Ports après reboot](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/22b-services-apres-reboot.png)
![noVNC après reboot](https://raw.githubusercontent.com/Amanatou44/TP_SSH/main/TP-VNC-noVNC/captures/23-novnc-apres-reboot.png)

Les ports 5901 et 6080 écoutent sans connexion manuelle : VNC et noVNC démarrent seuls.

---

# Questions de réflexion

**Quelle est l'utilité de Websockify dans l'architecture de noVNC ?**
Un navigateur ne sait pas ouvrir une connexion TCP brute vers un serveur VNC : il ne parle que HTTP et WebSocket. Websockify fait la traduction : il accepte la connexion WebSocket du navigateur (port 6080) et la transmet en TCP au serveur VNC (port 5901), dans les deux sens.

**Quelles sont les différences entre noVNC et les clients VNC standards ?**
Un client standard (RealVNC, TigerVNC Viewer) est un programme à installer, qui se connecte directement au port VNC (5901) avec le protocole RFB. noVNC est un client JavaScript qui s'exécute dans le navigateur : rien à installer, mais il passe par Websockify et un serveur web (port 6080).

**Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?**
- Avantages : aucune installation, multiplateforme, pratique pour dépanner un poste, facile à placer derrière un tunnel SSH.
- Inconvénients : performances et fonctionnalités plus limitées (transfert de fichiers, presse-papiers), composant supplémentaire à maintenir, et trafic non chiffré en HTTP sans tunnel SSH ou HTTPS.

---

# Difficultés rencontrées et solutions

| Problème | Cause | Solution |
|---|---|---|
| `dpkg` interrompu | Extinction brutale pendant une installation | `sudo dpkg --configure -a` |
| « A X11 server is already running for display :1 » | Verrous restés après un arrêt brutal | `sudo rm -f /tmp/.X1-lock /tmp/.X11-unix/X1` |
| Session VNC qui s'arrête aussitôt | Conflit avec la session GNOME, `dbus-launch` absent | Installation de `dbus-x11` et `xstartup` avec `unset ...` et `exec dbus-launch ...` |
| Connexion refusée (10061) | TigerVNC n'écoute qu'en local par défaut | `vncserver :1 -localhost no` |
| RealVNC Viewer impose un compte | Version 8.6.2 | Utilisation de TigerVNC Viewer |
| `pip3` bloqué | Ubuntu 24.04 | `sudo apt install websockify` |
| Authentication failure | Mauvais mot de passe VNC | Recréation avec `vncpasswd` |
| IP changée | Changement de réseau | Utilisation de `172.20.10.3` |

