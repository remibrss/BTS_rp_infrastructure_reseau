# PROCEDURE INSTALLATION FREERADIUS
## Authentification 802.1X / WPA3-Enterprise

---

**Projet** : Infrastructure Reseau IRIS Nice  
**Date** : Mars 2026  
**Auteur** : Remi BEARS - BTS SIO SISR  

---

## 1. CONTEXTE

### 1.1 Objectif

Deployer un serveur RADIUS pour l'authentification 802.1X du Wi-Fi :
- SSID **IRIS-SECURE** : WPA3-Enterprise avec attribution VLAN dynamique
- Authentification nominative par utilisateur (login/password)
- Tracabilite des connexions

### 1.2 Architecture

```
Client Wi-Fi ──> AP C9105AXI-E ──> EWC ──> FreeRADIUS
                                           │
                                    Base utilisateurs
                                    (fichier users)
```

### 1.3 Serveur RADIUS

| Parametre | Valeur |
|-----------|--------|
| IP | 192.168.99.21 |
| VLAN | 99 (MANAGEMENT) |
| OS | Debian 12 / Ubuntu Server 22.04 LTS |
| Logiciel | FreeRADIUS 3.x |
| Ports | UDP 1812 (auth), UDP 1813 (accounting) |

---

## 2. INSTALLATION

### 2.1 Installation des paquets

```bash
# Mise a jour systeme
sudo apt update && sudo apt upgrade -y

# Installation FreeRADIUS
sudo apt install freeradius freeradius-utils -y

# Verification version
freeradius -v
```

### 2.2 Structure des fichiers

```
/etc/freeradius/3.0/
├── radiusd.conf          # Config principale
├── clients.conf          # Clients NAS (bornes Wi-Fi)
├── users                 # Base utilisateurs (fichier flat)
├── mods-available/       # Modules disponibles
├── mods-enabled/         # Modules actives
├── sites-available/      # Sites disponibles
└── sites-enabled/        # Sites actifs
```

---

## 3. CONFIGURATION

### 3.1 Fichier clients.conf (NAS)

**Fichier** : `/etc/freeradius/3.0/clients.conf`

```
#==============================================================================
# CLIENTS RADIUS - IRIS NICE
# Ce fichier declare les equipements autorises a interroger le RADIUS
#==============================================================================

# Client par defaut (localhost pour tests)
client localhost {
    ipaddr = 127.0.0.1
    secret = testing123
    require_message_authenticator = no
}

#------------------------------------------------------------------------------
# EWC - Embedded Wireless Controller (AP #1)
#------------------------------------------------------------------------------
client ewc-iris {
    ipaddr = 192.168.99.30
    secret = IrisRadius2026!Secret
    shortname = EWC-IRIS-NICE
    nastype = cisco
    require_message_authenticator = no
}

#------------------------------------------------------------------------------
# AP #2 Lightweight (si interroge directement le RADIUS)
#------------------------------------------------------------------------------
client ap2-iris {
    ipaddr = 192.168.99.31
    secret = IrisRadius2026!Secret
    shortname = AP2-IRIS
    nastype = cisco
    require_message_authenticator = no
}

#------------------------------------------------------------------------------
# Switch 2960-S (pour 802.1X filaire futur)
#------------------------------------------------------------------------------
client switch-iris {
    ipaddr = 192.168.99.10
    secret = IrisRadius2026!Secret
    shortname = SW-IRIS-CORE
    nastype = cisco
    require_message_authenticator = no
}

#==============================================================================
# FIN CLIENTS
#==============================================================================
```

### 3.2 Fichier users (Base utilisateurs)

**Fichier** : `/etc/freeradius/3.0/users`

