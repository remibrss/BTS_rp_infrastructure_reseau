# PROCEDURE DE DEPLOIEMENT EWC
## Flash CAPWAP vers Embedded Wireless Controller - Cisco C9105AXI-E

---

**Projet** : Infrastructure Reseau IRIS Nice  
**Equipement** : Cisco C9105AXI-E (Wi-Fi 6)  
**Date** : Mars 2026  
**Auteur** : Remi BEARS - BTS SIO SISR  

---

## 1. CONTEXTE ET JUSTIFICATION

### 1.1 Problematique

Les bornes Cisco C9105AXI-E sont des **Access Points lightweight (CAPWAP)**. Par defaut, elles :
- Cherchent un controleur WLC au demarrage (discovery CAPWAP)
- Ne diffusent AUCUN SSID sans controleur
- Restent en boucle infinie (LED clignotante vert/rouge)

**Sans controleur = bornes inutilisables.**

### 1.2 Solution retenue : EWC (Embedded Wireless Controller)

L'EWC permet de transformer un AP C9105AXI-E en controleur embarque. Cette solution :

| Critere | Specification |
|---------|---------------|
| Capacite max | 50 APs / 1000 clients |
| Materiel supplementaire | Aucun |
| Licence | Incluse dans l'AP |
| Complexite | Moyenne (flash + config GUI) |
| Adapte a notre maquette | OUI (2 AP, 15 etudiants) |

**Source** : Cisco C9105AXI-E Datasheet, section "Embedded Wireless Controller Mode"

### 1.3 Alternative ecartee

| Solution | Avantage | Inconvenient | Decision |
|----------|----------|--------------|----------|
| WLC virtuel (9800-CL) | Plus puissant | VM requise, licence 90j | REJETE |
| EWC embarque | Zero materiel | Limite 50 AP | **RETENU** |

---

## 2. PREREQUIS

### 2.1 Materiel necessaire

- [ ] 1x PC avec port Ethernet (Windows/Linux/macOS)
- [ ] 1x Cable console RJ45-USB (optionnel, pour debug)
- [ ] 1x Cable Ethernet Cat6
- [ ] 2x Cisco C9105AXI-E
- [ ] 1x Switch PoE+ (802.3at) ou injecteur PoE
- [ ] Serveur TFTP (pour le flash)

### 2.2 Fichiers requis

Telecharger depuis cisco.com (compte CCO requis) :

| Fichier | Version minimale | Usage |
|---------|------------------|-------|
| `ap1g7-k9w8-tar.default` | 17.9.x ou superieur | Image AP standard |
| `C9800-AP-iosxe-wlc.bin` | 17.9.x ou superieur | Image EWC |

**Chemin Cisco** : Software Download > Wireless > Access Points > C9105AXI > Embedded Wireless Controller

### 2.3 Adressage reseau pour le deploiement

| Equipement | IP temporaire (deploiement) | IP finale (prod) |
|------------|----------------------------|------------------|
| PC Admin | 192.168.1.100/24 | - |
| AP #1 (EWC) | DHCP ou 192.168.1.1 | 192.168.99.30 |
| AP #2 (lightweight) | DHCP | 192.168.99.31 |
| Serveur TFTP | 192.168.1.100 | - |

---

## 3. PROCEDURE DE FLASH EWC (AP #1)

### 3.1 Preparation du serveur TFTP

**Windows (TFTPD64)** :
1. Telecharger TFTPD64 : https://pjo2.github.io/tftpd64/
2. Extraire et lancer `tftpd64.exe`
3. Configurer :
   - Current Directory : `C:\TFTP` (placer les images ici)
   - Server Interface : `192.168.1.100`
4. Verifier que le fichier `C9800-AP-iosxe-wlc.bin` est dans le repertoire

**Linux** :
```bash
sudo apt install tftpd-hpa
sudo cp C9800-AP-iosxe-wlc.bin /srv/tftp/
sudo systemctl start tftpd-hpa
```

### 3.2 Connexion a l'AP en mode ROMMON

1. Connecter le cable console a l'AP (port console RJ45)
2. Ouvrir PuTTY/Tera Term (115200 baud, 8N1)
3. Alimenter l'AP (PoE ou adaptateur)
4. **Pendant le boot**, appuyer sur `Esc` pour entrer en ROMMON

```
AP Boot Loader (APBL) ...
Booting Primary Image...
<ESC pressed>
rommon 1 >
```

### 3.3 Configuration IP en ROMMON

```
rommon 1 > set IP_ADDR 192.168.1.1
rommon 2 > set NETMASK 255.255.255.0
rommon 3 > set DEFAULT_ROUTER 192.168.1.100
rommon 4 > set TFTP_SERVER 192.168.1.100
```

### 3.4 Flash de l'image EWC

