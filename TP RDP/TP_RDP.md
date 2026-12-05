# TP RDP : Configuration et utilisation du Bureau à distance

**Matière :** Services Réseaux Avancés – Dr. GUEYE
**Classe :** L3 GLSI A – ESP (DGI) – 2026-2027
**Étudiants :** Sokhna Aichatou Amanatoulaye Fall et El Hadji Mamadou Thiam


---

## Objectif

Configurer et utiliser **RDP** (Remote Desktop Protocol) pour accéder à un ordinateur Windows à distance, de façon sécurisée.

RDP utilise le port **TCP/UDP 3389**.

## Mon environnement

| Élément | Valeur |
|---|---|
| Serveur RDP | PC Windows 11 Pro, nom `DESKTOP-T41983S` |
| Compte utilisé | `etudiant` |
| Client Linux | VM Kali Linux (VirtualBox) |
| IP du PC (Wi-Fi) | `192.168.1.38`, puis `192.168.1.9` (adresse donnée par DHCP, elle a changé) |
| IP de la VM (pont) | `192.168.1.39` |
| Réseau privé hôte VirtualBox | `192.168.56.1` (côté PC) |

## Schéma de fonctionnement

```
Utilisateur (client Windows/Linux)
        │  Connexion RDP (TCP 3389)
        ▼
Réseau local / VPN
        │  Authentification + chiffrement
        ▼
Serveur Windows (RDP activé) ──► Session distante (bureau complet)
```

---

## Partie 1 : Activer le Bureau à distance sur le serveur

### 1. Vérifier la version de Windows

Paramètres > Système > Informations système (ou `Win + R` puis `winver`).
Il faut **Pro, Enterprise ou Education**. La version Home ne peut pas être serveur RDP.
Chez moi : **Windows 11 Pro**.