```
#==============================================================================
# BASE UTILISATEURS FREERADIUS - IRIS NICE
# Format : username  Cleartext-Password := "password"
#          Attributs RADIUS de reponse (VLAN, etc.)
#==============================================================================

#------------------------------------------------------------------------------
# ETUDIANTS - VLAN 10
#------------------------------------------------------------------------------
# Format : prenom.nom@etudiant.iris-nice.local

remi.bears@etudiant.iris-nice.local Cleartext-Password := "Etudiant2026!"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "10"

lucas.martin@etudiant.iris-nice.local Cleartext-Password := "Etudiant2026!"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "10"

emma.durand@etudiant.iris-nice.local Cleartext-Password := "Etudiant2026!"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "10"

# Ajouter les autres etudiants selon le meme format...

#------------------------------------------------------------------------------
# PROFESSEURS - VLAN 20
#------------------------------------------------------------------------------
# Format : prenom.nom@prof.iris-nice.local

yan.prof@prof.iris-nice.local Cleartext-Password := "Prof2026!Secure"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "20"

marie.enseignante@prof.iris-nice.local Cleartext-Password := "Prof2026!Secure"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "20"

#------------------------------------------------------------------------------
# ADMINISTRATION - VLAN 30
#------------------------------------------------------------------------------
# Format : prenom.nom@admin.iris-nice.local

sophie.secretariat@admin.iris-nice.local Cleartext-Password := "Admin2026!Secure"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "30"

direction@admin.iris-nice.local Cleartext-Password := "Admin2026!Secure"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "30"

#------------------------------------------------------------------------------
# COMPTE DE TEST (a supprimer en production)
#------------------------------------------------------------------------------
testuser Cleartext-Password := "testpass"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "10"

#==============================================================================
# FIN BASE UTILISATEURS
#==============================================================================
```

### 3.3 Configuration EAP (certificats)

**Fichier** : `/etc/freeradius/3.0/mods-available/eap`

Modifier la section `tls-config tls-common` :

```
tls-config tls-common {
    private_key_password = whatever
    private_key_file = /etc/freeradius/3.0/certs/server.key
    certificate_file = /etc/freeradius/3.0/certs/server.pem
    ca_file = /etc/freeradius/3.0/certs/ca.pem
    
    # Pour production, generer vos propres certificats
    # Pour test, les certificats par defaut fonctionnent
    
    dh_file = ${certdir}/dh
    ca_path = ${cadir}
    cipher_list = "DEFAULT"
    cipher_server_preference = no
    
    tls_min_version = "1.2"
    tls_max_version = "1.3"
    
    ecdh_curve = "prime256v1"
}
```

### 3.4 Generation des certificats (test)

```bash
cd /etc/freeradius/3.0/certs/

# Generer CA et certificat serveur (pour tests)
sudo make

# Ou generer manuellement :
# CA
sudo openssl genrsa -out ca.key 2048
sudo openssl req -new -x509 -days 3650 -key ca.key -out ca.pem \
    -subj "/C=FR/ST=PACA/L=Nice/O=IRIS/CN=IRIS-CA"

# Serveur
sudo openssl genrsa -out server.key 2048
sudo openssl req -new -key server.key -out server.csr \
    -subj "/C=FR/ST=PACA/L=Nice/O=IRIS/CN=radius.iris-nice.local"
sudo openssl x509 -req -days 365 -in server.csr -CA ca.pem -CAkey ca.key \
    -CAcreateserial -out server.pem

# Permissions
sudo chown freerad:freerad /etc/freeradius/3.0/certs/*
sudo chmod 640 /etc/freeradius/3.0/certs/*.key
```

---

## 4. DEMARRAGE ET TESTS

### 4.1 Test en mode debug

```bash
# Arreter le service
sudo systemctl stop freeradius

# Lancer en mode debug (voir les requetes en temps reel)
sudo freeradius -X

# Dans un autre terminal, tester l'authentification
radtest testuser testpass localhost 0 testing123
```

**Resultat attendu** :
```
Sent Access-Request Id 123 ...
Received Access-Accept Id 123 ...
```

### 4.2 Test avec attributs VLAN

```bash
radtest remi.bears@etudiant.iris-nice.local Etudiant2026! localhost 0 testing123
```

**Verifier dans la reponse** :
```
Tunnel-Type = VLAN
Tunnel-Medium-Type = IEEE-802
Tunnel-Private-Group-ID = "10"
```

### 4.3 Demarrage en production

```bash
# Demarrer le service
sudo systemctl start freeradius
sudo systemctl enable freeradius

# Verifier le statut
sudo systemctl status freeradius

# Voir les logs
sudo tail -f /var/log/freeradius/radius.log
```

---

## 5. CONFIGURATION EWC (COTE WI-FI)

### 5.1 Parametres RADIUS sur EWC

Dans l'interface web EWC (https://192.168.99.30) :

