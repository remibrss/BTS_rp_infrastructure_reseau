# Schema Logique du Reseau - IRIS Nice
## Infrastructure reseau securisee - Proposition technique adaptee

> **Note** : Cette architecture propose une optimisation par rapport a l'AO initial.
> Les fusions SISR+SLAM et Serveurs+Management sont justifiees par le dimensionnement
> (15 etudiants, 1 responsable technique) et documentees dans la Note de Cadrage section 3.1.

```
                                    INTERNET
                                        |
                    +-------------------+-------------------+
                    |   ROUTEUR CISCO 1941W (Gi0/0 trunk)   |
                    |   - Routage inter-VLAN                |
                    |   - ACLs de securite                  |
                    |   - NAT/PAT vers Internet             |
                    +-------------------+-------------------+
                                        |
                          TRUNK 802.1Q VLANs 10,20,30,40,99
                                        |
                    +-------------------+-------------------+
                    |   SWITCH CATALYST 2960-S              |
                    |   - Segmentation VLAN                 |
                    |   - Port Security / DHCP Snooping     |
                    +--+-----------+-----------+-----------+-+
                       |           |           |           |
                    VLAN 10     VLAN 20     VLAN 30     VLAN 40         VLAN 99
                   ETUDIANTS     PROFS       ADMINS      GUESTS        MANAGEMENT
                  192.168.10.0 192.168.20.0 192.168.30.0 192.168.40.0   192.168.99.0
                  /24          /24          /24          /24             /24
                       |           |           |           |                 |
                   SISR+SLAM   Professeurs  Personnel   Wi-Fi invites   DHCP/RADIUS/DNS
                   (postes)    (postes)     admin       (isole)         Mgmt equip.
```

---

## Plan d'adressage IP detaille

| VLAN | Nom | Reseau | Passerelle | Usage | DHCP |
|------|-----|--------|------------|-------|------|
| 10 | ETUDIANTS | 192.168.10.0/24 | 192.168.10.1 | Postes etudiants SISR + SLAM (fusion) | Oui |
| 20 | PROFS | 192.168.20.0/24 | 192.168.20.1 | Postes professeurs | Oui |
| 30 | ADMINS | 192.168.30.0/24 | 192.168.30.1 | Personnel administratif | Oui |
| 40 | GUESTS | 192.168.40.0/24 | 192.168.40.1 | Wi-Fi invites (SSID IRIS-GUESTS) | Oui |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 | Serveurs (DHCP/RADIUS/DNS) + gestion equipements | Statique |

---

## Matrice de flux ACL (resume)

```
ETUDIANTS (10) -> MANAGEMENT (99): PERMIT DHCP/RADIUS/DNS
PROFS (20)     -> MANAGEMENT (99): PERMIT DHCP/RADIUS/DNS
ADMINS (30)    -> MANAGEMENT (99): PERMIT DHCP/RADIUS/DNS + SSH/HTTPS/SNMP
GUESTS (40)    -> MANAGEMENT (99): PERMIT DHCP/DNS uniquement
GUESTS (40)    -> INTERNET: PERMIT HTTP/HTTPS
GUESTS (40)    -> 10/20/30: DENY (isolation totale)
ETUDIANTS (10) -> PROFS (20): DENY
ETUDIANTS (10) -> ADMINS (30): DENY
PROFS (20)     -> ADMINS (30): DENY
MANAGEMENT (99) -> 10/20/30/40: PERMIT reponses DHCP/RADIUS
ADMINS (30)    -> MANAGEMENT (99): PERMIT administration complete
```

---

## Architecture Wi-Fi 802.1X

```
Client Wi-Fi (supplicant)
        |
        | EAPOL
        v
AP C9105AXI-E (authenticator, mode lightweight)
        |
        | CAPWAP vers EWC
        v
EWC (AP #1 en controleur embarque) 192.168.99.30
        |
        | RADIUS UDP 1812/1813
        v
Serveur RADIUS 192.168.99.21 (VLAN 99 MANAGEMENT)
```

SSID:
- IRIS-SECURE: WPA3-Enterprise, VLAN dynamique (10 Etudiants / 20 Profs / 30 Admins)
- IRIS-GUESTS: WPA2-PSK, VLAN 40 GUESTS (reseau invite isole)

---

## Adressage des equipements

### VLAN 99 - MANAGEMENT (Serveurs + Gestion equipements)

| Equipement/Service | Adresse IP | Role |
|--------------------|------------|------|
| Switch Catalyst 2960-S | 192.168.99.10 | Gestion switch |
| DHCP Server | 192.168.99.11 | Attribution IP tous VLANs |
| Routeur 1941W | 192.168.99.20 | Gestion routeur |
| RADIUS Server | 192.168.99.21 | Authentification 802.1X |
| AP #1 (EWC) | 192.168.99.30 | Controleur Wi-Fi embarque |
| AP #2 | 192.168.99.31 | AP lightweight |
| DNS interne | 192.168.99.53 | Resolution noms internes |
| Monitoring | 192.168.99.100 | Supervision reseau |

---

## Exemple de sous-interfaces routeur

```
! VLAN 10 - ETUDIANTS (SISR + SLAM)
interface GigabitEthernet0/0.10
 description VLAN-ETUDIANTS
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

! VLAN 20 - PROFS
interface GigabitEthernet0/0.20
 description VLAN-PROFS
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

! VLAN 30 - ADMINS
interface GigabitEthernet0/0.30
 description VLAN-ADMINS
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0

! VLAN 40 - GUESTS (Wi-Fi invites)
interface GigabitEthernet0/0.40
 description VLAN-GUESTS
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0

! VLAN 99 - MANAGEMENT (Serveurs + Gestion)
interface GigabitEthernet0/0.99
 description VLAN-MANAGEMENT
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
```
