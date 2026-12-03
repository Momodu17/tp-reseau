**RAPPORT DE TP**

TP DHCP : Serveur Kea DHCPv4 avec backend MariaDB

| **Étudiant** | **Mamadou Moustapha Kane**                                  |
|--------------|-------------------------------------------------------------|
| Formation    | L3 GLSI A, École Supérieure Polytechnique (ESP/UCAD), Dakar |
| Matière      | Services Réseaux Avancés                                    |
| Date         | 3 décembre 2026                                             |

# 1. Objectif

Mettre en place un serveur DHCP avec Kea (kea-dhcp4-server) en réalisant les opérations suivantes :

- configurer un subnet avec un pool d'adresses ;

- stocker les baux (leases) dans une base MariaDB/MySQL ;

- valider la syntaxe de la configuration et démarrer le service.

# 2. Environnement

| **Élément**      | **Valeur**                 |
|------------------|----------------------------|
| Machine hôte     | MacBook (puce Apple M2)    |
| Virtualisation   | UTM                        |
| Système invité   | Ubuntu 22.04.5 LTS (ARM64) |
| Nom de la VM     | server                     |
| Interface réseau | enp0s1 (192.168.64.2/24)   |
| Kea              | version 2.0.2              |
| Base de données  | MariaDB 10.6.23            |

# 3. Réalisation étape par étape

## Étape 1 : Installation des paquets

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server kea-admin mariadb-server
```

Les paquets kea-common, kea-dhcp4-server et kea-admin (version 2.0.2) sont installés correctement.

![Figure 1 : Installation de Kea et de MariaDB](media/f1ff4d66d92f5bc9c030125cd4a7a3b49390d6bc.png)

*Figure 1 : Installation de Kea et de MariaDB*

## Étape 2 : Création de la base et de l'utilisateur

```bash
sudo mysql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'passe123';
GRANT ALL ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Chaque requête répond « Query OK » : la base kea et l'utilisateur kea sont créés.