```
rommon 5 > tftp_init
rommon 6 > ether_init
rommon 7 > boot tftp://192.168.1.100/C9800-AP-iosxe-wlc.bin
```

**Duree estimee** : 5-15 minutes selon debit reseau

L'AP redemarre automatiquement en mode EWC.

### 3.5 Verification du mode EWC

Apres redemarrage, verifier via console :

```
AP# show version
Cisco IOS XE Software, Version 17.9.x
...
License Level: ewc-ap
```

**LED attendue** : Vert fixe (EWC operationnel)

---

## 4. CONFIGURATION INITIALE EWC (GUI)

### 4.1 Acces a l'interface web

1. Connecter le PC au meme VLAN que l'AP (direct ou via switch)
2. L'EWC obtient une IP via DHCP ou utilise `192.168.1.1` par defaut
3. Ouvrir navigateur : `https://192.168.1.1` (ou IP DHCP)
4. Accepter le certificat auto-signe
5. **Credentials par defaut** : `admin` / `Cisco123` (a changer immediatement)

### 4.2 Assistant de configuration initiale

**Etape 1 : System Settings**
```
Hostname        : EWC-IRIS-NICE
Country         : FR (France)
Time Zone       : Europe/Paris
NTP Server      : 0.fr.pool.ntp.org
```

**Etape 2 : Management Interface**
```
VLAN            : 99 (Management)
IP Address      : 192.168.99.30
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.99.1
```

**Etape 3 : Admin Credentials**
```
Username        : admin
Password        : [mot de passe fort, 12+ caracteres]
Enable Secret   : [different du password]
```

### 4.3 Configuration RADIUS

**Navigation** : Configuration > Security > AAA > Servers/Groups > RADIUS

```
Server Name     : RADIUS-IRIS
Server Address  : 192.168.99.21
Shared Secret   : [secret partage avec FreeRADIUS]
Auth Port       : 1812
Acct Port       : 1813
```

### 4.4 Creation du SSID IRIS-SECURE (WPA3-Enterprise)

**Navigation** : Configuration > Tags & Profiles > WLANs > + Add

```
Profile Name    : IRIS-SECURE
SSID            : IRIS-SECURE
Status          : Enabled
Security        : WPA3
Auth Method     : 802.1X
AAA Server      : RADIUS-IRIS
```

**VLAN Assignment dynamique** (via RADIUS) :
- Etudiants (`@etudiant.iris-nice.local`) → VLAN 10
- Profs (`@prof.iris-nice.local`) → VLAN 20
- Admins (`@admin.iris-nice.local`) → VLAN 30

### 4.5 Creation du SSID IRIS-GUESTS (WPA2-PSK)

**Navigation** : Configuration > Tags & Profiles > WLANs > + Add

```
Profile Name    : IRIS-GUESTS
SSID            : IRIS-GUESTS
Status          : Enabled
Security        : WPA2 Personal
PSK             : [mot de passe invite]
VLAN            : 40 (fixe)
Client Isolation: Enabled
```

---

## 5. ASSOCIATION DE L'AP #2 (LIGHTWEIGHT)

### 5.1 Prerequis

- AP #1 (EWC) operationnel et accessible
- AP #2 connecte au meme VLAN 99 (ou VLAN avec DHCP)
- Serveur DHCP operationnel (option 43 ou DNS)

### 5.2 Methode 1 : Discovery automatique (recommande)

L'AP #2 en mode CAPWAP cherche un controleur via :
1. **DHCP Option 43** (IP du controleur)
2. **DNS** (`CISCO-CAPWAP-CONTROLLER.iris-nice.local`)
3. **Broadcast** (meme sous-reseau)

**Configuration DHCP (ISC DHCP)** :
```
subnet 192.168.99.0 netmask 255.255.255.0 {
  range 192.168.99.50 192.168.99.99;
  option routers 192.168.99.1;
  option domain-name-servers 192.168.99.53;
  # Option 43 pour CAPWAP (IP EWC en hexadecimal)
  option vendor-class-identifier "Cisco AP c9100";
  option vendor-encapsulated-options f1:04:c0:a8:63:1e;
  # f1:04 = type/length, c0:a8:63:1e = 192.168.99.30
}
```

### 5.3 Methode 2 : Configuration manuelle (console)

Si l'AP #2 ne trouve pas le controleur :

1. Connecter cable console a l'AP #2
2. Entrer en mode privilegié :
```
AP> enable
AP# capwap ap controller ip address 192.168.99.30
AP# write memory
AP# reload
```

### 5.4 Verification de l'association

**Sur l'EWC (GUI)** : Monitoring > Wireless > Access Points

