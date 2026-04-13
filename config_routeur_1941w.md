# CONFIGURATION ROUTEUR CISCO 1941W
## Infrastructure Reseau IRIS Nice

---

**Equipement** : Routeur Gateway / Router-on-a-Stick  
**IP Management** : 192.168.99.20  
**Date** : Mars 2026  
**Auteur** : Remi BEARS - BTS SIO SISR  

---

## SECTION 1 : CONFIGURATION DE BASE

```cisco
enable
configure terminal

! Nom d'hote
hostname RT-IRIS-GW

! Desactiver la recherche DNS
no ip domain-lookup

! Domaine pour SSH
ip domain-name iris-nice.local

! Banniere de connexion
banner motd ^
###############################################################
#  ROUTEUR IRIS NICE - ACCES RESERVE AU PERSONNEL AUTORISE    #
#  Toute tentative d'acces non autorise sera poursuivie       #
###############################################################
^

! Mot de passe enable
enable secret Iris2026!Secure

! Configuration console
line console 0
 password ConsoleIris2026!
 login
 logging synchronous
 exec-timeout 10 0

! Configuration VTY (SSH)
line vty 0 4
 password VtyIris2026!
 login local
 transport input ssh
 exec-timeout 10 0

! Utilisateur local pour SSH
username admin privilege 15 secret AdminIris2026!

! Generation cles RSA pour SSH
crypto key generate rsa modulus 2048

! Version SSH 2
ip ssh version 2
```

---

## SECTION 2 : INTERFACE WAN (VERS INTERNET/FAI)

```cisco
! Interface WAN - A adapter selon votre FAI
interface GigabitEthernet0/1
 description WAN-VERS-INTERNET
 ip address dhcp
 ip nat outside
 no shutdown

! Alternative si IP statique FAI :
! ip address X.X.X.X 255.255.255.X
! ip route 0.0.0.0 0.0.0.0 X.X.X.X
```

---

## SECTION 3 : INTERFACE TRUNK VERS SWITCH (Router-on-a-Stick)

```cisco
! Interface physique - pas d'IP, juste activation
interface GigabitEthernet0/0
 description TRUNK-VERS-SWITCH-2960S
 no ip address
 no shutdown
```

---

## SECTION 4 : SOUS-INTERFACES VLAN (Routage Inter-VLAN)

```cisco
! Sous-interface VLAN 10 - ETUDIANTS
interface GigabitEthernet0/0.10
 description VLAN10-ETUDIANTS
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 ip helper-address 192.168.99.11

! Sous-interface VLAN 20 - PROFS
interface GigabitEthernet0/0.20
 description VLAN20-PROFS
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip nat inside
 ip helper-address 192.168.99.11

! Sous-interface VLAN 30 - ADMINS
interface GigabitEthernet0/0.30
 description VLAN30-ADMINS
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip nat inside
 ip helper-address 192.168.99.11

! Sous-interface VLAN 40 - GUESTS
interface GigabitEthernet0/0.40
 description VLAN40-GUESTS
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
 ip nat inside
 ip helper-address 192.168.99.11

! Sous-interface VLAN 99 - MANAGEMENT (native)
interface GigabitEthernet0/0.99
 description VLAN99-MANAGEMENT
 encapsulation dot1Q 99 native
 ip address 192.168.99.1 255.255.255.0
 ip nat inside
```

---

## SECTION 5 : ACLs - ACCESS CONTROL LISTS

### ACL ETUDIANTS (VLAN 10)

