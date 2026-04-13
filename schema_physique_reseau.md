# Schema Physique du Reseau - IRIS Nice
## Topologie physique et cablage (baseline AO)

---

## Vue d'ensemble

```
Campus IRIS Nice
   |
   +-- Salle serveurs (baie 12U)
   |     +-- Routeur Cisco 1941W
   |     +-- Switch Cisco 2960-S
   |     +-- Serveur (DHCP/RADIUS/DNS/Monitoring) - VLAN 99
   |
   +-- Salles de cours
   |     +-- Postes ETUDIANTS (VLAN 10) - SISR + SLAM
   |
   +-- Bureaux profs
   |     +-- Postes PROFS (VLAN 20)
   |
   +-- Bureaux admin
   |     +-- Postes ADMINS (VLAN 30)
   |
   +-- Couverture Wi-Fi
         +-- 2 bornes C9105AXI-E (management VLAN 99)
         +-- SSID IRIS-SECURE (VLANs 10/20/30 dynamique)
         +-- SSID IRIS-GUESTS (VLAN 40)
```

---

## Baie reseau (12U)

```
U11-U10 : Panneaux de brassage
U09-U08 : Switch Catalyst 2960-S (mgmt 192.168.99.10)
U07-U06 : Routeur 1941W (mgmt 192.168.99.20)
U04-U02 : Serveur x86 (VLAN 99: .11 DHCP, .21 RADIUS, .53 DNS, .100 Monitoring)
U01      : Onduleur UPS 1000VA
```

---

## Cablage principal

```
Internet/FAI --> Routeur 1941W (WAN)
Routeur Gi0/0 <--> Switch Gi0/1 (TRUNK 802.1Q: 10,20,30,40,99)
Switch Fa0/22 --> Serveur (ACCESS VLAN 99)
Switch Fa0/23 --> AP #1 EWC (ACCESS VLAN 99, PoE+)
Switch Fa0/24 --> AP #2 lightweight (ACCESS VLAN 99, PoE+)
```

---

## Repartition des ports switch

| Port(s) | Type | VLAN | Destination |
|---------|------|------|-------------|
| Gi0/1 | TRUNK | 10,20,30,40,99 | Routeur 1941W Gi0/0 |
| Fa0/1-10 | ACCESS | 10 | Postes ETUDIANTS (SISR + SLAM) |
| Fa0/11-14 | ACCESS | 20 | Postes PROFS |
| Fa0/15-18 | ACCESS | 30 | Postes ADMINS |
| Fa0/19-21 | RESERVE | - | Extension future |
| Fa0/22 | ACCESS | 99 | Serveur DHCP/RADIUS/DNS |
| Fa0/23 | ACCESS | 99 | AP #1 (EWC) |
| Fa0/24 | ACCESS | 99 | AP #2 (lightweight) |

---

## Implantation radio

```
Salle Cours 1 : AP #1 (EWC) 192.168.99.30
Salle Cours 2 : AP #2 (lightweight) 192.168.99.31

SSID IRIS-SECURE  -> auth 802.1X RADIUS -> VLAN dynamique (10/20/30)
SSID IRIS-GUESTS  -> WPA2-PSK -> VLAN 40 GUESTS (isole, acces Internet uniquement)
```

---

## Types de cables

| Liaison | Categorie | Norme |
|---------|-----------|-------|
| Routeur <-> Switch | Cat6 STP | 1000Base-T |
| Switch <-> Serveur | Cat6 UTP | 1000Base-T |
| Switch <-> APs | Cat6 UTP + PoE+ | 1000Base-T + 802.3at |
| Switch <-> Postes | Cat5e/Cat6 | 100/1000Base-T |

---

## Securite physique

| Element | Mesure |
|---------|--------|
| Salle serveurs | Porte verrouillee |
| Baie reseau | Porte verrouillee |
| Console reseau | Acces restreint |
| Alimentation | UPS + protection surtension |