![Figure 2 : Création de la base kea et de l'utilisateur](media/8af6a1c5e04c228b1d75a9794cbf5400e43d7e02.png)

*Figure 2 : Création de la base kea et de l'utilisateur*

## Étape 3 : Création des tables de Kea

```bash
sudo kea-admin db-init mysql -u kea -p passe123 -n kea
sudo kea-admin db-version mysql -u kea -p passe123 -n kea
```

Le script dhcpdb_create.mysql s'exécute avec succès (mysql returned status code 0) et la version du schéma affichée est 12.0.

![Figure 3 : Initialisation du schéma de base de données Kea](media/983b859cd0045774c636cfa4e84c39da5987540f.png)

*Figure 3 : Initialisation du schéma de base de données Kea*

## Étape 4 : Configuration de MariaDB

Dans le fichier /etc/mysql/mariadb.conf.d/50-server.cnf, la ligne suivante est utilisée pour que MariaDB écoute sur toutes les interfaces :

```bash
bind-address = 0.0.0.0
sudo systemctl restart mariadb
sudo ss -ltn | grep 3306
```

Le résultat « LISTEN 0 80 0.0.0.0:3306 » confirme que MariaDB écoute bien sur le port 3306.

![Figure 4 : MariaDB écoute sur 0.0.0.0:3306](media/a2699b9fbcf07a1fe2ccbc1d16f164bcbcd1a530.png)

*Figure 4 : MariaDB écoute sur 0.0.0.0:3306*

## Étape 5 : Configuration de Kea

L'ancien fichier est sauvegardé, puis remplacé par la configuration suivante :

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old
sudo nano /etc/kea/kea-dhcp4.conf
```

Contenu final de /etc/kea/kea-dhcp4.conf :

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [
        "enp0s1"
      ]
    },
    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "passe123",
      "host": "127.0.0.1",
      "port": 3306
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [
          {
            "pool": "192.168.10.100 - 192.168.10.200"
          }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.10.1"
          },
          {
            "name": "domain-name-servers",
            "data": "1.1.1.1, 8.8.8.8"
          },
          {
            "name": "domain-name",
            "data": "glsi.local"
          }
        ]
      }
    ]
  }
}
```

Deux adaptations ont été nécessaires par rapport au modèle de départ :

- **Interface enp0s1 au lieu de enp0s3 :** sur la VM UTM ARM64, l'interface réseau s'appelle enp0s1 (vérifié avec la commande ip -4 a).

- **Bloc hooks-libraries retiré :** le chemin /usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql.so n'existe pas sur une VM ARM64 (erreur HOOKS_OPEN_ERROR : No such file or directory). Le journal de Kea indique « host backend types are available: mysql postgresql » : le support MySQL est déjà intégré, la bibliothèque externe n'est donc pas nécessaire pour stocker les baux.

## Étape 6 : Droits du fichier de configuration

Le fichier contient le mot de passe de la base : on restreint donc son accès.

```bash
sudo chown root:_kea /etc/kea/kea-dhcp4.conf
sudo chmod 640 /etc/kea/kea-dhcp4.conf
```

![Figure 5 : Droits appliqués au fichier kea-dhcp4.conf](media/a772b4dc0f56b50e9f54490b4811d8023447393a.png)

*Figure 5 : Droits appliqués au fichier kea-dhcp4.conf*

## Étape 7 : Vérification de la configuration

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

La vérification ne signale aucune erreur, et Kea reconnaît l'interface et le subnet :

```bash
DHCPSRV_CFGMGR_ADD_IFACE listening on interface enp0s1
DHCPSRV_CFGMGR_NEW_SUBNET4 a new subnet has been added to configuration:
192.168.10.0/24 with params: t1=900, t2=1800, valid-lifetime=3600
```

## Étape 8 : Démarrage de Kea

```bash
sudo systemctl enable kea-dhcp4-server
sudo systemctl restart kea-dhcp4-server
systemctl is-active kea-dhcp4-server
sudo journalctl -u kea-dhcp4-server -n 20 --no-pager
```

Le service est « active ». Le journal contient les deux messages attendus :

- DHCPSRV_MYSQL_DB : opening MySQL lease database (host=127.0.0.1, name=kea, type=mysql) ;

- DHCP4_STARTED : Kea DHCPv4 server version 2.0.2 started.

Les avertissements « MYSQL_OPT_RECONNECT is deprecated » n'ont pas de conséquence sur le fonctionnement.

![Figure 6 : Démarrage de Kea et journal du service](media/dcfb77c44d2dcb79c03d57ba7784af89cbdb1075.png)

*Figure 6 : Démarrage de Kea et journal du service*

## Étape 9 : Vérification des baux dans la base

```bash
sudo mysql kea -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac,
hostname, expire FROM lease4;"
```

La requête s'exécute sans erreur. La table lease4 est vide, ce qui est normal : aucun client n'a encore demandé d'adresse.

![Figure 7 : Interrogation de la table lease4](media/83a7222b45dd47e1c618de57a0ed9f66dcc09bb9.png)

*Figure 7 : Interrogation de la table lease4*

# 4. Problèmes rencontrés et solutions

| **Problème**                                      | **Cause**                                  | **Solution**                                                            |
|---------------------------------------------------|--------------------------------------------|-------------------------------------------------------------------------|
| Impossible de coller du texte dans la fenêtre UTM | Presse-papiers non partagé avec la VM      | Connexion en SSH depuis le Terminal du Mac (ssh moustapha@192.168.64.2) |
| Syntax check failed : 485.1 unexpected {          | Reste de l'ancien contenu après le collage | Fichier vidé avec truncate -s 0, puis réécrit avec tee                  |
| wc : Permission denied                            | Fichier en mode 640 après l'étape 6        | Utiliser sudo wc -l                                                     |
| HOOKS_OPEN_ERROR sur libdhcp_mysql.so             | Chemin x86_64 sur une VM ARM64             | Suppression du bloc hooks-libraries (backend MySQL déjà intégré)        |
| Interface enp0s3 introuvable                      | Nom différent sur UTM ARM64                | Remplacement par enp0s1                                                 |

# 5. État d'avancement et limites

Réalisé :

- installation de Kea et de MariaDB ;

- base kea et schéma initialisés (version 12.0) ;

- subnet 192.168.10.0/24 avec pool 192.168.10.100 - 192.168.10.200 ;

- syntaxe validée avec kea-dhcp4 -t ;

- service démarré, baux stockés dans MySQL.

Non réalisé à ce stade :

- réservation par adresse MAC ;

- observation du cycle DORA avec Wireshark (filtre bootp) depuis un poste client ;

- vérification de l'adresse fixe réservée ;

- interrogation des baux via l'API REST (lease4-get-all).

La VM serveur se trouve sur le réseau 192.168.64.0/24 (réseau partagé d'UTM), alors que le subnet configuré dans Kea est 192.168.10.0/24. Un client réel ne recevra donc pas d'adresse tant que le réseau de test n'est pas aligné avec le subnet Kea. La table lease4 vide est cohérente avec cette situation.

# 6. Conclusion

Le serveur Kea DHCPv4 est installé et configuré avec un subnet et un pool d'adresses, et il fonctionne avec MariaDB comme backend de stockage des baux. Les tests de bout en bout avec un client (cycle DORA, réservation MAC, API REST) restent à effectuer.

Remarque : le mot de passe « passe123 » est celui du TP, utilisé uniquement dans un environnement de test.