```cisco
ip access-list extended ACL-ETUDIANTS
 ! Autoriser DHCP vers serveur
 permit udp any host 192.168.99.11 eq 67
 ! Autoriser DNS vers serveur interne
 permit udp any host 192.168.99.53 eq 53
 permit tcp any host 192.168.99.53 eq 53
 ! Autoriser RADIUS (pour 802.1X)
 permit udp any host 192.168.99.21 eq 1812
 permit udp any host 192.168.99.21 eq 1813
 ! Autoriser HTTP/HTTPS vers Internet
 permit tcp any any eq 80
 permit tcp any any eq 443
 ! Autoriser ICMP (ping) - utile pour diagnostic
 permit icmp any any
 ! Bloquer acces aux autres VLANs internes
 deny ip any 192.168.20.0 0.0.0.255 log
 deny ip any 192.168.30.0 0.0.0.255 log
 deny ip any 192.168.40.0 0.0.0.255 log
 ! Bloquer acces direct au management (sauf services autorises)
 deny ip any 192.168.99.0 0.0.0.255 log
 ! Permettre le reste (Internet via NAT)
 permit ip any any
```

### ACL PROFS (VLAN 20)

```cisco
ip access-list extended ACL-PROFS
 ! Autoriser DHCP
 permit udp any host 192.168.99.11 eq 67
 ! Autoriser DNS
 permit udp any host 192.168.99.53 eq 53
 permit tcp any host 192.168.99.53 eq 53
 ! Autoriser RADIUS
 permit udp any host 192.168.99.21 eq 1812
 permit udp any host 192.168.99.21 eq 1813
 ! Autoriser SSH/RDP vers ETUDIANTS (depannage)
 permit tcp any 192.168.10.0 0.0.0.255 eq 22
 permit tcp any 192.168.10.0 0.0.0.255 eq 3389
 ! Autoriser HTTP/HTTPS
 permit tcp any any eq 80
 permit tcp any any eq 443
 ! Autoriser ICMP
 permit icmp any any
 ! Bloquer acces aux autres VLANs
 deny ip any 192.168.30.0 0.0.0.255 log
 deny ip any 192.168.40.0 0.0.0.255 log
 deny ip any 192.168.99.0 0.0.0.255 log
 ! Permettre le reste
 permit ip any any
```

### ACL ADMINS (VLAN 30)

```cisco
ip access-list extended ACL-ADMINS
 ! Autoriser DHCP
 permit udp any host 192.168.99.11 eq 67
 ! Autoriser DNS
 permit udp any host 192.168.99.53 eq 53
 permit tcp any host 192.168.99.53 eq 53
 ! Autoriser RADIUS
 permit udp any host 192.168.99.21 eq 1812
 permit udp any host 192.168.99.21 eq 1813
 ! Autoriser acces complet au MANAGEMENT (administration)
 permit ip any 192.168.99.0 0.0.0.255
 ! Autoriser SSH/RDP vers tous les VLANs (depannage)
 permit tcp any 192.168.10.0 0.0.0.255 eq 22
 permit tcp any 192.168.10.0 0.0.0.255 eq 3389
 permit tcp any 192.168.20.0 0.0.0.255 eq 22
 permit tcp any 192.168.20.0 0.0.0.255 eq 3389
 ! Autoriser HTTP/HTTPS
 permit tcp any any eq 80
 permit tcp any any eq 443
 ! Autoriser ICMP
 permit icmp any any
 ! Permettre le reste
 permit ip any any
```

### ACL GUESTS (VLAN 40) - RESTRICTIVE

```cisco
ip access-list extended ACL-GUESTS
 ! Autoriser DHCP uniquement
 permit udp any host 192.168.99.11 eq 67
 ! Autoriser DNS public uniquement (pas DNS interne)
 permit udp any any eq 53
 ! Autoriser HTTP/HTTPS vers Internet uniquement
 permit tcp any any eq 80
 permit tcp any any eq 443
 ! BLOQUER TOUT acces aux reseaux internes
 deny ip any 192.168.10.0 0.0.0.255 log
 deny ip any 192.168.20.0 0.0.0.255 log
 deny ip any 192.168.30.0 0.0.0.255 log
 deny ip any 192.168.99.0 0.0.0.255 log
 deny ip any 10.0.0.0 0.255.255.255 log
 deny ip any 172.16.0.0 0.15.255.255 log
 ! Permettre Internet
 permit ip any any
```

---

## SECTION 6 : APPLICATION DES ACLs AUX INTERFACES

