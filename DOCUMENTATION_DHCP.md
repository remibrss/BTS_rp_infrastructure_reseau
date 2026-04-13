# DOCUMENTATION DHCP PAR VLAN
## Infrastructure Reseau IRIS Nice

---

**Projet** : Infrastructure Reseau Securisee  
**Date** : Mars 2026  
**Auteur** : Remi BEARS - BTS SIO SISR  

---

## 1. ARCHITECTURE DHCP

### 1.1 Choix technique

**Solution retenue** : Serveur DHCP centralise sur VM Linux (isc-dhcp-server)

**Justification** :
- Gestion centralisee de tous les pools VLAN
- Logs centralises pour audit
- Integration avec RADIUS pour attribution VLAN dynamique
- Maintenance simplifiee (1 seul serveur)

**Alternative ecartee** : DHCP sur routeur 1941W
- Limite en nombre de pools
- Pas de logs detailles
- Moins flexible pour VLAN dynamique

**Source** : ISC DHCP Server Documentation, RFC 2131 (DHCP Protocol)

### 1.2 Serveur DHCP

| Parametre | Valeur |
|-----------|--------|
| Serveur | 192.168.99.11 (VLAN 99 MANAGEMENT) |
| OS | Debian 12 / Ubuntu Server 22.04 LTS |
| Logiciel | isc-dhcp-server |
| Fichier config | /etc/dhcp/dhcpd.conf |
| Logs | /var/log/syslog (facility local7) |

---

## 2. CONFIGURATION DHCP

### 2.1 Installation

```bash
# Debian/Ubuntu
sudo apt update
sudo apt install isc-dhcp-server -y

# Configurer l'interface d'ecoute
sudo nano /etc/default/isc-dhcp-server
# INTERFACESv4="eth0"
```

### 2.2 Fichier de configuration principal

**Fichier** : `/etc/dhcp/dhcpd.conf`

```
#==============================================================================
# CONFIGURATION DHCP - IRIS NICE
# Serveur : 192.168.99.11
# Date : Mars 2026
#==============================================================================

# Options globales
option domain-name "iris-nice.local";
option domain-name-servers 192.168.99.53, 8.8.8.8;
default-lease-time 28800;      # 8 heures
max-lease-time 86400;          # 24 heures
authoritative;
log-facility local7;

#------------------------------------------------------------------------------
# VLAN 10 - ETUDIANTS (SISR + SLAM)
#------------------------------------------------------------------------------
subnet 192.168.10.0 netmask 255.255.255.0 {
    range 192.168.10.50 192.168.10.200;
    option routers 192.168.10.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.10.255;
    option domain-name-servers 192.168.99.53, 8.8.8.8;
    option domain-name "etudiants.iris-nice.local";
    default-lease-time 14400;   # 4 heures (rotation plus rapide)
    max-lease-time 28800;       # 8 heures
}

#------------------------------------------------------------------------------
# VLAN 20 - PROFS
#------------------------------------------------------------------------------
subnet 192.168.20.0 netmask 255.255.255.0 {
    range 192.168.20.50 192.168.20.100;
    option routers 192.168.20.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.20.255;
    option domain-name-servers 192.168.99.53, 8.8.8.8;
    option domain-name "profs.iris-nice.local";
    default-lease-time 28800;
    max-lease-time 86400;
}

#------------------------------------------------------------------------------
# VLAN 30 - ADMINS
#------------------------------------------------------------------------------
subnet 192.168.30.0 netmask 255.255.255.0 {
    range 192.168.30.50 192.168.30.100;
    option routers 192.168.30.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.30.255;
    option domain-name-servers 192.168.99.53, 8.8.8.8;
    option domain-name "admins.iris-nice.local";
    default-lease-time 28800;
    max-lease-time 86400;
}

#------------------------------------------------------------------------------
# VLAN 40 - GUESTS (Wi-Fi invites)
#------------------------------------------------------------------------------
subnet 192.168.40.0 netmask 255.255.255.0 {
    range 192.168.40.50 192.168.40.200;
    option routers 192.168.40.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.40.255;
    # DNS public uniquement (pas d'acces DNS interne)
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    default-lease-time 3600;    # 1 heure (invites temporaires)
    max-lease-time 7200;        # 2 heures max
}

#------------------------------------------------------------------------------
# VLAN 99 - MANAGEMENT (pour CAPWAP discovery)
#------------------------------------------------------------------------------
subnet 192.168.99.0 netmask 255.255.255.0 {
    range 192.168.99.50 192.168.99.99;
    option routers 192.168.99.1;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.99.255;
    option domain-name-servers 192.168.99.53, 8.8.8.8;
    # Option 43 pour CAPWAP (decouverte EWC)
    option vendor-class-identifier "Cisco AP c9100";
    option vendor-encapsulated-options f1:04:c0:a8:63:1e;
    # f1:04 = type/length, c0:a8:63:1e = 192.168.99.30 (EWC)
}

#------------------------------------------------------------------------------
# RESERVATIONS STATIQUES (equipements fixes)
#------------------------------------------------------------------------------

# Switch Catalyst 2960-S
host switch-core {
    hardware ethernet AA:BB:CC:DD:EE:10;
    fixed-address 192.168.99.10;
}

# Serveur DHCP (ce serveur - reference)
host dhcp-server {
    hardware ethernet AA:BB:CC:DD:EE:11;
    fixed-address 192.168.99.11;
}

# Routeur 1941W
host routeur-gw {
    hardware ethernet AA:BB:CC:DD:EE:20;
    fixed-address 192.168.99.20;
}

# Serveur RADIUS
host radius-server {
    hardware ethernet AA:BB:CC:DD:EE:21;
    fixed-address 192.168.99.21;
}

# AP #1 (EWC)
host ap1-ewc {
    hardware ethernet AA:BB:CC:DD:EE:30;
    fixed-address 192.168.99.30;
}

# AP #2 (lightweight)
host ap2-lightweight {
    hardware ethernet AA:BB:CC:DD:EE:31;
    fixed-address 192.168.99.31;
}

# DNS interne
host dns-server {
    hardware ethernet AA:BB:CC:DD:EE:53;
    fixed-address 192.168.99.53;
}

# Monitoring
host monitoring {
    hardware ethernet AA:BB:CC:DD:FF:00;
    fixed-address 192.168.99.100;
}

#==============================================================================
# FIN DE CONFIGURATION
#==============================================================================
```