**Navigation** : Configuration > Security > AAA > Servers/Groups > RADIUS

| Parametre | Valeur |
|-----------|--------|
| Server Name | RADIUS-IRIS |
| Server Address | 192.168.99.21 |
| Auth Port | 1812 |
| Acct Port | 1813 |
| Shared Secret | IrisRadius2026!Secret |
| Key Wrap | Disabled |
| CoA Port | 3799 |

### 5.2 Profil WLAN avec RADIUS

**Navigation** : Configuration > Tags & Profiles > WLANs > IRIS-SECURE

| Parametre | Valeur |
|-----------|--------|
| SSID | IRIS-SECURE |
| Security | WPA3 |
| Auth Key Mgmt | 802.1X |
| AAA Override | Enabled |
| AAA Server | RADIUS-IRIS |

**Important** : Activer "AAA Override" pour que le VLAN retourne par RADIUS soit applique.

---

## 6. FLUX D'AUTHENTIFICATION

```
1. Client se connecte au SSID IRIS-SECURE
2. AP envoie EAP-Request/Identity
3. Client repond avec son identite (ex: remi.bears@etudiant.iris-nice.local)
4. AP transmet au RADIUS via EAP over RADIUS
5. RADIUS verifie credentials dans fichier users
6. Si OK : Access-Accept + attributs VLAN (Tunnel-Private-Group-ID = 10)
7. AP place le client dans le VLAN 10
8. Client obtient IP via DHCP (192.168.10.x)
```

---

## 7. MAINTENANCE

### 7.1 Ajouter un utilisateur

```bash
sudo nano /etc/freeradius/3.0/users

# Ajouter la ligne :
nouveau.user@etudiant.iris-nice.local Cleartext-Password := "MotDePasse123!"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-ID = "10"

# Recharger la config (sans redemarrer)
sudo systemctl reload freeradius
```

### 7.2 Supprimer un utilisateur

```bash
sudo nano /etc/freeradius/3.0/users
# Supprimer ou commenter les lignes de l'utilisateur

sudo systemctl reload freeradius
```

### 7.3 Voir les logs d'authentification

```bash
# Logs temps reel
sudo tail -f /var/log/freeradius/radius.log

# Rechercher un utilisateur specifique
sudo grep "remi.bears" /var/log/freeradius/radius.log
```

---

## 8. TROUBLESHOOTING

| Probleme | Cause probable | Solution |
|----------|----------------|----------|
| Access-Reject | Mauvais password | Verifier fichier users |
| Timeout RADIUS | Firewall ou IP incorrecte | Verifier ports UDP 1812/1813 |
| Pas de VLAN assigne | AAA Override desactive | Activer sur EWC |
| Certificat non approuve | Certificat auto-signe | Deployer CA sur clients |

### 8.1 Debug avance

```bash
# Mode debug complet
sudo freeradius -X

# Tester depuis le serveur
radtest user password localhost 0 testing123

# Tester depuis l'EWC (si disponible)
# Sur EWC CLI :
test aaa radius server RADIUS-IRIS username testuser password testpass
```

---

## 9. SECURITE

### 9.1 Bonnes pratiques

- **Shared secret** : Minimum 16 caracteres, complexe
- **Mots de passe utilisateurs** : Politique de complexite
- **Certificats** : Renouveler avant expiration (alerting)
- **Logs** : Rotation et archivage (logrotate)
- **Firewall** : Limiter acces UDP 1812/1813 aux NAS declares

### 9.2 Firewall local (ufw)

```bash
sudo ufw allow from 192.168.99.0/24 to any port 1812 proto udp
sudo ufw allow from 192.168.99.0/24 to any port 1813 proto udp
sudo ufw enable
```

---

## 10. SOURCES ET REFERENCES

| Document | Reference |
|----------|-----------|
| FreeRADIUS Documentation | https://freeradius.org/documentation/ |
| RFC 2865 | Remote Authentication Dial In User Service (RADIUS) |
| RFC 3748 | Extensible Authentication Protocol (EAP) |
| IEEE 802.1X | Port-Based Network Access Control |
| Cisco EWC Guide | Configuration Guide for Embedded Wireless Controller |

---

**Document cree le** : Mars 2026  
**Version** : 1.0