```cisco
interface GigabitEthernet0/0.10
 ip access-group ACL-ETUDIANTS in

interface GigabitEthernet0/0.20
 ip access-group ACL-PROFS in

interface GigabitEthernet0/0.30
 ip access-group ACL-ADMINS in

interface GigabitEthernet0/0.40
 ip access-group ACL-GUESTS in
```

---

## SECTION 7 : NAT/PAT (ACCES INTERNET)

```cisco
! ACL pour definir le trafic a NATer
ip access-list standard NAT-INSIDE
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
 permit 192.168.40.0 0.0.0.255
 permit 192.168.99.0 0.0.0.255

! NAT overload (PAT) - tous les VLANs sortent via l'IP WAN
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/1 overload
```

---

## SECTION 8 : SERVICES RESEAU

```cisco
! Activer le routage IP (par defaut sur les routeurs)
ip routing

! Serveurs DNS pour le routeur lui-meme
ip name-server 192.168.99.53
ip name-server 8.8.8.8

! NTP pour synchronisation horaire
ntp server 0.fr.pool.ntp.org
ntp server 1.fr.pool.ntp.org

! Timezone
clock timezone CET 1
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
```

---

## SECTION 9 : LOGGING ET MONITORING

```cisco
! Logging vers serveur syslog
logging host 192.168.99.100
logging trap informational
logging facility local7
logging buffered 16384
service timestamps log datetime msec localtime

! SNMP
snmp-server community IrisReadOnly RO
snmp-server location "Salle Serveurs IRIS Nice"
snmp-server contact "yan@iris-nice.fr"
```

---

## SECTION 10 : SECURITE SUPPLEMENTAIRE

```cisco
! Desactiver les services inutiles
no ip http server
no ip http secure-server
no cdp run
no service tcp-small-servers
no service udp-small-servers
no ip source-route
no ip bootp server

! Protection contre les attaques
ip verify unicast source reachable-via rx
ip tcp synwait-time 10

! Limite des connexions SSH
ip ssh time-out 60
ip ssh authentication-retries 3
```

---

## SECTION 11 : SAUVEGARDE CONFIGURATION

```cisco
end
copy running-config startup-config
```

---

## VERIFICATION POST-CONFIGURATION

```cisco
show ip interface brief
show ip route
show access-lists
show ip nat translations
show ip nat statistics
```

---

## TESTS DE CONNECTIVITE

```cisco
! Depuis le routeur
ping 192.168.10.1
ping 192.168.99.11
ping 8.8.8.8
```

---

## TABLEAU RECAPITULATIF DES INTERFACES

| Interface | IP | VLAN | Description |
|-----------|-----|------|-------------|
| Gi0/1 | DHCP (WAN) | - | Vers FAI/Internet |
| Gi0/0 | - | Trunk | Vers Switch 2960-S |
| Gi0/0.10 | 192.168.10.1/24 | 10 | Etudiants |
| Gi0/0.20 | 192.168.20.1/24 | 20 | Profs |
| Gi0/0.30 | 192.168.30.1/24 | 30 | Admins |
| Gi0/0.40 | 192.168.40.1/24 | 40 | Guests |
| Gi0/0.99 | 192.168.99.1/24 | 99 | Management |

---

## MATRICE ACL RESUMEE

| Source | Destination | Ports autorises |
|--------|-------------|-----------------|
| ETUDIANTS | MANAGEMENT | DHCP, DNS, RADIUS |
| ETUDIANTS | Internet | HTTP, HTTPS, ICMP |
| ETUDIANTS | Autres VLANs | DENY |
| PROFS | ETUDIANTS | SSH, RDP |
| PROFS | MANAGEMENT | DHCP, DNS, RADIUS |
| PROFS | Internet | HTTP, HTTPS, ICMP |
| ADMINS | Tous | PERMIT (admin) |
| GUESTS | Internet | HTTP, HTTPS, DNS |
| GUESTS | Internes | DENY ALL |
