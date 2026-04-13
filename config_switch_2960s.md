# CONFIGURATION SWITCH CISCO CATALYST 2960-S
## Infrastructure Reseau IRIS Nice

---

**Equipement** : Switch Core/Distribution  
**IP Management** : 192.168.99.10  
**Date** : Mars 2026  
**Auteur** : Remi BEARS - BTS SIO SISR  

---

## SECTION 1 : CONFIGURATION DE BASE

```cisco
enable
configure terminal

! Nom d'hote
hostname SW-IRIS-CORE

! Desactiver la recherche DNS (evite les delais sur commandes mal tapees)
no ip domain-lookup

! Domaine pour SSH
ip domain-name iris-nice.local

! Banniere de connexion
banner motd ^
###############################################################
#  SWITCH IRIS NICE - ACCES RESERVE AU PERSONNEL AUTORISE     #
#  Toute tentative d'acces non autorise sera poursuivie       #
###############################################################
^

! Mot de passe enable (a remplacer par votre mot de passe)
enable secret Iris2026!Secure

! Configuration console
line console 0
 password ConsoleIris2026!
 login
 logging synchronous
 exec-timeout 10 0

! Configuration VTY (SSH)
line vty 0 15
 password VtyIris2026!
 login local
 transport input ssh
 exec-timeout 10 0

! Utilisateur local pour SSH
username admin privilege 15 secret AdminIris2026!

! Generation cles RSA pour SSH (2048 bits)
crypto key generate rsa modulus 2048

! Version SSH 2
ip ssh version 2
```

---

## SECTION 2 : CREATION DES VLANs

```cisco
! VLAN 10 - ETUDIANTS (SISR + SLAM)
vlan 10
 name ETUDIANTS

! VLAN 20 - PROFS
vlan 20
 name PROFS

! VLAN 30 - ADMINS
vlan 30
 name ADMINS

! VLAN 40 - GUESTS (Wi-Fi invites)
vlan 40
 name GUESTS

! VLAN 99 - MANAGEMENT (Serveurs + Gestion equipements)
vlan 99
 name MANAGEMENT
```

---

## SECTION 3 : INTERFACE DE MANAGEMENT

```cisco
! Interface VLAN 99 pour administration du switch
interface vlan 99
 description MANAGEMENT-INTERFACE
 ip address 192.168.99.10 255.255.255.0
 no shutdown

! Passerelle par defaut
ip default-gateway 192.168.99.1
```

---

## SECTION 4 : PORT TRUNK VERS ROUTEUR

```cisco
! Gi0/1 - Trunk vers Routeur 1941W
interface GigabitEthernet0/1
 description TRUNK-VERS-ROUTEUR-1941W
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 switchport trunk native vlan 99
 no shutdown
```

---

## SECTION 5 : PORTS ACCESS - ETUDIANTS (VLAN 10)

```cisco
! Fa0/1 a Fa0/10 - Postes etudiants SISR + SLAM
interface range FastEthernet0/1 - 10
 description ACCES-ETUDIANTS-VLAN10
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
```

---

## SECTION 6 : PORTS ACCESS - PROFS (VLAN 20)

```cisco
! Fa0/11 a Fa0/14 - Postes professeurs
interface range FastEthernet0/11 - 14
 description ACCES-PROFS-VLAN20
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
```

---

## SECTION 7 : PORTS ACCESS - ADMINS (VLAN 30)

```cisco
! Fa0/15 a Fa0/18 - Postes administration
interface range FastEthernet0/15 - 18
 description ACCES-ADMINS-VLAN30
 switchport mode access
 switchport access vlan 30
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
```

---

## SECTION 8 : PORTS RESERVE (EXTENSION FUTURE)

```cisco
! Fa0/19 a Fa0/21 - Ports reserves (desactives)
interface range FastEthernet0/19 - 21
 description RESERVE-EXTENSION
 switchport mode access
 switchport access vlan 999
 shutdown
```

---

## SECTION 9 : PORT ACCESS - SERVEUR (VLAN 99)

```cisco
! Fa0/22 - Serveur DHCP/RADIUS/DNS/Monitoring
interface FastEthernet0/22
 description SERVEUR-INFRA-VLAN99
 switchport mode access
 switchport access vlan 99
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 spanning-tree portfast
 no shutdown
```

---

## SECTION 10 : PORTS ACCESS - BORNES Wi-Fi (VLAN 99 + PoE)

```cisco
! Fa0/23 - AP #1 (EWC - Controleur embarque)
interface FastEthernet0/23
 description AP1-EWC-VLAN99
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
 power inline auto
 no shutdown

! Fa0/24 - AP #2 (Lightweight)
interface FastEthernet0/24
 description AP2-LIGHTWEIGHT-VLAN99
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
 power inline auto
 no shutdown
```

---

## SECTION 11 : SECURITE - DHCP SNOOPING

```cisco
! Activer DHCP Snooping globalement
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40

! Port trunk vers routeur = trusted (DHCP relay)
interface GigabitEthernet0/1
 ip dhcp snooping trust

! Port serveur DHCP = trusted
interface FastEthernet0/22
 ip dhcp snooping trust

! Limite de requetes DHCP par port (protection DoS)
interface range FastEthernet0/1 - 18
 ip dhcp snooping limit rate 10
```

---

## SECTION 12 : SECURITE - DYNAMIC ARP INSPECTION (DAI)

```cisco
! Activer DAI sur les VLANs utilisateurs
ip arp inspection vlan 10,20,30,40

! Ports trusted pour DAI
interface GigabitEthernet0/1
 ip arp inspection trust

interface FastEthernet0/22
 ip arp inspection trust
```

---

## SECTION 13 : SPANNING TREE

```cisco
! Mode Rapid PVST+
spanning-tree mode rapid-pvst

! Ce switch est root pour tous les VLANs
spanning-tree vlan 10,20,30,40,99 priority 4096
```

---

## SECTION 14 : LOGGING ET MONITORING

```cisco
! Activer logging vers serveur syslog
logging host 192.168.99.100
logging trap informational
logging facility local7

! Activer SNMP (lecture seule)
snmp-server community IrisReadOnly RO
snmp-server location "Salle Serveurs IRIS Nice"
snmp-server contact "yan@iris-nice.fr"
```

---

## SECTION 15 : SAUVEGARDE CONFIGURATION

```cisco
! Sauvegarder en NVRAM
end
copy running-config startup-config
```

---

## VERIFICATION POST-CONFIGURATION

```cisco
show vlan brief
show interfaces trunk
show interfaces status
show port-security
show ip dhcp snooping
show spanning-tree summary
```

---

## TABLEAU RECAPITULATIF DES PORTS

| Port | VLAN | Description | Port-Security |
|------|------|-------------|---------------|
| Gi0/1 | Trunk | Vers Routeur 1941W | - |
| Fa0/1-10 | 10 | Etudiants SISR/SLAM | Max 2 MAC |
| Fa0/11-14 | 20 | Professeurs | Max 2 MAC |
| Fa0/15-18 | 30 | Administratifs | Max 2 MAC |
| Fa0/19-21 | 999 | Reserve (shutdown) | - |
| Fa0/22 | 99 | Serveur infra | Max 1 MAC |
| Fa0/23 | 99 | AP #1 (EWC) | - |
| Fa0/24 | 99 | AP #2 (Lightweight) | - |