![Version de Windows]
![alt text](<images/Capture d'écran 2026-12-05 085537.png>)



### 2. Activer le Bureau à distance

Paramètres > Système > Bureau à distance, puis mettre l'option sur **Activé** et confirmer.

![Bureau à distance activé]
![alt text](<images/Capture d'écran 2026-12-03 164009.png>)

![alt text](<images/Capture d'écran 2026-12-03 161800.png>)

J'ai relevé le nom du PC (`DESKTOP-T41983S`) et son IP avec :

```
hostname
ipconfig
```
![alt text](<images/Capture d'écran 2026-12-05 094013.png>)

### 3. Autoriser un utilisateur

Par défaut, seuls les administrateurs peuvent se connecter.
Dans « Utilisateurs du Bureau à distance » : **Ajouter**, saisir le nom du compte (`etudiant`), puis **OK**.

![Utilisateurs du Bureau à distance](images/03-utilisateurs-rdp.png)

![alt text](<images/Capture d'écran 2026-12-03 161826.png>)

### 4. Vérifier le pare-feu

Pour ouvrir directement les fenêtres, j'ai utilisé :

| Ce que je cherche | Commande (`Win + R`) |
|---|---|
| Pare-feu avec fonctions avancées | `wf.msc` |
| Applications autorisées | `firewall.cpl` |

Dans les applications autorisées, j'ai coché **Bureau à distance** et **Bureau à distance (WebSocket)** en Privé et Public.
Dans `wf.msc` > Règles de trafic entrant, j'ai vérifié que **Bureau à distance (TCP-In)** et **(UDP-In)** sont activées.


![alt text](<images/Capture d'écran 2026-12-03 163828.png>)

Vérification en PowerShell (administrateur) :

```powershell
Enable-NetFirewallRule -DisplayGroup "Bureau à distance"
netstat -an | findstr 3389
```

Le port 3389 doit être en `LISTENING` mais vu que c port était occupé nous avons changé le port en 3390
![alt text](<images/Capture d'écran 2026-12-04 115513.png>)
---

## Partie 2 : Connexion depuis un client Windows

1. Lancer l'outil avec la commande :
   ```
   mstsc
   ```
2. Saisir l'IP ou le nom du serveur dans **Ordinateur**, puis **Connexion**.
3. Entrer le nom d'utilisateur et le mot de passe d'un compte autorisé.
4. Dans **Afficher les options** :
   - **Affichage** : résolution et profondeur de couleur
   - **Ressources locales** : son, presse-papiers, lecteurs (utile pour transférer des fichiers)
   - **Expérience** : qualité selon la bande passante
![alt text](<images/Capture d'écran 2026-12-03 171140.png>)
### ⚠️ Problème rencontré : erreur de session

J'ai d'abord essayé de me connecter à `DESKTOP-T41983S` depuis le **même PC**. Résultat :

> « Votre ordinateur n'a pas pu se connecter à une autre session de la console sur l'ordinateur distant, car une session est en cours. »

![alt text](<images/Capture d'écran 2026-12-05 091043.png>)

**Explication :** un PC ne peut pas se connecter en RDP sur lui-même. Il faut un client différent du serveur.
**Solution :** j'ai utilisé une **machine virtuelle** comme client (Partie 3). Le client Windows `mstsc` est ensuite testé dans la Partie 4, vers la VM.

---

## Partie 3 : Connexion depuis un client Linux (Kali)

### 1. Installer Remmina

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

### ⚠️ Problème rencontré : `apt update` échoue

`apt update` donnait des erreurs « délai de connexion dépassé » vers `kali.download`, alors que la VM avait bien Internet (`ping 8.8.8.8` et `ping kali.download` fonctionnaient).




**Cause :** `apt` essayait d'abord des adresses IPv6 qui expiraient.
**Solution :** forcer l'IPv4.

```bash
sudo apt -o Acquire::ForceIPv4=true update
sudo apt -o Acquire::ForceIPv4=true install remmina remmina-plugin-rdp
```
![alt text](<images/Capture d'écran 2026-12-04 103406.png>)  ; ![alt text](<images/Capture d'écran 2026-12-04 103514.png>)




### 2. Configurer la connexion

Lancer Remmina :

```bash
remmina
```

Nouvelle connexion avec :

| Champ | Valeur |
|---|---|
| Protocole | RDP – Remote Desktop Protocol |
| Serveur | IP du PC Windows |
| Nom d'utilisateur | `etudiant` |
| Mot de passe | celui du compte |
| Domaine | `DESKTOP-T41983S` |

Puis **Enregistrer et se connecter**.

![alt text](<images/Capture d'écran 2026-12-04 104202.png>)
![alt text](<images/Capture d'écran 2026-12-04 110404.png>)

### ⚠️ Problème rencontré : « No route to host »

Avec l'IP Wi-Fi du PC (`192.168.1.38`), la connexion échouait.

Mes tests dans Kali :

```bash
ip a                        # la VM a 192.168.1.39 (bien en accès par pont)
ping -c 3 192.168.1.1       # le routeur répond
ping -c 3 192.168.1.38      # Destination Host Unreachable
ip neigh                    # 192.168.1.38 en FAILED
nc -zv 192.168.1.38 3389    # No route to host
```

Remmina affichait l'erreur `Aucun chemin d'accès pour atteindre l'hôte cible [113]` (même cause).

![nc No route to host]

![ip neigh FAILED]

![Erreur Remmina]

**Analyse :**
- Le routeur répond, donc la VM a bien accès au réseau.
- Le PC ne répond jamais à la VM : le problème est la liaison VM ↔ PC sur le Wi-Fi, pas RDP, ni le mot de passe, ni le pare-feu.

**Solution :** ajouter une **deuxième carte réseau** à la VM en **Réseau privé hôte** (VirtualBox). Elle relie la VM directement au PC.

1. Éteindre complètement la VM (les options sont grisées si elle est allumée).
2. VirtualBox > Configuration > Réseau > **Adapter 2** : activer, mode **Réseau privé hôte**.
3. L'Adapter 1 reste en **Accès par pont** (pour garder Internet).
4. Redémarrer la VM, puis vérifier `ip a` (une interface `eth1` en `192.168.56.x`).

```bash
nc -zv 192.168.56.1 3389
```
![alt text](<images/Capture d'écran 2026-12-04 113648.png>)

Résultat : `3389 (ms-wbt-server) open`.
![alt text](<images/Capture d'écran 2026-12-04 114439.png>)
![alt text](<images/Capture d'écran 2026-12-04 115106.png>)

> 📸 **Capture à insérer :** la configuration réseau VirtualBox avec l'Adapter 2 en réseau privé hôte.

![alt text](<images/Capture d'écran 2026-12-05 092324.png>)


Dans Remmina, j'ai changé le **Serveur** pour `192.168.56.1`.
![alt text](<images/Capture d'écran 2026-12-04 111241.png>)
![alt text](<images/Capture d'écran 2026-12-04 111307.png>)
![alt text](<images/Capture d'écran 2026-12-04 111426.png>)
### 3. Tester la connexion

- Au premier lancement, Remmina demande **« Accepter le certificat ? »** : je clique sur **Oui**.


- Un message prévient qu'**un autre utilisateur est connecté** (ma session sur le PC) : si on continue, il sera déconnecté. Je clique sur **Oui**.
![alt text](<images/Capture d'écran 2026-12-04 112854.png>)


- Le bureau Windows s'affiche. J'ai testé l'interaction avec une application et l'explorateur de fichiers.


### 4. Options de Remmina

Plein écran, redimensionnement de la fenêtre, résolution, profondeur de couleur (GFX RFX 32 bpp), presse-papiers, onglets Avancé / Comportement / Tunnel SSH.


---

## Partie 4 : Serveur RDP de VirtualBox (accès à la VM)

Ici, c'est l'inverse : la **VM est le serveur** et le PC Windows est le **client** (`mstsc`).

### ⚠️ Problème rencontré : le port 3389 est déjà pris

Le Bureau à distance de Windows écoute déjà sur 3389 :

```
netstat -an | findstr 3389
TCP    0.0.0.0:3389    0.0.0.0:0    LISTENING
```

**Solution :** utiliser le port **3390** pour VirtualBox.
![alt text](<images/Capture d'écran 2026-12-04 115513.png>)

### 1. Activer le serveur RDP de la VM

VirtualBox > Configuration de la VM > **Affichage** > onglet **Bureau à distance** :

| Option | Valeur |
|---|---|
| Activer le serveur | coché |
| Port du serveur | `3390` |
| Méthode d'authentification | `Null` |
| Délai d'authentification | `5000` |

![alt text](<images/Capture d'écran 2026-12-04 115106.png>)


Si « Activer le serveur » est grisé, il faut installer le **VirtualBox Extension Pack** (même version que VirtualBox). Vérification :

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list extpacks
```

### 2. Démarrer la VM et vérifier le port

```powershell
netstat -an | findstr 3390
```

Il doit afficher `0.0.0.0:3390 ... LISTENING`.

![alt text](<images/Capture d'écran 2026-12-04 115609.png>)


### 3. Relever l'IP de la machine physique

```
ipconfig
```

Pour se connecter, on utilise l'IP de la **machine physique** (pas celle de la VM). Chez moi, elle a changé en cours de TP (DHCP) : `192.168.1.38` puis **`192.168.1.9`**.

![alt text](<images/Capture d'écran 2026-12-04 115609.png>)


### 4. Tester avec `mstsc`

`Win + R` > `mstsc`, puis dans **Ordinateur** :

```
192.168.1.9:3390
```

Avertissement « Impossible de vérifier l'identité de l'ordinateur distant » : **Oui**.

Les résultats des photos sur une machine windows avec un client RDP , excusez pour la partie linux je n'ai pas réussi à faire un bon capture
![alt text](<images/Capture d'écran 2026-12-04 115800.png>)
![alt text](<images/Capture d'écran 2026-12-04 120014.png>)

### 5. Manipulation dans la VM

Dans le terminal de la VM, ouvert via la fenêtre RDP :

```bash
ip a
```
![alt text](<images/Capture d'écran 2026-12-04 120149.png>)


**Remarque :** l'IP de la VM est différente de celle de la machine physique. On se connecte à la machine physique, et VirtualBox redirige vers la VM.

---

## Bonnes pratiques de sécurité

- **NLA** (authentification au niveau du réseau) : à garder activée.
- **Mots de passe forts** et liste d'utilisateurs RDP limitée.
- **Verrouillage de compte** après plusieurs échecs (contre le brute force).
- **Ne pas exposer le port 3389 sur Internet** : passer par un **VPN**.
- **Changer le port par défaut** pour éviter les scans automatiques.
- **Restreindre le pare-feu** à certaines IP sources.
- **Mises à jour Windows** pour corriger les failles.
- Dans VirtualBox, l'authentification `Null` n'est **pas sécurisée** (n'importe qui peut se connecter). C'est acceptable pour un test en réseau local, pas en production.

---

## Conclusion

Ce TP m'a permis de :
- activer le Bureau à distance sur Windows 11 Pro, gérer les utilisateurs autorisés et le pare-feu ;
- me connecter depuis un client Linux (Remmina sur Kali) ;
- activer le serveur RDP de VirtualBox et m'y connecter avec `mstsc`.

**Ce que j'ai appris des problèmes rencontrés :**
- un PC ne peut pas se connecter en RDP à lui-même ;
- `apt` peut échouer à cause de l'IPv6 (solution : `Acquire::ForceIPv4=true`) ;
- « No route to host » veut dire que le trafic n'arrive pas : le réseau privé hôte de VirtualBox a réglé le problème ;
- deux services ne peuvent pas partager le même port (3389 → 3390) ;
- les IP en DHCP changent, il faut toujours les revérifier.
