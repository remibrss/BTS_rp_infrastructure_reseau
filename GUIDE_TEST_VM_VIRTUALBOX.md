# GUIDE TEST VM SERVEUR - INFRASTRUCTURE CISCO PHYSIQUE
## RP-01 - École IRIS Nice

---

**Projet** : Infrastructure Réseau Sécurisée IRIS Nice  
**Auteur** : Rémi BEARS - BTS SIO SISR  
**Date** : Avril 2026  
**Environnement** : VirtualBox + Équipements Cisco Physiques  
**Objectif** : Tester les services DHCP + RADIUS + LDAP sur VM avant déploiement serveur physique

---

## TABLE DES MATIÈRES

1. [Architecture du Lab](#1-architecture-du-lab)
2. [Prérequis](#2-prérequis)
3. [Création VM Serveur Debian](#3-création-vm-serveur-debian)
4. [Configuration Réseau VM](#4-configuration-réseau-vm)
5. [Installation OpenLDAP](#5-installation-openldap)
6. [Installation Kea DHCP Server](#6-installation-kea-dhcp-server)
7. [Installation FreeRADIUS + Intégration LDAP](#7-installation-freeradius--intégration-ldap)
8. [Configuration Switch Cisco](#8-configuration-switch-cisco)
9. [Configuration Routeur Cisco](#9-configuration-routeur-cisco)
10. [Tests de Validation](#10-tests-de-validation)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. ARCHITECTURE DU LAB

### 1.1 Schéma simplifié

```
                    INTERNET
                        |
        ┌───────────────┴───────────────┐
        │   Routeur Cisco 1941W         │
        │   (PHYSIQUE)                  │
        │   192.168.99.20               │
        └───────────────┬───────────────┘
                        │
                   Trunk 802.1Q
                   VLANs 10,20,30,40,99
                        │
        ┌───────────────┴───────────────┐
        │   Switch Catalyst 2960-S      │
        │   (PHYSIQUE)                  │
        │   192.168.99.10               │
        └────┬──────────────────────────┘
             │
        Port Access VLAN 99
             │
        ┌────┴─────────────────────────┐
        │   TON PC (Windows)           │
        │   2 interfaces réseau        │
        │   - NAT (Internet)           │
        │   - Bridge (Switch)          │
        │                              │
        │   ┌──────────────────────┐   │
        │   │  VirtualBox          │   │
        │   │                      │   │
        │   │  VM Debian 13        │   │
        │   │  192.168.99.21       │   │
        │   │                      │   │
        │   │  • OpenLDAP          │   │
        │   │  • Kea DHCP Server   │   │
        │   │  • FreeRADIUS        │   │
        │   └──────────────────────┘   │
        └──────────────────────────────┘
```

**Principe :** La VM Debian tourne sur ton PC, connectée au switch physique via **mode Bridge**. Elle aura l'IP **192.168.99.21** (VLAN 99).

### 1.2 Plan d'adressage

| VLAN | Nom | Réseau | Passerelle | Usage |
|------|-----|--------|------------|-------|
| 10 | ETUDIANTS | 192.168.10.0/24 | 192.168.10.1 | Postes étudiants |
| 20 | PROFS | 192.168.20.0/24 | 192.168.20.1 | Postes professeurs |
| 30 | ADMINS | 192.168.30.0/24 | 192.168.30.1 | Personnel admin |
| 40 | GUESTS | 192.168.40.0/24 | 192.168.40.1 | Wi-Fi invités |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 | **VM Serveur + équipements** |

### 1.3 Adresses IP Management

| Équipement | IP | Rôle |
|------------|-----|------|
| Routeur 1941W | 192.168.99.20 | Gateway, routage inter-VLAN |
| Switch 2960-S | 192.168.99.10 | Segmentation VLAN |
| **VM Serveur Debian** | **192.168.99.21** | **OpenLDAP + Kea DHCP + FreeRADIUS** |

---

## 2. PRÉREQUIS

### 2.1 Matériel physique nécessaire

- [X] **Routeur Cisco 1941W** (configuré selon `config_routeur_1941w.md`)
- [X] **Switch Cisco Catalyst 2960-S** (configuré selon `config_switch_2960s.md`)
- [X] **Câble Ethernet** pour relier ton PC au switch
- [X] **PC Windows** avec VirtualBox installé

### 2.2 Logiciels à télécharger

| Logiciel | URL | Taille | Notes |
|----------|-----|--------|-------|
| **VirtualBox** | https://www.virtualbox.org/wiki/Downloads | ~100 MB | Version 7.0+ |
| **Debian 12 ISO** | https://www.debian.org/distrib/netinst | ~400 MB | netinst suffit |

### 2.3 Prérequis réseau

⚠️ **Avant de commencer, vérifie que :**
- Le routeur 1941W est accessible (ping 192.168.99.20)
- Le switch 2960-S est accessible (ping 192.168.99.10)
- Ton PC est branché sur un port du switch configuré en **access VLAN 99**

---

## 3. CRÉATION VM SERVEUR DEBIAN

### 3.1 Créer la VM dans VirtualBox

**Ouvrir VirtualBox → Nouvelle**

**Paramètres VM :**
```
Nom : IRIS-Serveur-Debian
Type : Linux
Version : Debian (64-bit)
RAM : 2048 MB (2 GB)
Disque : 20 GB (dynamique)
```

**⚠️ CONFIGURATION RÉSEAU CRITIQUE :**

1. **VM Settings** → **Réseau** → **Adaptateur 1**
2. **Mode d'accès réseau** : **Accès par pont (Bridge)**
3. **Nom** : Sélectionner ta **carte Ethernet physique** (celle branchée au switch)
   - Ne PAS sélectionner Wi-Fi
   - Exemple : "Realtek PCIe GbE Family Controller"

**Pourquoi Bridge ?**  
La VM aura une IP sur le même réseau que le switch (VLAN 99), comme si c'était un serveur physique branché au switch.

### 3.2 Installer Debian 12

**Monter l'ISO :**
- **Configuration** → **Stockage** → **Contrôleur IDE** → Ajouter `debian-12.x.x-amd64-netinst.iso`

**Démarrer la VM → Choisir "Install" (pas Graphical)**

**Paramètres installation :**
```
Langue : Français (ou English)
Pays : France
Clavier : Français
Nom machine : iris-server
Domaine : iris-nice.local
Mot de passe root : IrisRoot2026!
Utilisateur : admin / AdminIris2026!
```

**Partitionnement disque :**
- Sélectionner **"Assisté - utiliser tout le disque"**
- **"Tout dans une seule partition"**

**Sélection logiciels :**
```
DÉCOCHER TOUT sauf :
[X] Serveur SSH
[X] Utilitaires usuels du système
```

**Finaliser :**
- GRUB : **Oui**, installer sur `/dev/sda`
- Redémarrer

---

## 4. CONFIGURATION RÉSEAU VM

### 4.1 Configuration IP statique VLAN 99

**Se connecter à la VM Debian :**
```bash
# Login : root
# Mot de passe : IrisRoot2026!
```

**Identifier l'interface réseau :**
```bash
ip addr
# Noter le nom de l'interface (ex: enp0s3, ens33)
```

**Éditer la configuration réseau :**
```bash
nano /etc/network/interfaces
```

**Contenu à mettre (remplace `enp0s3` par TON interface) :**
```conf
# Interface loopback
auto lo
iface lo inet loopback

# Interface réseau - IP STATIQUE VLAN 99
auto enp0s3
iface enp0s3 inet static
    address 192.168.99.21
    netmask 255.255.255.0
    gateway 192.168.99.1
    dns-nameservers 8.8.8.8 1.1.1.1
```

**Sauvegarder :** `Ctrl+X` → `Y` → `Entrée`

**Redémarrer le réseau :**
```bash
systemctl restart networking
```

### 4.2 Vérifier la connectivité

**Vérifier l'IP :**
```bash
ip addr show enp0s3
# Doit afficher : inet 192.168.99.21/24
```

**Tester connectivité vers routeur :**
```bash
ping 192.168.99.1   # Passerelle routeur VLAN 99
ping 192.168.99.20  # Interface management routeur
ping 192.168.99.10  # Interface management switch
```

**✅ Si ça ping → Configuration réseau OK**  
**❌ Si timeout → Vérifier section Troubleshooting**

---

## 5. INSTALLATION OPENLDAP

### 5.1 Installer OpenLDAP

```bash
apt update
apt install slapd ldap-utils -y
```

**Configuration initiale automatique :**
```bash
dpkg-reconfigure slapd
```

**Répondre aux questions :**
```
Omettre la configuration ? NON
Nom de domaine DNS : iris-nice.local
Nom de l'organisation : IRIS Nice
Mot de passe administrateur : LdapAdmin2026!
Confirmer : LdapAdmin2026!
Base de données : MDB
Supprimer BDD si purge ? NON
Déplacer ancienne BDD ? OUI
```

### 5.2 Vérifier l'installation

```bash
systemctl status slapd
# Doit afficher "active (running)"

# Tester connexion LDAP
ldapsearch -x -LLL -b "dc=iris-nice,dc=local"
```

**✅ Résultat attendu : Affiche la base DN**

### 5.3 Créer la structure LDAP

**Créer le fichier `base-structure.ldif` :**
```bash
nano /root/base-structure.ldif
```

**Contenu :**
```ldif
# Unité Organisationnelle : Utilisateurs
dn: ou=people,dc=iris-nice,dc=local
objectClass: organizationalUnit
ou: people

# Unité Organisationnelle : Groupes
dn: ou=groups,dc=iris-nice,dc=local
objectClass: organizationalUnit
ou: groups

# Groupe : Étudiants
dn: cn=etudiants,ou=groups,dc=iris-nice,dc=local
objectClass: groupOfNames
cn: etudiants
member: uid=etudiant1,ou=people,dc=iris-nice,dc=local

# Groupe : Professeurs
dn: cn=professeurs,ou=groups,dc=iris-nice,dc=local
objectClass: groupOfNames
cn: professeurs
member: uid=prof1,ou=people,dc=iris-nice,dc=local

# Groupe : Administrateurs
dn: cn=administrateurs,ou=groups,dc=iris-nice,dc=local
objectClass: groupOfNames
cn: administrateurs
member: uid=admin1,ou=people,dc=iris-nice,dc=local
```

**Importer la structure :**
```bash
ldapadd -x -D "cn=admin,dc=iris-nice,dc=local" -W -f /root/base-structure.ldif
# Mot de passe : LdapAdmin2026!
```

### 5.4 Ajouter le schéma RADIUS dans LDAP

**Télécharger et importer le schéma FreeRADIUS :**
```bash
# Copier le schéma RADIUS (sera installé avec FreeRADIUS)
cp /usr/share/doc/freeradius/schemas/ldap/openldap/freeradius.ldif /root/
ldapadd -Y EXTERNAL -H ldapi:/// -f /root/freeradius.ldif
```

### 5.5 Créer les utilisateurs de test

**Créer le fichier `users-test.ldif` :**
```bash
nano /root/users-test.ldif
```

**Contenu :**
```ldif
# Étudiant SISR
dn: uid=etudiant1,ou=people,dc=iris-nice,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
objectClass: radiusprofile
uid: etudiant1
sn: Dupont
givenName: Jean
cn: Jean Dupont
displayName: Jean Dupont - Étudiant SISR
uidNumber: 10001
gidNumber: 10001
userPassword: {SSHA}SISRpass123!
loginShell: /bin/bash
homeDirectory: /home/etudiant1
mail: jean.dupont@iris-nice.local
radiusReplyItem: Tunnel-Type = VLAN
radiusReplyItem: Tunnel-Medium-Type = IEEE-802
radiusReplyItem: Tunnel-Private-Group-Id = 10

# Étudiant SLAM
dn: uid=etudiant2,ou=people,dc=iris-nice,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
objectClass: radiusprofile
uid: etudiant2
sn: Martin
givenName: Sophie
cn: Sophie Martin
displayName: Sophie Martin - Étudiante SLAM
uidNumber: 10002
gidNumber: 10001
userPassword: {SSHA}SLAMpass123!
loginShell: /bin/bash
homeDirectory: /home/etudiant2
mail: sophie.martin@iris-nice.local
radiusReplyItem: Tunnel-Type = VLAN
radiusReplyItem: Tunnel-Medium-Type = IEEE-802
radiusReplyItem: Tunnel-Private-Group-Id = 10

# Professeur
dn: uid=prof1,ou=people,dc=iris-nice,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
objectClass: radiusprofile
uid: prof1
sn: Leclerc
givenName: Pierre
cn: Pierre Leclerc
displayName: Pierre Leclerc - Professeur
uidNumber: 20001
gidNumber: 20001
userPassword: {SSHA}PROFpass456!
loginShell: /bin/bash
homeDirectory: /home/prof1
mail: pierre.leclerc@iris-nice.local
radiusReplyItem: Tunnel-Type = VLAN
radiusReplyItem: Tunnel-Medium-Type = IEEE-802
radiusReplyItem: Tunnel-Private-Group-Id = 20

# Administrateur
dn: uid=admin1,ou=people,dc=iris-nice,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
objectClass: radiusprofile
uid: admin1
sn: Bernard
givenName: Marie
cn: Marie Bernard
displayName: Marie Bernard - Administratrice
uidNumber: 30001
gidNumber: 30001
userPassword: {SSHA}ADMINpass789!
loginShell: /bin/bash
homeDirectory: /home/admin1
mail: marie.bernard@iris-nice.local
radiusReplyItem: Tunnel-Type = VLAN
radiusReplyItem: Tunnel-Medium-Type = IEEE-802
radiusReplyItem: Tunnel-Private-Group-Id = 30

# Invité
dn: uid=guest1,ou=people,dc=iris-nice,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
objectClass: radiusprofile
uid: guest1
sn: Visiteur
givenName: Test
cn: Test Visiteur
displayName: Test Visiteur - Invité
uidNumber: 40001
gidNumber: 40001
userPassword: {SSHA}GUESTpass000!
loginShell: /bin/bash
homeDirectory: /home/guest1
mail: guest@iris-nice.local
radiusReplyItem: Tunnel-Type = VLAN
radiusReplyItem: Tunnel-Medium-Type = IEEE-802
radiusReplyItem: Tunnel-Private-Group-Id = 40
```

**Importer les utilisateurs :**
```bash
ldapadd -x -D "cn=admin,dc=iris-nice,dc=local" -W -f /root/users-test.ldif
# Mot de passe : LdapAdmin2026!
```

### 5.6 Vérifier les utilisateurs créés

```bash
# Lister tous les utilisateurs
ldapsearch -x -LLL -b "ou=people,dc=iris-nice,dc=local" "(uid=*)" uid cn displayName

# Vérifier un utilisateur spécifique
ldapsearch -x -LLL -b "ou=people,dc=iris-nice,dc=local" "(uid=etudiant1)"
```

**✅ Résultat attendu : Affiche les utilisateurs créés**

---

## 6. INSTALLATION KEA DHCP SERVER

### 6.1 Installer Kea DHCP

```bash
apt install kea-dhcp4-server kea-ctrl-agent -y
```

### 6.2 Configurer Kea DHCP

**Éditer `/etc/kea/kea-dhcp4.conf` :**
```bash
nano /etc/kea/kea-dhcp4.conf
```

**Effacer tout et remplacer par :**
```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": ["enp0s8"]
    },
    
    "valid-lifetime": 600,
    "max-valid-lifetime": 7200,
    
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    
    "subnet4": [
      {
        "subnet": "192.168.10.0/24",
        "pools": [
          { "pool": "192.168.10.100 - 192.168.10.200" }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.10.1"
          },
          {
            "name": "domain-name-servers",
            "data": "8.8.8.8, 1.1.1.1"
          },
          {
            "name": "domain-name",
            "data": "iris-nice.local"
          }
        ],
        "comment": "VLAN 10 - ETUDIANTS (SISR + SLAM)"
      },
      
      {
        "subnet": "192.168.20.0/24",
        "pools": [
          { "pool": "192.168.20.100 - 192.168.20.150" }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.20.1"
          },
          {
            "name": "domain-name-servers",
            "data": "8.8.8.8, 1.1.1.1"
          },
          {
            "name": "domain-name",
            "data": "iris-nice.local"
          }
        ],
        "comment": "VLAN 20 - PROFS"
      },
      
      {
        "subnet": "192.168.30.0/24",
        "pools": [
          { "pool": "192.168.30.50 - 192.168.30.100" }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.30.1"
          },
          {
            "name": "domain-name-servers",
            "data": "8.8.8.8, 1.1.1.1"
          },
          {
            "name": "domain-name",
            "data": "iris-nice.local"
          }
        ],
        "comment": "VLAN 30 - ADMINS"
      },
      
      {
        "subnet": "192.168.40.0/24",
        "pools": [
          { "pool": "192.168.40.100 - 192.168.40.200" }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.40.1"
          },
          {
            "name": "domain-name-servers",
            "data": "8.8.8.8"
          }
        ],
        "comment": "VLAN 40 - GUESTS (Wi-Fi invités)"
      },
      
      {
        "subnet": "192.168.99.0/24",
        "comment": "VLAN 99 - MANAGEMENT (IPs statiques uniquement, pas de pool)"
      }
    ],
    
    "loggers": [
      {
        "name": "kea-dhcp4",
        "output_options": [
          {
            "output": "/var/log/kea/kea-dhcp4.log",
            "maxsize": 10485760,
            "maxver": 8
          }
        ],
        "severity": "INFO",
        "debuglevel": 0
      }
    ]
  }
}
```

### 6.3 Vérifier la syntaxe

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

**✅ Doit afficher : "Configuration seems sane"**

### 6.4 Démarrer Kea DHCP

```bash
systemctl restart kea-dhcp4-server
systemctl enable kea-dhcp4-server
systemctl status kea-dhcp4-server
```

**✅ Doit afficher "active (running)"**

### 6.5 Surveiller les logs

```bash
mkdir -p /var/log/kea
tail -f /var/log/kea/kea-dhcp4.log
```

---

## 7. INSTALLATION FREERADIUS + INTÉGRATION LDAP

### 7.1 Installer FreeRADIUS

```bash
apt install freeradius freeradius-utils freeradius-ldap -y
```

### 7.2 Configurer le module LDAP

**Éditer `/etc/freeradius/3.0/mods-available/ldap` :**
```bash
nano /etc/freeradius/3.0/mods-available/ldap
```

**Remplacer le contenu par :**
```conf
ldap {
    server = "localhost"
    port = 389
    identity = "cn=admin,dc=iris-nice,dc=local"
    password = LdapAdmin2026!
    
    base_dn = "dc=iris-nice,dc=local"
    
    user {
        base_dn = "ou=people,${..base_dn}"
        filter = "(uid=%{%{Stripped-User-Name}:-%{User-Name}})"
        scope = "sub"
    }
    
    group {
        base_dn = "ou=groups,${..base_dn}"
        filter = "(objectClass=groupOfNames)"
        membership_attribute = "member"
        membership_filter = "(member=%{control:Ldap-UserDn})"
    }
    
    profile_attribute = "radiusProfileDn"
    
    options {
        chase_referrals = yes
        rebind = yes
        res_timeout = 10
        srv_timelimit = 3
        net_timeout = 1
        idle = 60
        probes = 3
        interval = 3
        ldap_debug = 0x0000
    }
    
    tls {
        start_tls = no
    }
    
    pool {
        start = ${thread[pool].start_servers}
        min = ${thread[pool].min_spare_servers}
        max = ${thread[pool].max_servers}
        spare = ${thread[pool].max_spare_servers}
        uses = 0
        retry_delay = 30
        lifetime = 0
        idle_timeout = 60
    }
}
```

**Activer le module LDAP :**
```bash
ln -s /etc/freeradius/3.0/mods-available/ldap /etc/freeradius/3.0/mods-enabled/
```

### 7.3 Configurer les clients RADIUS

**Éditer `/etc/freeradius/3.0/clients.conf` :**
```bash
nano /etc/freeradius/3.0/clients.conf
```

**Ajouter à la fin :**
```conf
# ========================================
# CLIENTS RADIUS - IRIS NICE
# ========================================

# Switch Cisco 2960-S
client switch-iris {
    ipaddr = 192.168.99.10
    secret = RadiusSecret2026!
    require_message_authenticator = no
    nas_type = cisco
}

# Routeur Cisco 1941W
client routeur-iris {
    ipaddr = 192.168.99.20
    secret = RadiusSecret2026!
    require_message_authenticator = no
    nas_type = cisco
}

# AP Cisco C9105AXI-E (EWC)
client ap-ewc {
    ipaddr = 192.168.99.30
    secret = RadiusSecret2026!
    require_message_authenticator = no
    nas_type = cisco
}

# Localhost (pour tests locaux)
client localhost {
    ipaddr = 127.0.0.1
    secret = testing123
    require_message_authenticator = no
    nas_type = other
}
```

### 7.4 Configurer l'authentification via LDAP

**Éditer `/etc/freeradius/3.0/sites-available/default` :**
```bash
nano /etc/freeradius/3.0/sites-available/default
```

**Dans la section `authorize {}`, ajouter `ldap` après `files` :**
```conf
authorize {
    filter_username
    preprocess
    chap
    mschap
    digest
    suffix
    eap {
        ok = return
    }
    files
    ldap    # ← AJOUTER CETTE LIGNE
    expiration
    logintime
    pap
}
```

**Dans la section `authenticate {}`, ajouter `Auth-Type LDAP` :**
```conf
authenticate {
    Auth-Type PAP {
        pap
    }
    Auth-Type CHAP {
        chap
    }
    Auth-Type MS-CHAP {
        mschap
    }
    Auth-Type LDAP {    # ← AJOUTER CES LIGNES
        ldap
    }
    digest
    eap
}
```

### 7.5 Démarrer FreeRADIUS

```bash
systemctl restart freeradius
systemctl enable freeradius
systemctl status freeradius
```

**✅ Doit afficher "active (running)"**

### 7.6 Tester l'authentification LDAP

**Test avec radtest :**
```bash
radtest etudiant1 SISRpass123! localhost 0 testing123
```

**✅ Résultat attendu :**
```
Sent Access-Request Id 123
Received Access-Accept Id 123
    Tunnel-Type:0 = VLAN
    Tunnel-Medium-Type:0 = IEEE-802
    Tunnel-Private-Group-Id:0 = "10"
```

**Tester tous les utilisateurs :**
```bash
radtest etudiant1 SISRpass123! localhost 0 testing123
radtest etudiant2 SLAMpass123! localhost 0 testing123
radtest prof1 PROFpass456! localhost 0 testing123
radtest admin1 ADMINpass789! localhost 0 testing123
radtest guest1 GUESTpass000! localhost 0 testing123
```

**✅ Tous doivent renvoyer `Access-Accept` avec le VLAN approprié**

## 8. CONFIGURATION SWITCH CISCO

### 8.1 Vérifier le port où ton PC est branché

**Console du switch :**
```cisco
enable
show interfaces status
```

**Identifier le port actif** (celui où ton PC est branché)  
Exemple : `Fa0/10` ou `Gi0/2`

### 8.2 Configurer le port en access VLAN 99

**Remplace `FastEthernet0/10` par TON port :**

```cisco
enable
configure terminal

interface FastEthernet0/10
 description PC-VM-SERVEUR-DEBIAN
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
 no shutdown

end
write memory
```

### 8.3 Vérifier la configuration

```cisco
show vlan brief
show interfaces FastEthernet0/10 switchport
```

**✅ Le port doit être dans VLAN 99**

### 8.4 Configurer AAA et RADIUS sur le switch

**⚠️ Si tu veux tester 802.1X plus tard :**

```cisco
enable
configure terminal

! Activer AAA
aaa new-model

! Définir serveur RADIUS
radius server IRIS-RADIUS
 address ipv4 192.168.99.21 auth-port 1812 acct-port 1813
 key RadiusSecret2026!

! Groupe RADIUS
aaa group server radius IRIS-RADIUS-GROUP
 server name IRIS-RADIUS

! Authentification 802.1X
aaa authentication dot1x default group IRIS-RADIUS-GROUP

! Activer 802.1X globalement
dot1x system-auth-control

end
write memory
```

---

## 9. CONFIGURATION ROUTEUR CISCO

### 9.1 Configurer DHCP Relay

**⚠️ CRITIQUE** : Le routeur doit relayer les requêtes DHCP des VLANs vers le serveur (VLAN 99).

**Console routeur :**

```cisco
enable
configure terminal

! Sur CHAQUE sous-interface VLAN, ajouter ip helper-address

interface GigabitEthernet0/0.10
 ip helper-address 192.168.99.21

interface GigabitEthernet0/0.20
 ip helper-address 192.168.99.21

interface GigabitEthernet0/0.30
 ip helper-address 192.168.99.21

interface GigabitEthernet0/0.40
 ip helper-address 192.168.99.21

end
write memory
```

**Vérifier :**
```cisco
show running-config interface Gi0/0.10
# Doit contenir : ip helper-address 192.168.99.21
```

---

## 10. TESTS DE VALIDATION

### 10.1 Test connectivité VM → Équipements

**Sur la VM Debian :**
```bash
ping 192.168.99.1   # Routeur passerelle → OK
ping 192.168.99.10  # Switch → OK
ping 192.168.99.20  # Routeur management → OK
ping 8.8.8.8        # Internet (via enp0s3 NAT) → OK
```

**✅ Si tous OK → Réseau fonctionnel**

---

### 10.2 Test LDAP Server

**Vérifier le service :**
```bash
systemctl status slapd
# Doit afficher : active (running)
```

**Lister tous les utilisateurs LDAP :**
```bash
ldapsearch -x -LLL -b "ou=people,dc=iris-nice,dc=local" "(uid=*)" uid cn displayName radiusReplyItem
```

**✅ Résultat attendu : Affiche etudiant1, etudiant2, prof1, admin1, guest1**

**📸 CAPTURE D'ÉCRAN #1 :** Résultat `ldapsearch` montrant les utilisateurs

---

### 10.3 Test Kea DHCP Server actif

**Sur la VM :**
```bash
systemctl status kea-dhcp4-server
# Doit afficher : active (running)

journalctl -xeu kea-dhcp4-server
# Vérifier qu'il n'y a pas d'erreurs
```

**Surveiller les requêtes en temps réel :**
```bash
tail -f /var/log/kea/kea-dhcp4.log
```

**💡 Note :** Les requêtes DHCP n'apparaîtront que quand un client (PC, poste étudiant) fera `ipconfig /renew` dans un VLAN.

---

### 10.4 Test FreeRADIUS + LDAP local

**Sur la VM :**
```bash
# Tester chaque utilisateur LDAP
radtest etudiant1 SISRpass123! localhost 0 testing123
radtest etudiant2 SLAMpass123! localhost 0 testing123
radtest prof1 PROFpass456! localhost 0 testing123
radtest admin1 ADMINpass789! localhost 0 testing123
radtest guest1 GUESTpass000! localhost 0 testing123
```

**✅ Chaque test doit renvoyer "Access-Accept" avec attributs VLAN :**
```
Sent Access-Request Id 123
Received Access-Accept Id 123
    Tunnel-Type:0 = VLAN
    Tunnel-Medium-Type:0 = IEEE-802
    Tunnel-Private-Group-Id:0 = "10"  (ou 20, 30, 40 selon l'utilisateur)
```

**📸 CAPTURE D'ÉCRAN #2 :** Tests `radtest` réussis avec attributs VLAN

---

### 10.5 Test RADIUS depuis le switch

**Console du switch :**
```cisco
test aaa group IRIS-RADIUS-GROUP etudiant1 SISRpass123! legacy
```

**✅ Résultat attendu :**
```
User successfully authenticated
```

**📸 CAPTURE D'ÉCRAN #3 :** Test AAA depuis switch OK

---

### 10.6 Test DHCP avec un client physique

**⚠️ Important :** Ce test nécessite un PC client branché sur un port du switch configuré en VLAN 10/20/30 ou 40.

**Sur le PC client Windows :**
```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

**✅ Résultat attendu :**
```
Adresse IPv4 : 192.168.10.100 (selon le VLAN)
Serveur DHCP : 192.168.99.21
Passerelle : 192.168.10.1
```

**Sur la VM serveur, surveiller les logs :**
```bash
tail -f /var/log/kea/kea-dhcp4.log
```

**Tu dois voir :**
```
DHCP4_LEASE_ALLOC lease 192.168.10.100 has been allocated
```

**📸 CAPTURE D'ÉCRAN #4 :** `ipconfig /all` du client montrant IP DHCP  
**📸 CAPTURE D'ÉCRAN #5 :** Logs Kea DHCP sur serveur

---

### 10.7 Test authentification LDAP depuis FreeRADIUS

**Vérifier que FreeRADIUS interroge bien LDAP :**
```bash
# Mode debug FreeRADIUS
freeradius -X
```

**Dans un autre terminal, lancer un test :**
```bash
radtest etudiant1 SISRpass123! localhost 0 testing123
```

**Dans le terminal debug, tu dois voir :**
```
(0)   ldap: Performing search in 'ou=people,dc=iris-nice,dc=local'
(0)   ldap: Waiting for search result...
(0)   ldap: User object found at DN "uid=etudiant1,ou=people,dc=iris-nice,dc=local"
(0)   [ldap] = ok
```

**✅ Confirme que FreeRADIUS communique avec OpenLDAP**

**`Ctrl+C` pour arrêter le mode debug**

---

### 10.8 Vérifier les services démarrent au boot

**Sur la VM :**
```bash
systemctl is-enabled slapd
systemctl is-enabled kea-dhcp4-server
systemctl is-enabled freeradius
# Les trois doivent renvoyer "enabled"
```

---

## 11. TROUBLESHOOTING

### 11.1 VM ne ping pas le routeur

**Diagnostic :**
```bash
ip addr        # Vérifier IP 192.168.99.21 sur enp0s8
ip route       # Vérifier passerelle 192.168.99.1
ping 192.168.99.1
```

**Solutions :**
1. **Vérifier mode Bridge VirtualBox :**
   - VM Settings → Réseau → **Adaptateur 2** = Accès par pont
   - Nom = **Ta carte Ethernet physique**

2. **Vérifier port switch :**
   ```cisco
   show vlan brief
   # Le port où ton PC est branché doit être VLAN 99
   ```

3. **Vérifier câble Ethernet :** Ton PC est-il bien branché au switch ?

---

### 11.2 OpenLDAP ne démarre pas

**Diagnostic :**
```bash
systemctl status slapd
journalctl -xeu slapd
```

**Erreurs courantes :**

**Erreur : "Failed to start slapd"**
```bash
# Reconfigurer slapd
dpkg-reconfigure slapd
```

**Tester connexion LDAP :**
```bash
ldapsearch -x -LLL -b "dc=iris-nice,dc=local"
```

---

### 11.3 Kea DHCP Server ne démarre pas

**Diagnostic :**
```bash
systemctl status kea-dhcp4-server
journalctl -xeu kea-dhcp4-server
```

**Erreurs courantes :**

**Erreur : "Configuration error"**
```bash
# Valider la syntaxe JSON
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

**Erreur : Interface enp0s8 non trouvée**
```bash
ip link show
# Vérifier que enp0s8 existe et est UP
```

---

### 11.4 FreeRADIUS Access-Reject ou LDAP error

**Diagnostic : Mode debug FreeRADIUS**
```bash
systemctl stop freeradius
freeradius -X
# Observer les logs détaillés en temps réel
```

**Tester dans un autre terminal :**
```bash
radtest etudiant1 SISRpass123! localhost 0 testing123
```

**Erreurs courantes :**

**"Unknown client"** → Le client n'est pas dans `clients.conf`
```bash
nano /etc/freeradius/3.0/clients.conf
# Vérifier que l'IP du switch/routeur est déclarée
```

**"LDAP bind failed"** → Problème authentification LDAP
```bash
nano /etc/freeradius/3.0/mods-available/ldap
# Vérifier identity/password correspond à l'admin LDAP
# identity = "cn=admin,dc=iris-nice,dc=local"
# password = LdapAdmin2026!
```

**"User not found in LDAP"** → Utilisateur inexistant dans OpenLDAP
```bash
ldapsearch -x -LLL -b "ou=people,dc=iris-nice,dc=local" "(uid=etudiant1)"
# Doit renvoyer l'entrée utilisateur
```

**"Shared secret is incorrect"** → Secret RADIUS différent
- Fichier `/etc/freeradius/3.0/clients.conf` : `secret = RadiusSecret2026!`
- Config switch : `key RadiusSecret2026!`
- **Doivent être IDENTIQUES (case-sensitive)**

**"Module ldap returned invalid code"** → Module LDAP non activé
```bash
ls -la /etc/freeradius/3.0/mods-enabled/ldap
# Doit être un lien symbolique vers mods-available/ldap
# Si absent :
ln -s /etc/freeradius/3.0/mods-available/ldap /etc/freeradius/3.0/mods-enabled/
systemctl restart freeradius
```

---

### 11.5 Aucune requête DHCP n'arrive au serveur

**Vérifier DHCP Relay sur le routeur :**
```cisco
show running-config interface Gi0/0.10
# Doit contenir : ip helper-address 192.168.99.21
```

**Si absent, ajouter :**
```cisco
configure terminal
interface GigabitEthernet0/0.10
 ip helper-address 192.168.99.21
end
write memory
```

**Vérifier que le client est dans le bon VLAN :**
```cisco
show vlan brief
show interfaces FastEthernet0/X switchport
```

---

### 11.6 Attributs VLAN non renvoyés par FreeRADIUS

**Diagnostic :**
```bash
radtest etudiant1 SISRpass123! localhost 0 testing123
# Si Access-Accept mais sans Tunnel-Private-Group-Id
```

**Vérifier attributs LDAP :**
```bash
ldapsearch -x -LLL -b "ou=people,dc=iris-nice,dc=local" "(uid=etudiant1)" radiusReplyItem
```

**✅ Doit afficher :**
```
radiusReplyItem: Tunnel-Type = VLAN
radiusReplyItem: Tunnel-Medium-Type = IEEE-802
radiusReplyItem: Tunnel-Private-Group-Id = 10
```

**Si absent, réimporter users-test.ldif avec attributs RADIUS**

---

## 12. ANNEXE : COMMANDES VÉRIFICATION RAPIDE

### Sur la VM Debian

```bash
# Réseau
ip addr
ip route
ping 192.168.99.1
ping 8.8.8.8

# Services
systemctl status slapd
systemctl status kea-dhcp4-server
systemctl status freeradius

# Logs
tail -f /var/log/kea/kea-dhcp4.log
journalctl -xeu slapd
journalctl -xeu freeradius

# Tests LDAP
ldapsearch -x -LLL -b "ou=people,dc=iris-nice,dc=local" "(uid=*)" uid cn

# Tests RADIUS
# Tests RADIUS
radtest etudiant1 SISRpass123! localhost 0 testing123
radtest prof1 PROFpass456! localhost 0 testing123
```

### Sur le Switch Cisco

```cisco
show vlan brief
show interfaces status
show interfaces trunk
show ip dhcp snooping
test aaa group IRIS-RADIUS-GROUP etudiant1 SISRpass123! legacy
```

### Sur le Routeur Cisco

```cisco
show ip interface brief
show ip route
show running-config | include helper-address
```

---

## 13. CHECKLIST FINALE

**Avant de déclarer le serveur fonctionnel :**

- [ ] VM Debian créée avec VirtualBox
- [ ] 2 interfaces réseau configurées (NAT + Bridge)
- [ ] IP statique 192.168.99.21 configurée sur enp0s8
- [ ] VM ping le routeur (192.168.99.1)
- [ ] VM a accès Internet via enp0s3 (NAT)
- [ ] OpenLDAP installé et structure créée (ou=people, ou=groups)
- [ ] Utilisateurs LDAP créés (etudiant1, etudiant2, prof1, admin1, guest1)
- [ ] Attributs RADIUS configurés dans LDAP (Tunnel-Private-Group-Id)
- [ ] Kea DHCP Server installé et configuré pour tous les VLANs
- [ ] FreeRADIUS installé avec module LDAP activé
- [ ] FreeRADIUS authentification LDAP testée et fonctionnelle
- [ ] Tests `radtest` locaux réussis avec attributs VLAN
- [ ] Switch configuré (port VLAN 99 + AAA/RADIUS)
- [ ] Routeur configuré (DHCP relay sur toutes les interfaces VLAN)
- [ ] Test RADIUS depuis switch réussi
- [ ] Test DHCP avec client physique réussi
- [ ] Services démarrent au boot (slapd, kea-dhcp4-server, freeradius)

---

## 14. PROCHAINES ÉTAPES (PRODUCTION)

Une fois les tests validés sur la VM, tu pourras :

1. **Déployer sur serveur physique** ou VM de production
2. **Configurer 802.1X sur tous les ports switch** pour authentification dynamique
3. **Intégrer le Wi-Fi EWC** avec RADIUS pour attribution VLAN automatique
4. **Ajouter LDAPS** (LDAP over SSL) pour sécuriser les échanges
5. **Implémenter gestion centralisée des utilisateurs** via interface web (phpLDAPadmin)
6. **Configurer monitoring** (Nagios, Zabbix) pour surveiller les services
7. **Mettre en place sauvegarde automatique** de la base LDAP
8. **Documenter procédures d'exploitation** (ajout utilisateur, dépannage)

---

**🎉 FIN DU GUIDE - Bon courage pour RP-01 !**
- [ ] VM ping le switch (192.168.99.10)
- [ ] DHCP Server installé et actif (`systemctl status`)
- [ ] FreeRADIUS installé et actif (`systemctl status`)
- [ ] Tests RADIUS locaux OK (`radtest` Access-Accept)
- [ ] Test RADIUS depuis switch OK (`test aaa group`)
- [ ] DHCP Relay configuré sur routeur (`ip helper-address`)
- [ ] Port PC configuré en VLAN 99 sur switch
- [ ] Test DHCP avec client physique OK (optionnel)
- [ ] Captures d'écran PV de recette sauvegardées

---

## CONCLUSION

**✅ Ce guide te permet de tester les services DHCP + RADIUS en environnement réel.**

**Points validés :**
- ✅ Serveur DHCP centralisé multi-VLAN (avec relay)
- ✅ Serveur RADIUS/802.1X (authentification nominative)
- ✅ Intégration avec équipements Cisco physiques
- ✅ Configuration IP statique VLAN 99 (Management)

**Prochaines étapes :**
1. Tester avec plusieurs clients dans différents VLANs
2. Configurer 802.1X sur ports access du switch
3. Tester authentification Wi-Fi avec WPA3-Enterprise
4. Documenter dans le PV de recette avec captures

**Avantages de cette approche :**
- 🔄 **Reproductible** : VM sauvegardable, redéployable
- 💰 **Économique** : Pas besoin de serveur physique pour tests
- 🧪 **Isolé** : Tests sans risque sur infra prod
- 📚 **Pédagogique** : Compréhension complète DHCP relay + RADIUS

**Sources méthodologiques :**
- RFC 2131 (DHCP), RFC 2865 (RADIUS)
- Cisco IOS Configuration Guides (DHCP relay, AAA, 802.1X)
- FreeRADIUS Documentation officielle
- ITIL Service Transition (tests avant mise en prod)

---

**Rédigé par :** Rémi BEARS  
**Pour :** RP-01 Infrastructure École IRIS Nice  
**Date :** Janvier 2026  
**Version :** 3.0 (OpenLDAP + Kea DHCP + FreeRADIUS)
