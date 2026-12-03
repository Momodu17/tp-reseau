# TP DHCP : Serveur Kea DHCPv4 avec backend MariaDB

**Étudiant :** Mamadou Moustapha Kane
**Formation :** L3 GLSI A, École Supérieure Polytechnique (ESP/UCAD), Dakar
**Matière :** Services Réseaux Avancés
**Date :** 3 décembre 2026

---

## 1. Objectif

Mettre en place un serveur DHCP avec **Kea** (`kea-dhcp4-server`) :

- configurer un subnet avec un pool d'adresses ;
- stocker les baux (leases) dans une base **MariaDB/MySQL** ;
- valider la configuration et démarrer le service.

## 2. Environnement

| Élément | Valeur |
|---|---|
| Hôte | MacBook (puce Apple M2) |
| Virtualisation | UTM |
| Système invité | Ubuntu 22.04.5 LTS (ARM64) |
| Nom de la VM | `server` |
| Interface réseau | `enp0s1` (IP `192.168.64.2/24`) |
| Kea | 2.0.2 |
| Base de données | MariaDB 10.6.23 |

---

## 3. Réalisation étape par étape

### Étape 1 : Installation des paquets

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server kea-admin mariadb-server
```

Les paquets `kea-common`, `kea-dhcp4-server` et `kea-admin` (version 2.0.2) sont installés.

![Installation des paquets](images/01-installation-paquets.png)

### Étape 2 : Création de la base et de l'utilisateur

```bash
sudo mysql
```

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'passe123';
GRANT ALL ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Chaque requête répond `Query OK`.

![Création de la base kea](images/02-creation-base-utilisateur.png)

### Étape 3 : Création des tables de Kea

```bash
sudo kea-admin db-init mysql -u kea -p passe123 -n kea
sudo kea-admin db-version mysql -u kea -p passe123 -n kea
```

Le script `dhcpdb_create.mysql` s'exécute avec succès (`mysql returned status code 0`) et la version du schéma est **12.0**.

![Initialisation du schéma Kea](images/03-initialisation-tables-kea.png)

### Étape 4 : Configuration de MariaDB (écoute sur toutes les interfaces)

Fichier modifié : `/etc/mysql/mariadb.conf.d/50-server.cnf`

```ini
bind-address            = 0.0.0.0
```

```bash
sudo systemctl restart mariadb
sudo ss -ltn | grep 3306
```

Résultat : `LISTEN 0 80 0.0.0.0:3306`, MariaDB écoute bien sur toutes les interfaces.

![MariaDB écoute sur 0.0.0.0:3306](images/04-mariadb-bind-address.png)

### Étape 5 : Configuration de Kea

Sauvegarde de l'ancien fichier puis écriture de la nouvelle configuration :

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old
sudo nano /etc/kea/kea-dhcp4.conf
```

Contenu final de `/etc/kea/kea-dhcp4.conf` :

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

**Deux adaptations par rapport au modèle de départ :**

1. **Interface `enp0s1` au lieu de `enp0s3`** : sur la VM UTM ARM64, l'interface réseau s'appelle `enp0s1` (vérifié avec `ip -4 a`).
2. **Bloc `hooks-libraries` retiré** : le chemin `/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql.so` n'existe pas sur une VM ARM64 (erreur `HOOKS_OPEN_ERROR ... No such file or directory`). Le journal de Kea indique `host backend types are available: mysql postgresql` : le support MySQL est déjà intégré dans cette version, donc la bibliothèque externe n'est pas nécessaire pour la base des baux.

### Étape 6 : Droits du fichier (il contient le mot de passe)

```bash
sudo chown root:_kea /etc/kea/kea-dhcp4.conf
sudo chmod 640 /etc/kea/kea-dhcp4.conf
```

Seuls `root` et le groupe `_kea` peuvent lire le fichier.

![Droits du fichier de configuration](images/05-droits-fichier-config.png)

### Étape 7 : Vérification de la configuration

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Résultat : aucune erreur, et Kea reconnaît le subnet :

```
DHCPSRV_CFGMGR_ADD_IFACE listening on interface enp0s1
DHCPSRV_CFGMGR_NEW_SUBNET4 a new subnet has been added to configuration: 192.168.10.0/24 with params: t1=900, t2=1800, valid-lifetime=3600
```

### Étape 8 : Démarrage de Kea

```bash
sudo systemctl enable kea-dhcp4-server
sudo systemctl restart kea-dhcp4-server
systemctl is-active kea-dhcp4-server
sudo journalctl -u kea-dhcp4-server -n 20 --no-pager
```

Le service est `active`. Le journal contient bien les deux messages attendus :

- `DHCPSRV_MYSQL_DB opening MySQL lease database: host=127.0.0.1 name=kea ... type=mysql`
- `DHCP4_STARTED Kea DHCPv4 server version 2.0.2 started`

(Les avertissements `MYSQL_OPT_RECONNECT is deprecated` sont sans conséquence.)

![Démarrage de Kea et journal](images/06-demarrage-kea-journal.png)

### Étape 9 : Vérification des baux dans la base

```bash
sudo mysql kea -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM lease4;"
```

La requête s'exécute sans erreur et la table `lease4` est vide, ce qui est normal : aucun client n'a encore demandé d'adresse.

![Table lease4](images/07-verification-baux.png)

---

## 4. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Coller du texte impossible dans la fenêtre UTM | Le presse-papiers n'est pas partagé avec la VM | Connexion en **SSH depuis le Terminal du Mac** (`ssh moustapha@192.168.64.2`) |
| `Syntax check failed ... :485.1: unexpected {` | Il restait l'ancien contenu du fichier après le collage | Fichier vidé avec `truncate -s 0`, puis réécrit en une commande avec `tee` |
| `wc: Permission denied` | Fichier en `640` après l'étape 6 | Utiliser `sudo wc -l` |
| `HOOKS_OPEN_ERROR` sur `libdhcp_mysql.so` | Chemin `x86_64` sur une VM ARM64 | Suppression du bloc `hooks-libraries` (backend MySQL déjà intégré) |
| Interface `enp0s3` inconnue | Nom différent sur UTM ARM64 | Remplacement par `enp0s1` |

---

## 5. État d'avancement et limites

**Réalisé :**

- installation de Kea et MariaDB ;
- base `kea` et schéma initialisés (version 12.0) ;
- subnet `192.168.10.0/24` avec pool `192.168.10.100 - 192.168.10.200` ;
- syntaxe validée avec `kea-dhcp4 -t` ;
- service démarré avec les baux stockés dans MySQL.

**Non réalisé à ce stade :**

- **réservation par adresse MAC** (point 1 de l'énoncé) ;
- **observation du cycle DORA avec Wireshark** (filtre `bootp`) sur un poste client ;
- **vérification de l'adresse fixe réservée** ;
- **interrogation des baux via l'API REST** (`lease4-get-all`).

La VM serveur est sur le réseau `192.168.64.0/24` (réseau partagé UTM), alors que le subnet configuré dans Kea est `192.168.10.0/24`. Un client réel ne recevra donc pas d'adresse tant que le réseau de test n'est pas aligné avec le subnet Kea. La table `lease4` vide est cohérente avec cette situation.

---

## 6. Conclusion

Le serveur Kea DHCPv4 est installé, configuré avec un subnet et un pool, et fonctionne avec MariaDB comme backend de stockage des baux. Les tests de bout en bout avec un client (DORA, réservation MAC, API REST) restent à faire.

> ⚠️ Le mot de passe `passe123` est celui du TP en environnement de test uniquement.
