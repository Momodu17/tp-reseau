**RAPPORT DE TP**

TP : Configuration et utilisation de RDP (Remote Desktop Protocol, accès à un bureau distant)

| **Binôme**   | **Mamadou Moustapha Kane**                                  |
|--------------|-------------------------------------------------------------|
| Enseignant   | Dr. GUEYE                                                   |
| Formation    | L3 GLSI, DGI-ESP                                            |
| Matière      | Services Réseaux Avancés                                    |
| Date         | 4 décembre 2026                                             |

# 1. Objectif

Configurer et utiliser le protocole RDP (Remote Desktop Protocol) pour accéder à distance, de façon sécurisée, au bureau d'un ordinateur Windows, puis s'y connecter depuis un client Windows et un client Linux.

# 2. Pré-requis

- Une machine Windows (édition Pro, Enterprise ou Education) comme serveur RDP : l'édition Famille ne supporte pas le serveur RDP.

- Une machine Windows ou Linux comme client RDP.

- Des droits administrateur sur la machine serveur.

# 3. Partie 1 : Activer le Bureau à distance sur le serveur Windows

**a) Vérifier l'édition de Windows :** Paramètres > Système > Informations système (Pro, Enterprise ou Education).

**b) Activer le Bureau à distance :** Paramètres > Système > Bureau à distance, activer puis confirmer. En PowerShell (administrateur) :

```powershell
# Ouvrir directement la page Bureau à distance
start ms-settings:remotedesktop

# Activer le Bureau à distance (RDP)
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
```

**c) Noter l'adresse IP du serveur :**

```powershell
ipconfig   # relever l'adresse IPv4, ex. 192.168.1.167
hostname   # ou le nom de l'ordinateur
```

**d) Configurer les utilisateurs autorisés :** Bureau à distance > Sélectionner les utilisateurs..., puis Ajouter le nom d'utilisateur (par défaut, seuls les administrateurs sont autorisés).

**e) Vérifier le pare-feu :** les règles Bureau à distance (TCP-In) et (UDP-In) doivent être activées :

```powershell
# Autoriser le Bureau à distance dans le pare-feu Windows
Enable-NetFirewallRule -DisplayGroup "Bureau à distance"

# Vérifier que le port RDP 3389 est bien en écoute
netstat -an | find "3389"
```

# 4. Partie 2 : Connexion depuis un client Windows

Sur la machine cliente, lancer Connexion Bureau à distance (rechercher « Remote Desktop », ou la commande mstsc).

```powershell
# Ouvrir l'outil Bureau à distance
mstsc

# Ou se connecter directement à l'adresse du serveur
mstsc /v:192.168.1.167
```

1. Saisir l'adresse IP (ou le nom) du serveur dans le champ Ordinateur, puis Se connecter.

2. Saisir le nom d'utilisateur et le mot de passe d'un compte autorisé sur le serveur.

3. Via Afficher les options : Affichage (résolution, couleurs), Ressources locales (son, presse-papiers, lecteurs locaux), Expérience (qualité selon la bande passante).

4. Une fois connecté, on accède au bureau distant comme si on y était physiquement.

# 5. Partie 3 : Connexion depuis un client Linux (Remmina)

Sur Ubuntu (et dérivés Debian), installer le client Remmina et son greffon RDP :

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

Lancer Remmina, cliquer sur Nouvelle connexion et renseigner :

- Protocole : RDP, Remote Desktop Protocol ;

- Serveur : l'adresse IP ou le nom d'hôte de la machine Windows ;

- Nom d'utilisateur et mot de passe, puis Enregistrer et se connecter.

En alternative, en ligne de commande avec FreeRDP :

```bash
sudo apt install freerdp2-x11
xfreerdp /v:192.168.1.167 /u:utilisateur /p:motdepasse /dynamic-resolution
```

# 6. Partie 4 : Activation du RDP de VirtualBox (VRDP)

VirtualBox peut offrir un accès distant à une VM via RDP. Dans l'interface, pour la VM : Configuration > Affichage > Serveur de bureau à distance, cocher Activer le serveur (nécessite l'Extension Pack), valider puis démarrer la VM. Équivalent en ligne de commande :

```bash
# Activer le serveur RDP de VirtualBox (VRDE) sur un port donné
VBoxManage modifyvm "NomDeLaVM" --vrde on --vrdeport 3390

# Démarrer la VM
VBoxManage startvm "NomDeLaVM"
```

Pour se connecter, il suffit d'avoir l'adresse IP de la machine physique (ex. 192.168.1.74) et un client RDP (Bureau à distance de Windows) :

```powershell
mstsc /v:192.168.1.74:3390
```

# 7. Partie 5 : Mise en œuvre de RDP sur Ubuntu (xrdp)

Pour compléter le TP, le serveur xrdp a été installé sur la machine virtuelle Ubuntu (VirtualBox) afin d'y accéder en RDP. Les captures suivantes illustrent l'installation, la vérification du service et du port 3389, l'état du pare-feu et l'écran de connexion.

![Figure 1 : Installation du paquet xrdp sur la VM Ubuntu (génération de la clé RSA, activation des services xrdp et xrdp-sesman)](media/4ea6e1fc1edfde7f314f877394f3ef7fea433c95.png)

*Figure 1 : Installation du paquet xrdp sur la VM Ubuntu (génération de la clé RSA, activation des services xrdp et xrdp-sesman)*

![Figure 2 : Vérification : le service xrdp est actif et écoute sur le port TCP 3389](media/4a34a677665bfa8c553d0b1571476c696264f482.png)

*Figure 2 : Vérification : le service xrdp est actif et écoute sur le port TCP 3389*

![Figure 3 : Pare-feu UFW actif avec les ports autorisés, dont 3389/tcp (RDP)](media/f8668bbde221764fb19db7b3278bd7f8753d6696.png)

*Figure 3 : Pare-feu UFW actif avec les ports autorisés, dont 3389/tcp (RDP)*

![Figure 4 : Écran de connexion xrdp (session Xorg, nom d'utilisateur et mot de passe)](media/3cbcc6cd7714ec258f103b54dd6a0269bbbd4cc6.png)

*Figure 4 : Écran de connexion xrdp (session Xorg, nom d'utilisateur et mot de passe)*

# 8. Conclusion

Ce TP a permis de configurer et d'utiliser RDP : activation du Bureau à distance sur un serveur Windows, ouverture du pare-feu sur le port 3389, puis connexion depuis un client Windows (mstsc) et un client Linux (Remmina / FreeRDP), ainsi que l'accès à une VM via le RDP de VirtualBox. RDP permet de prendre la main sur le bureau d'une machine distante comme si on était devant : c'est un outil essentiel de l'administration et du support à distance ; sur un réseau non fiable, il est recommandé de le sécuriser (VPN ou tunnel SSH).