### 2.3 Demarrage et verification

```bash
# Verifier la syntaxe
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

# Demarrer le service
sudo systemctl start isc-dhcp-server
sudo systemctl enable isc-dhcp-server

# Verifier le statut
sudo systemctl status isc-dhcp-server

# Voir les baux actifs
cat /var/lib/dhcp/dhcpd.leases
```

---

## 3. DHCP RELAY SUR ROUTEUR

Le routeur 1941W fait office de relai DHCP (ip helper-address) pour transmettre les requetes DHCP des VLANs vers le serveur centralise.

**Configuration deja incluse dans config_routeur_1941w.txt** :

```
interface GigabitEthernet0/0.10
 ip helper-address 192.168.99.11

interface GigabitEthernet0/0.20
 ip helper-address 192.168.99.11

interface GigabitEthernet0/0.30
 ip helper-address 192.168.99.11

interface GigabitEthernet0/0.40
 ip helper-address 192.168.99.11
```

---

## 4. TABLEAU RECAPITULATIF DES POOLS

| VLAN | Nom | Plage DHCP | Nb IPs | Bail defaut | DNS |
|------|-----|------------|--------|-------------|-----|
| 10 | ETUDIANTS | .50 - .200 | 151 | 4h | Interne + 8.8.8.8 |
| 20 | PROFS | .50 - .100 | 51 | 8h | Interne + 8.8.8.8 |
| 30 | ADMINS | .50 - .100 | 51 | 8h | Interne + 8.8.8.8 |
| 40 | GUESTS | .50 - .200 | 151 | 1h | 8.8.8.8 uniquement |
| 99 | MANAGEMENT | .50 - .99 | 50 | 8h | Interne + 8.8.8.8 |

---

## 5. TESTS DE VALIDATION

### 5.1 Test attribution IP

```bash
# Depuis un poste client VLAN 10
ipconfig /release
ipconfig /renew
ipconfig /all
# Verifier : IP dans 192.168.10.50-200, DNS 192.168.99.53
```

### 5.2 Test isolation DNS guests

```bash
# Depuis un poste GUESTS (VLAN 40)
nslookup radius.iris-nice.local
# Doit echouer (pas de DNS interne)

nslookup google.com
# Doit reussir (DNS public)
```

### 5.3 Verification des baux

```bash
# Sur le serveur DHCP
sudo dhcp-lease-list
# Ou
cat /var/lib/dhcp/dhcpd.leases | grep -A5 "lease 192.168"
```

---

## 6. TROUBLESHOOTING

| Probleme | Cause probable | Solution |
|----------|----------------|----------|
| Pas d'IP obtenue | DHCP relay manquant | Verifier ip helper-address sur routeur |
| IP hors plage | Pool sature | Reduire bail ou agrandir plage |
| Mauvais DNS | Config pool incorrecte | Verifier dhcpd.conf |
| Bail trop court | Rotation trop rapide | Augmenter default-lease-time |

---

**Document cree le** : Mars 2026  
**Version** : 1.0