| AP Name | IP Address | Status | Model |
|---------|------------|--------|-------|
| AP-EWC-01 | 192.168.99.30 | Active (EWC) | C9105AXI-E |
| AP-02 | 192.168.99.31 | Registered | C9105AXI-E |

**Sur l'EWC (CLI)** :
```
EWC# show ap summary
Number of APs: 2

AP Name          Slots  AP Model        Ethernet MAC    Location
---------------  -----  --------------  --------------  --------
AP-EWC-01        2      C9105AXI-E      aa:bb:cc:dd:ee  Salle1
AP-02            2      C9105AXI-E      ff:gg:hh:ii:jj  Salle2
```

---

## 6. TESTS DE VALIDATION

### 6.1 Checklist de verification

| Test | Commande/Action | Resultat attendu | OK |
|------|-----------------|------------------|-----|
| EWC accessible | `ping 192.168.99.30` | Reponse | [ ] |
| GUI fonctionnelle | `https://192.168.99.30` | Page login | [ ] |
| AP #2 associe | GUI > Monitoring > APs | 2 APs listes | [ ] |
| SSID visible | Scan Wi-Fi | IRIS-SECURE, IRIS-GUESTS | [ ] |
| Auth 802.1X | Connexion etudiant | VLAN 10 attribue | [ ] |
| Auth PSK | Connexion invite | VLAN 40 attribue | [ ] |
| Isolation guests | Ping vers 192.168.10.x | Timeout | [ ] |

### 6.2 Commandes de diagnostic

**Verifier l'etat des APs** :
```
EWC# show ap status
EWC# show wireless client summary
```

**Verifier la configuration WLAN** :
```
EWC# show wlan summary
EWC# show wlan name IRIS-SECURE
```

**Verifier la connectivite RADIUS** :
```
EWC# test aaa radius server RADIUS-IRIS username testuser password testpass
```

**Debug authentification (temporaire)** :
```
EWC# debug dot1x all
EWC# debug aaa all
```

---

## 7. TROUBLESHOOTING

### 7.1 L'AP #2 ne s'associe pas

| Symptome | Cause probable | Solution |
|----------|----------------|----------|
| LED rouge fixe | Pas de PoE | Verifier alimentation |
| LED vert/rouge clignotant | Pas de controleur trouve | Option 43 ou config manuelle |
| LED orange | Boot en cours | Attendre 3-5 min |

**Commande console AP #2** :
```
AP# show capwap client config
CAPWAP Client Configuration:
  Controller IP Address: 192.168.99.30
  Controller Name: EWC-IRIS-NICE
  State: Run
```

### 7.2 SSID non visible

1. Verifier que le WLAN est "Enabled" dans la GUI
2. Verifier que le profil RF est applique
3. Verifier les canaux radio (pas de DFS en cours)

```
EWC# show ap dot11 5ghz summary
EWC# show ap dot11 24ghz summary
```

### 7.3 Authentification 802.1X echoue

1. Verifier connectivite vers RADIUS : `ping 192.168.99.21`
2. Verifier shared secret identique des deux cotes
3. Consulter logs FreeRADIUS : `tail -f /var/log/freeradius/radius.log`

---

## 8. SAUVEGARDE DE LA CONFIGURATION

### 8.1 Export configuration EWC

**GUI** : Administration > Management > Backup & Restore > Backup

**CLI** :
```
EWC# copy running-config tftp://192.168.99.100/ewc-backup.cfg
```

### 8.2 Fichiers a conserver

| Fichier | Contenu | Emplacement |
|---------|---------|-------------|
| `ewc-backup.cfg` | Config complete EWC | Serveur backup |
| `wlan-profiles.xml` | Profils WLAN exportes | Serveur backup |
| `radius-clients.txt` | Liste clients RADIUS | Documentation |

---

## 9. ANNEXES

### 9.1 Sources et references

| Document | URL/Reference |
|----------|---------------|
| C9105AXI-E Datasheet | cisco.com/c/en/us/products/collateral/wireless/catalyst-9100-access-points |
| EWC Deployment Guide | cisco.com/c/en/us/td/docs/wireless/controller/ewc-ap |
| CAPWAP RFC | RFC 5415 - Control And Provisioning of Wireless Access Points |
| 802.1X RFC | RFC 3748 - Extensible Authentication Protocol |

### 9.2 Glossaire

| Terme | Definition |
|-------|------------|
| CAPWAP | Control and Provisioning of Wireless Access Points (protocole) |
| EWC | Embedded Wireless Controller (controleur embarque dans l'AP) |
| WLC | Wireless LAN Controller (controleur externe/virtuel) |
| Lightweight AP | AP necessitant un controleur pour fonctionner |
| Autonomous AP | AP fonctionnant seul (pas le cas du C9105) |

---

**Document cree le** : Mars 2026  
**Derniere mise a jour** : Mars 2026  
**Version** : 1.0
