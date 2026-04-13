# NOTE DE CADRAGE
## Projet Infrastructure Réseau Sécurisée - École IRIS Nice

---

**Client** : École IRIS Nice - Réseau Mediaschool  
**Responsable Technique** : Yan  
**Contact** : yan@iris-nice.fr  
**Date de rédaction** : 25 mars 2026  
**Date de livraison** : 20 mars 2026  
**Rédacteur** : Rémi BEARS - BTS SIO SISR  

---

## 1. CONTEXTE DU PROJET

### 1.1 Présentation de l'établissement

L'École IRIS Nice fait partie du réseau national **Mediaschool**, un groupe d'établissements d'enseignement supérieur spécialisés dans les métiers du numérique, de la communication et du management. Le campus accueille une promotion de **15 étudiants en BTS SIO** (Services Informatiques aux Organisations) répartis entre les deux options :
- **SISR** (Solutions d'Infrastructure, Systèmes et Réseaux)
- **SLAM** (Solutions Logicielles et Applications Métiers)

### 1.2 Situation actuelle

L'école a récemment investi dans un parc d'équipements réseau professionnels Cisco de niveau entreprise :

| Équipement | Modèle | Quantité | Statut |
|------------|--------|----------|--------|
| Commutateurs | Cisco Catalyst 2960-S | 1 | Rackés, non configurés |
| Bornes Wi-Fi | Cisco C9105AXI-E | 2 | Installées, non sécurisées |
| Routeurs | Cisco 1941W | 1 | Rackés, non configurés |
| Serveur réseau | Serveur DHCP/RADIUS | 1 | Déjà acquis |

**Problématique actuelle** :
- Réseau entièrement **plat** sans segmentation
- Tous les équipements coexistent sur le même domaine de diffusion
- Wi-Fi sécurisé par un **mot de passe collectif** partagé par tous les utilisateurs
- **Absence totale d'isolation** entre les différentes populations (étudiants SISR, SLAM, administration, serveurs)
- **Risque de sécurité inacceptable** pour un établissement de formation en informatique

### 1.3 Enjeux

Cette situation présente plusieurs risques majeurs :

1. **Sécurité** : Absence de cloisonnement, exposition des ressources sensibles
2. **Pédagogique** : Incohérence entre l'enseignement dispensé et l'infrastructure réelle
3. **Opérationnel** : Difficultés de gestion, diagnostics complexes, incidents en cascade
4. **Réglementaire** : Non-conformité RGPD et bonnes pratiques de sécurité

---

## 2. OBJECTIFS DU PROJET

### 2.1 Objectif général

**Concevoir et mettre en œuvre une infrastructure réseau sécurisée, segmentée et administrable** pour le campus IRIS Nice, permettant une gestion différenciée des accès selon les profils d'utilisateurs et garantissant la traçabilité des connexions.

### 2.2 Objectifs techniques

| N° | Objectif | Critère de réussite |
|----|----------|---------------------|
| OT1 | Segmenter le réseau en VLANs fonctionnels | 5 VLANs opérationnels : Etudiants, Profs, Admins, Guests, Management |
| OT2 | Configurer le routage inter-VLAN avec ACLs | Matrice de flux appliquée et testée |
| OT3 | Déployer le service DHCP par VLAN | VLANs 10, 20, 30, 40 disposent de leur plage DHCP fonctionnelle (VLAN 99 en statique) |
| OT4 | Sécuriser le Wi-Fi avec authentification individuelle | WPA3-Enterprise avec 802.1X/RADIUS opérationnel via EWC |
| OT5 | Documenter l'infrastructure | Schémas logique/physique, configurations commentées, procédures, justifications sourcées |

### 2.3 Contraintes

- **Budget** : Équipements déjà acquis, pas d'achat supplémentaire
- **Humaines** : 1 responsable technique unique pour la maintenance
- **Temporelles** : Livraison complète pour le 20/03/2026
- **Techniques** : 
  - Compatibilité avec le parc existant (Windows/Linux/macOS)
  - Absence de serveur Active Directory (authentification RADIUS standalone)
  - Disponibilité continue du réseau pendant la bascule

---

## 3. ARCHITECTURE PROPOSÉE

### 3.1 Segmentation en VLANs

| VLAN ID | Nom | Description | Réseau IP | Masque | Plage DHCP | Passerelle |
|---------|-----|-------------|-----------|--------|------------|------------|
| 10 | ETUDIANTS | Postes étudiants SISR + SLAM (fusion) | 192.168.10.0 | /24 | 10.50 - 10.200 | 192.168.10.1 |
| 20 | PROFS | Personnel enseignant | 192.168.20.0 | /24 | 20.50 - 20.100 | 192.168.20.1 |
| 30 | ADMINS | Personnel administratif | 192.168.30.0 | /24 | 30.50 - 30.100 | 192.168.30.1 |
| 40 | GUESTS | Wi-Fi invités (SSID IRIS-GUESTS) | 192.168.40.0 | /24 | 40.50 - 40.200 | 192.168.40.1 |
| 99 | MANAGEMENT | Serveurs (DHCP/RADIUS/DNS) + gestion équipements | 192.168.99.0 | /24 | N/A (statique) | 192.168.99.1 |

#### 3.1.1 Justification : Fusion SISR et SLAM en VLAN ETUDIANTS

**Contexte AO** : L'appel d'offre suggère une séparation SISR/SLAM. Notre proposition technique recommande une fusion justifiée par le contexte opérationnel.

**Arguments techniques pour la fusion** :

1. **Dimensionnement** : 15 étudiants total (8 SISR + 7 SLAM estimés)
   - Un /24 offre 254 IPs utilisables, largement suffisant
   - Deux /24 séparés = gaspillage d'adresses et complexité inutile

2. **Usages similaires** : Les deux filières accèdent aux mêmes ressources
   - Même serveur DHCP/DNS/RADIUS
   - Même accès Internet filtré
   - Même politique de sécurité Wi-Fi (WPA3-Enterprise)

3. **Maintenance simplifiée** : 1 responsable technique unique (Yan)
   - Moins de règles ACL à maintenir
   - Moins de pools DHCP à surveiller
   - Diagnostic réseau plus rapide

4. **Isolation conservée** : La séparation critique est maintenue
   - Etudiants isolés des Profs (VLAN 20)
   - Etudiants isolés des Admins (VLAN 30)
   - Etudiants isolés de l'infrastructure (VLAN 99)

**Compromis accepté** : Un étudiant SISR faisant du pentest peut impacter un poste SLAM sur le même VLAN. Ce risque est acceptable car :
- Les TP de pentest se font sur des VMs isolées, pas sur le réseau de production
- La promotion est petite, incidents facilement identifiables
- Le responsable technique peut créer un VLAN temporaire si besoin

**Source** : Cisco Design Guide "Campus Network Design" - "Pour les petits sites (<50 utilisateurs), privilégier la simplicité sur la granularité"

#### 3.1.2 Justification : Fusion Serveurs et Management

**Contexte AO** : L'appel d'offre suggère un VLAN Serveurs (40) séparé du Management (99). Notre proposition consolide ces deux fonctions.

**Arguments techniques pour la fusion** :

1. **Infrastructure minimale** : 1 serveur physique unique héberge tous les services
   - DHCP, RADIUS, DNS, monitoring sur la même machine
   - Séparer en 2 VLANs nécessiterait 2 interfaces réseau ou VLAN tagging sur le serveur

2. **Sécurité maintenue** : L'isolation critique est respectée
   - VLAN 99 inaccessible depuis les VLANs utilisateurs (10, 20, 30, 40)
   - Seuls les flux DHCP/RADIUS/DNS sont autorisés (ports spécifiques)
   - Administration réservée au VLAN ADMINS (30) via SSH/HTTPS

3. **Cohérence opérationnelle** : Le responsable technique administre tout depuis le même segment
   - Serveurs applicatifs (DHCP, RADIUS)
   - Équipements réseau (switch, routeur, bornes)
   - Pas de saut entre VLANs pour la maintenance

4. **Réduction surface d'attaque** : Moins de VLANs = moins de routes inter-VLAN = moins de vecteurs d'attaque

**Source** : ANSSI Recommandations Sécurité Réseau 2021 - "La segmentation doit être proportionnée à la criticité et à la taille de l'infrastructure"

### 3.2 Plan d'adressage détaillé

#### VLAN 10 - ETUDIANTS (SISR + SLAM)
```
Réseau        : 192.168.10.0/24
Passerelle    : 192.168.10.1
DHCP Pool     : 192.168.10.50 - 192.168.10.200 (151 IPs disponibles)
Réservations  : 192.168.10.10-30 (postes fixes optionnels)
DNS Primaire  : 192.168.99.53 (serveur interne VLAN 99)
DNS Secondaire: 8.8.8.8 (Google DNS - forwarder)
Broadcast     : 192.168.10.255
Usage         : Tous les postes étudiants (SISR + SLAM fusionnés)
```

#### VLAN 20 - PROFS
```
Réseau        : 192.168.20.0/24
Passerelle    : 192.168.20.1
DHCP Pool     : 192.168.20.50 - 192.168.20.100 (51 IPs)
DNS Primaire  : 192.168.99.53
DNS Secondaire: 8.8.8.8
Broadcast     : 192.168.20.255
Usage         : Postes professeurs/enseignants
```

#### VLAN 30 - ADMINS
```
Réseau        : 192.168.30.0/24
Passerelle    : 192.168.30.1
DHCP Pool     : 192.168.30.50 - 192.168.30.100 (51 IPs)
DNS Primaire  : 192.168.99.53
DNS Secondaire: 8.8.8.8
Broadcast     : 192.168.30.255
Usage         : Personnel administratif (secrétariat, direction)
```

#### VLAN 40 - GUESTS (Wi-Fi invités)
```
Réseau        : 192.168.40.0/24
Passerelle    : 192.168.40.1
DHCP Pool     : 192.168.40.50 - 192.168.40.200 (151 IPs)
DNS Primaire  : 8.8.8.8 (DNS public uniquement)
DNS Secondaire: 8.8.4.4
Broadcast     : 192.168.40.255
Usage         : Invités Wi-Fi (SSID IRIS-GUESTS) - Accès Internet uniquement, isolation totale réseau interne
```

#### VLAN 99 - MANAGEMENT (Serveurs + Gestion équipements)
```
Réseau        : 192.168.99.0/24
Passerelle    : 192.168.99.1
Adressage     : Statique uniquement

Équipements réseau :
  - 192.168.99.10 : Switch Catalyst 2960-S (interface de gestion)
  - 192.168.99.11 : Serveur DHCP
  - 192.168.99.20 : Routeur 1941W (interface de gestion)
  - 192.168.99.21 : Serveur RADIUS (FreeRADIUS)
  - 192.168.99.30 : AP C9105AXI-E #1 (Embedded Wireless Controller)
  - 192.168.99.31 : AP C9105AXI-E #2 (lightweight associé)
  - 192.168.99.53 : Serveur DNS interne (Dnsmasq)
  - 192.168.99.100 : Serveur Monitoring (Zabbix/Nagios)

Broadcast     : 192.168.99.255
Usage         : Services d'infrastructure + gestion équipements - Accès réservé responsable technique
```

### 3.3 Matrice de flux (ACLs)

| Source | Destination | Protocole | Port | Action | Justification |
|--------|-------------|-----------|------|--------|---------------|
| **ETUDIANTS (10) → Autres VLANs** |
| ETUDIANTS | MANAGEMENT | UDP | 67-68 | **PERMIT** | Requêtes DHCP |
| ETUDIANTS | MANAGEMENT | UDP | 1812-1813 | **PERMIT** | Requêtes RADIUS |
| ETUDIANTS | MANAGEMENT | TCP/UDP | 53 | **PERMIT** | Requêtes DNS |
| ETUDIANTS | PROFS | ANY | ANY | **DENY** | Isolation étudiants ↔ professeurs |
| ETUDIANTS | ADMINS | ANY | ANY | **DENY** | Isolation étudiants ↔ administration |
| ETUDIANTS | GUESTS | ANY | ANY | **DENY** | Isolation étudiants ↔ invités |
| ETUDIANTS | Internet | TCP | 80, 443 | **PERMIT** | Accès web |
| **PROFS (20) → Autres VLANs** |
| PROFS | MANAGEMENT | UDP | 67-68 | **PERMIT** | Requêtes DHCP |
| PROFS | MANAGEMENT | UDP | 1812-1813 | **PERMIT** | Requêtes RADIUS |
| PROFS | MANAGEMENT | TCP/UDP | 53 | **PERMIT** | Requêtes DNS |
| PROFS | ETUDIANTS | TCP | 22, 3389 | **PERMIT** | Dépannage étudiants |
| PROFS | ADMINS | ANY | ANY | **DENY** | Isolation profs ↔ administration |
| PROFS | GUESTS | ANY | ANY | **DENY** | Isolation profs ↔ invités |
| PROFS | Internet | TCP | 80, 443 | **PERMIT** | Accès web |
| **ADMINS (30) → Autres VLANs** |
| ADMINS | MANAGEMENT | UDP | 67-68 | **PERMIT** | Requêtes DHCP |
| ADMINS | MANAGEMENT | UDP | 1812-1813 | **PERMIT** | Requêtes RADIUS |
| ADMINS | MANAGEMENT | TCP/UDP | 53 | **PERMIT** | Requêtes DNS |
| ADMINS | MANAGEMENT | TCP | 22, 443 | **PERMIT** | Administration équipements + serveurs |
| ADMINS | ETUDIANTS | TCP | 22, 3389 | **PERMIT** | Dépannage |
| ADMINS | PROFS | TCP | 22, 3389 | **PERMIT** | Dépannage |
| ADMINS | GUESTS | ANY | ANY | **DENY** | Isolation admins ↔ invités |
| ADMINS | Internet | TCP | 80, 443 | **PERMIT** | Accès web |
| **GUESTS (40) → Autres VLANs** |
| GUESTS | MANAGEMENT | UDP | 67-68 | **PERMIT** | Requêtes DHCP |
| GUESTS | MANAGEMENT | TCP/UDP | 53 | **DENY** | DNS public uniquement |
| GUESTS | ETUDIANTS | ANY | ANY | **DENY** | Isolation totale |
| GUESTS | PROFS | ANY | ANY | **DENY** | Isolation totale |
| GUESTS | ADMINS | ANY | ANY | **DENY** | Isolation totale |
| GUESTS | Internet | TCP | 80, 443 | **PERMIT** | Accès web uniquement |
| **MANAGEMENT (99) → Autres VLANs** |
| MANAGEMENT | 10/20/30 | UDP | 67-68 | **PERMIT** | Réponses DHCP |
| MANAGEMENT | 10/20/30 | UDP | 1812-1813 | **PERMIT** | Réponses RADIUS |
| MANAGEMENT | ANY | ANY | ANY | **DENY** | Isolation management (sauf réponses) |

### 3.4 Architecture Wi-Fi avec 802.1X

```
┌─────────────────┐
│   Utilisateur   │
│   (Supplicant)  │
└────────┬────────┘
         │ 1. Demande de connexion
         ▼
┌─────────────────┐
│  Borne Wi-Fi    │
│  C9105AXI-E     │  2. EAP over LAN (EAPOL)
│ (Authenticator) │──────────────────────┐
└─────────────────┘                      │
                                         ▼
                              ┌─────────────────────┐
                              │  Serveur RADIUS     │
                              │  (192.168.99.21)    │
                              │  Authentication     │
                              │  Server             │
                              └─────────────────────┘
                                         │
                              3. Validation identifiants
                                         │
                              4. VLAN Assignment dynamique
```

**IMPORTANT - Point de blocage identifié** : Les Cisco C9105AXI-E sont des **Access Points lightweight (CAPWAP)** et ne peuvent PAS fonctionner en mode autonome. Sans contrôleur (WLC), ils restent en boucle de découverte CAPWAP sans diffuser aucun SSID.

**Solution retenue : Embedded Wireless Controller (EWC)**

Flasher un des deux AP C9105AXI-E pour qu'il devienne lui-même le contrôleur embarqué. Cette solution :
- ✅ Nécessite zéro matériel supplémentaire
- ✅ Supporte jusqu'à 50 APs et 1000 clients (largement suffisant pour 15 étudiants)
- ✅ Offre toutes les fonctionnalités WLC (gestion centralisée, 802.1X, VLAN dynamique)
- ✅ Configuration accessible via GUI web (plus simple que CLI)

**Alternative étudiée** : Cisco Catalyst 9800-CL (WLC virtuel) nécessite une VM dédiée et licence eval 90 jours → rejetée pour simplicité.

**Procédure de déploiement EWC** :
1. Flasher AP #1 avec image EWC via TFTP
2. Configurer l'EWC via GUI (https://192.168.99.30)
3. Associer AP #2 au contrôleur (découverte CAPWAP automatique)

**Protocole d'authentification** : EAP-PEAP ou EAP-TTLS  
**Certificat** : Certificat auto-signé ou PKI interne (CA privée)  
**⚠️ Correction** : Let's Encrypt n'est PAS compatible avec RADIUS interne (validation HTTP-01/DNS-01 requiert exposition Internet). Pour RADIUS sur réseau privé, utiliser certificat auto-signé ou CA interne déployée via GPO.

**Source** : ANSSI Recommandations 802.1X 2020, section 4.3 - Gestion des certificats pour EAP-TLS/PEAP

**Base d'utilisateurs** : Fichier flat (`users` file FreeRADIUS) ou MySQL (scalabilité future)  
**Serveur RADIUS** : 192.168.99.21 (VLAN 99 Management)

**Format des identifiants** :
- Étudiants : `prenom.nom@etudiant.iris-nice.local` → VLAN 10
- Enseignants : `prenom.nom@prof.iris-nice.local` → VLAN 20
- Administratifs : `prenom.nom@admin.iris-nice.local` → VLAN 30

**SSID disponibles** :
- **IRIS-SECURE** : WPA3-Enterprise avec 802.1X (authentification nominative, VLAN dynamique selon profil)
- **IRIS-GUESTS** : WPA2-PSK simple (VLAN 40 fixe, Internet uniquement, isolation totale réseau interne)

---

## 4. SOLUTION TECHNIQUE RETENUE

### 4.1 Équipements et rôles

#### Switch Catalyst 2960-S (Core/Distribution)
- **Rôle** : Commutation de niveau 2, agrégation des VLANs
- **Configuration** :
  - Création des VLANs 10, 20, 30, 40, 99
  - Configuration des ports en mode Access ou Trunk
  - Activation du Spanning Tree Protocol (RSTP)
  - Sécurisation : Port Security, DHCP Snooping, Dynamic ARP Inspection
  - VLAN de management : VLAN 99

#### Routeur 1941W (Gateway)
- **Rôle** : Routage inter-VLAN (Router-on-a-Stick), ACLs, NAT vers Internet
- **Configuration** :
  - Sous-interfaces pour chaque VLAN (encapsulation 802.1Q)
  - ACLs étendues pour filtrage inter-VLAN
  - Relai DHCP vers serveur dédié (192.168.99.11)
  - NAT/PAT pour accès Internet

#### Bornes Wi-Fi C9105AXI-E
- **Rôle** : Point d'accès 802.11ax (Wi-Fi 6) avec authentification 802.1X
- **Mode de fonctionnement** : Lightweight AP (CAPWAP) avec Embedded Wireless Controller (EWC)
- **Configuration** :
  - AP #1 : Flashé en mode EWC (devient le contrôleur) - 192.168.99.30
  - AP #2 : Mode lightweight standard (associé à l'EWC) - 192.168.99.31
  - SSID 1 : `IRIS-SECURE` (WPA3-Enterprise, 802.1X/RADIUS, VLAN dynamique 10/20/30)
  - SSID 2 : `IRIS-GUESTS` (WPA2-PSK, VLAN 40 fixe)
  - Serveur RADIUS : 192.168.99.21 (VLAN 99 Management)
  - Gestion : Interface web HTTPS sur 192.168.99.30

#### Serveur RADIUS (VM Linux - FreeRADIUS)
- **Rôle** : Authentification centralisée 802.1X
- **Adresse IP** : 192.168.99.21 (VLAN 99 Management)
- **Spécifications** :
  - OS : Debian 12 ou Ubuntu Server 22.04 LTS
  - Logiciel : FreeRADIUS 3.x
  - Base utilisateurs : Fichier flat (`users`) pour phase 1, migration MySQL si scaling futur
  - Certificat : PKI interne (CA privée auto-signée, déploiement manuel ou GPO)
  - Interface de gestion : daloRADIUS (optionnel, phase 2)
- **Colocalisation** : Hébergé sur serveur unique avec DHCP (192.168.99.11) et DNS (192.168.99.53)

### 4.2 Technologies mises en œuvre

| Technologie | Description | Bénéfice |
|-------------|-------------|----------|
| VLANs 802.1Q | Segmentation logique du réseau | Isolation, sécurité, performance |
| Router-on-a-Stick | Routage inter-VLAN sur une seule interface physique | Économie de ports, simplification |
| ACLs Cisco IOS | Listes de contrôle d'accès étendues | Filtrage granulaire des flux |
| DHCP Snooping | Protection contre les serveurs DHCP malveillants | Sécurité DHCP |
| 802.1X (EAP-PEAP) | Authentification réseau individuelle | Traçabilité, sécurité Wi-Fi |
| RADIUS | Serveur d'authentification centralisé | Gestion unifiée des accès |
| WPA3-Enterprise | Chiffrement Wi-Fi niveau entreprise | Conformité sécurité |

---

## 5. LIVRABLES ATTENDUS

### 5.1 Documentation technique (Cette semaine)

#### 📄 Dossier de conception
- [ ] Note de cadrage (ce document)
- [ ] Schéma logique du réseau (format Visio/Draw.io/PDF)
- [ ] Schéma physique du réseau (baies, câblage)
- [ ] Plan d'adressage IP complet (tableau Excel/CSV)
- [ ] Matrice de flux détaillée

#### 📄 Documentation d'architecture
- [ ] Justification des choix techniques
- [ ] Analyse des risques et mesures de mitigation
- [ ] Plan de nommage (équipements, VLANs, interfaces)

### 5.2 Fichiers de configuration (20/03/2026)

#### ⚙️ Configurations Cisco IOS
- [ ] `switch-core-2960.cfg` : Configuration complète du switch principal
- [ ] `router-1941w.cfg` : Configuration complète du routeur
- [ ] `ap-c9105-base.cfg` : Configuration type d'une borne Wi-Fi
- [ ] `acl-inter-vlan.txt` : ACLs documentées avec commentaires

#### ⚙️ Configuration serveur RADIUS
- [ ] Script d'installation FreeRADIUS (bash)
- [ ] Fichier `clients.conf` (déclaration des bornes Wi-Fi)
- [ ] Fichier `users` ou dump SQL de la base utilisateurs
- [ ] Certificats SSL (auto-signés pour test)

#### ⚙️ Configuration DHCP
- [ ] Configuration serveur DHCP Linux (ISC DHCP ou Dnsmasq)
- [ ] OU configuration DHCP intégrée au routeur 1941W

### 5.3 Procédures opérationnelles (20/03/2026)

#### 📋 Guides de déploiement
- [ ] **Procédure de déploiement initial** (étapes numérotées, captures d'écran)
- [ ] **Procédure de rollback** (en cas d'échec)
- [ ] **Checklist de mise en production**

#### 📋 Guides d'administration
- [ ] **Guide d'ajout d'un utilisateur Wi-Fi** (FreeRADIUS)
- [ ] **Guide de modification d'une ACL**
- [ ] **Guide de diagnostic réseau** (commandes Cisco essentielles)
- [ ] **Commandes de sauvegarde** (`copy running-config startup-config`, etc.)

#### 📋 Guide de maintenance
- [ ] **Procédure de sauvegarde quotidienne des configurations**
- [ ] **Procédure de monitoring** (journaux syslog, SNMP)
- [ ] **Procédure de restauration d'urgence**
- [ ] **Matrice d'escalade** (contacts support Cisco, prestataires)

### 5.4 Recette et validation (20/03/2026)

#### ✅ Plan de tests
- [ ] **Test 1** : Connectivité intra-VLAN (ping entre 2 machines VLAN 10 ETUDIANTS)
- [ ] **Test 2** : Isolation inter-VLAN (ping refusé VLAN 10 ETUDIANTS → VLAN 20 PROFS)
- [ ] **Test 3** : Accès services (VLAN 10 → VLAN 99 ports DHCP/DNS/RADIUS)
- [ ] **Test 4** : Authentification Wi-Fi 802.1X (utilisateur étudiant → VLAN 10)
- [ ] **Test 5** : Rejet d'un utilisateur non autorisé (identifiants invalides)
- [ ] **Test 6** : Attribution DHCP correcte par VLAN (10, 20, 30, 40)
- [ ] **Test 7** : Respect des ACLs (matrice de flux)
- [ ] **Test 8** : Accès Internet depuis chaque VLAN autorisé
- [ ] **Test 9** : Isolation GUESTS (VLAN 40 → réseau interne bloqué)
- [ ] **Test 10** : Performance Wi-Fi (débit, latence)

#### ✅ Procès-Verbal de Recette
- [ ] Tableau des résultats de tests (Conforme/Non-conforme)
- [ ] Captures d'écran des tests réussis
- [ ] Liste des anomalies résiduelles et plan de correction
- [ ] Validation signée par le Responsable Technique Yan

### 5.5 Annexes

- [ ] Inventaire matériel détaillé (numéros de série, versions IOS)
- [ ] Glossaire technique
- [ ] Bibliographie et références documentaires (Cisco.com, RFCs)
- [ ] Justificatifs de licences logicielles (FreeRADIUS GPL, etc.)

---

## 6. PLANNING PRÉVISIONNEL

### 6.1 Macro-planning

| Phase | Description | Durée | Échéance |
|-------|-------------|-------|----------|
| **Phase 1** | Conception et documentation | 3 jours | **Semaine en cours** |
| **Phase 2** | Configuration des équipements | 5 jours | J+5 |
| **Phase 3** | Tests unitaires par VLAN | 2 jours | J+7 |
| **Phase 4** | Déploiement RADIUS et Wi-Fi | 3 jours | J+10 |
| **Phase 5** | Tests d'intégration | 2 jours | J+12 |
| **Phase 6** | Recette et corrections | 3 jours | J+15 |
| **Phase 7** | Documentation finale | 2 jours | **20/03/2026** |

### 6.2 Jalons clés

- **J+0** : Livraison de la proposition technique (cette semaine)
- **J+5** : Configuration réseau de base opérationnelle (VLANs + routage)
- **J+10** : Wi-Fi sécurisé 802.1X fonctionnel
- **J+15** : Recette validée
- **J+17** : **Livraison finale complète** (20/03/2026)

---

## 7. GESTION DES RISQUES

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Incompatibilité version IOS Cisco | Moyenne | Élevé | Vérifier versions IOS avant config, upgrade si nécessaire |
| Certificat SSL non accepté par clients | Élevée | Moyen | Fournir procédure d'installation certificat CA sur postes |
| Coupure réseau pendant bascule | Élevée | Critique | Planifier intervention hors heures de cours |
| Performances Wi-Fi dégradées | Faible | Moyen | Site survey préalable, réglage puissance TX |
| Authentification RADIUS défaillante | Moyenne | Élevé | Prévoir SSID de secours en WPA2-PSK pour debug |
| Perte de configuration switch | Faible | Critique | Sauvegarde quotidienne automatisée (TFTP/SCP) |

---

## 8. CRITÈRES DE SUCCÈS

Le projet sera considéré comme **réussi** si :

1. ✅ **Segmentation fonctionnelle** : Les 5 VLANs sont opérationnels et isolés
2. ✅ **Routage sélectif** : La matrice de flux est appliquée et respectée (tests ACL concluants)
3. ✅ **DHCP par VLAN** : Chaque VLAN attribue une IP dans la bonne plage
4. ✅ **Wi-Fi sécurisé** : Authentification 802.1X fonctionnelle avec au moins 5 utilisateurs tests
5. ✅ **Traçabilité** : Les logs RADIUS permettent d'identifier qui se connecte, quand, depuis où
6. ✅ **Maintenabilité** : Le responsable technique peut ajouter un utilisateur en < 5 minutes
7. ✅ **Documentation** : Un technicien tiers peut reproduire la configuration en suivant les procédures
8. ✅ **Performance** : Pas de dégradation de performance réseau par rapport à la situation initiale
9. ✅ **Validation officielle** : PV de recette signé par le Responsable Technique

---

## 9. EQUIPE PROJET

| Rôle | Nom | Responsabilités |
|------|-----|-----------------|
| **Responsable Technique** | Yan | Validation architecture, recette finale |
| **Chef de Projet** | Rémi BEARS | Pilotage, coordination, livrables |
| **Architecte Réseau** | Rémi BEARS | Conception VLANs, ACLs, schémas |
| **Intégrateur Cisco** | Rémi BEARS | Configuration switches/routeurs/AP |
| **Administrateur Systèmes** | Rémi BEARS | Installation serveur RADIUS, DHCP |
| **Testeur** | Rémi BEARS | Exécution plan de tests, PV recette |

---

## 10. BUDGET PRÉVISIONNEL

### 10.1 Coûts matériels

| Poste | Quantité | Coût unitaire | Total | Statut |
|-------|----------|---------------|-------|--------|
| Switch Cisco Catalyst 2960-S | 1 | 600 € | 600 € | ✅ Déjà acquis et racké |
| Routeur Cisco 1941W | 1 | 400 € | 400 € | ✅ Déjà acquis et racké |
| Bornes Wi-Fi C9105AXI-E | 2 | 500 € | 1 000 € | ✅ Déjà acquises et installées |
| Serveur réseau (DHCP/RADIUS) | 1 | 900 € | 900 € | ✅ Déjà acquis |
| Baie réseau 12U | 1 | 350 € | 350 € | ⏳ À prévoir |
| Onduleur (protection électrique) | 1 | 250 € | 250 € | ⏳ À prévoir |
| **TOTAL MATÉRIEL EXISTANT** | | | **2 900 €** | ✅ Acquis |
| **TOTAL INVESTISSEMENT RESTANT** | | | **600 €** | ⏳ À prévoir |
| **VALEUR TOTALE INFRASTRUCTURE** | | | **3 500 €** | |

### 10.2 Coûts logiciels

| Poste | Licence | Coût |
|-------|---------|------|
| Cisco IOS | Inclus avec matériel | 0 € |
| FreeRADIUS | GPL (Open Source) | 0 € |
| Debian/Ubuntu Server | Open Source | 0 € |
| daloRADIUS (optionnel) | GPL | 0 € |
| **TOTAL LOGICIEL** | | **0 €** |

### 10.3 Coûts de main d'œuvre

Réalisation dans le cadre du **BTS SIO - Réalisation Professionnelle** (pas de facturation).

**Budget total du projet : 0 €** (équipements déjà acquis, logiciels open source, réalisation étudiante)

---

## 11. INDICATEURS DE PERFORMANCE (KPI)

| KPI | Cible | Méthode de mesure |
|-----|-------|-------------------|
| Taux de disponibilité réseau | > 99% | Monitoring uptime sur 30 jours |
| Temps moyen d'authentification Wi-Fi | < 3 secondes | Mesure client → RADIUS → autorisation |
| Taux de succès authentification | > 95% | Logs RADIUS (rejets légitimes exclus) |
| Temps d'ajout d'un nouvel utilisateur | < 5 minutes | Chronométrage procédure |
| Nombre d'incidents de sécurité (6 mois) | 0 | Logs IDS/IPS, incidents déclarés |
| Taux de conformité matrice de flux | 100% | Audit ACLs trimestriel |

---

## 12. COMMUNICATION ET REPORTING

### 12.1 Instances de pilotage

- **Point quotidien** (stand-up) : 15 min, équipe projet
- **Comité de pilotage** : 1x/semaine, avec Yan (Responsable Technique)
- **Recette intermédiaire** : J+10 (Wi-Fi fonctionnel)
- **Recette finale** : 20/03/2026

### 12.2 Outils de suivi

- **Gestion de projet** : Trello / Notion / Gantt Excel
- **Documentation collaborative** : Google Docs / Markdown + Git
- **Versionning configurations** : Git (dépôt privé école)
- **Communication** : Email + Teams/Slack

---

## 13. CLAUSES CONTRACTUELLES

### 13.1 Propriété intellectuelle

Les configurations, procédures et documentations produites dans le cadre de ce projet sont la propriété de l'**École IRIS Nice - Mediaschool**.

### 13.2 Confidentialité

Les étudiants réalisateurs s'engagent à ne pas diffuser publiquement :
- Les plans d'adressage IP réels
- Les configurations complètes avec mots de passe
- Les noms/identifiants des utilisateurs réels

Une version anonymisée pourra être utilisée pour le dossier de BTS SIO.

### 13.3 Garantie et maintenance

- **Garantie** : 1 mois après recette (correction des bugs de configuration)
- **Maintenance** : Transfert de compétences au Responsable Technique Yan
- **Support** : Documentation exhaustive fournie (guides d'administration)

---

## 14. VALIDATION ET APPROBATION

### 14.1 Approbation de la note de cadrage

| Partie | Nom | Fonction | Date | Signature |
|--------|-----|----------|------|-----------|
| **Client** | Yan | Responsable Technique IRIS Nice | 25/03/2026 | |
| **Réalisateur** | Rémi BEARS | Étudiant BTS SIO SISR | 25/03/2026 | |
| **Tuteur Pédagogique** | [Nom Formateur] | Enseignant BTS SIO | ../../2026 | |

---

## 15. ANNEXES

### Annexe A : Glossaire

- **802.1Q** : Protocole de tagging VLAN sur Ethernet
- **802.1X** : Protocole d'authentification réseau basé sur EAP
- **ACL** : Access Control List (liste de contrôle d'accès)
- **DHCP Snooping** : Mécanisme de sécurité contre les serveurs DHCP malveillants
- **EAP-PEAP** : Protected Extensible Authentication Protocol
- **RADIUS** : Remote Authentication Dial-In User Service
- **Router-on-a-Stick** : Configuration de routage inter-VLAN avec une seule interface physique
- **RSTP** : Rapid Spanning Tree Protocol
- **WPA3-Enterprise** : Wi-Fi Protected Access 3 mode entreprise

### Annexe B : Références documentaires

- Cisco IOS Configuration Guide, Release 15.x
- RFC 3580 : IEEE 802.1X Remote Authentication Dial In User Service (RADIUS)
- RFC 5216 : The EAP-TLS Authentication Protocol
- FreeRADIUS Documentation : https://freeradius.org/documentation/
- ANSSI - Recommandations de sécurité Wi-Fi (2013)

### Annexe C : Contacts utiles

| Entité | Contact | Téléphone | Email |
|--------|---------|-----------|-------|
| Support Cisco TAC | - | - | https://www.cisco.com/c/en/us/support/ |
| Responsable Technique | Yan | - | yan@iris-nice.fr |
| Fournisseur équipements | [Nom] | - | - |

---

## 16. HISTORIQUE DES VERSIONS

| Version | Date | Auteur | Modifications |
|---------|------|--------|---------------|
| 1.0 | 25/03/2026 | Rémi BEARS | Création initiale de la note de cadrage |
| 1.1 | 25/03/2026 | Rémi BEARS | Mise à jour avec plan d'adressage et VLANs définitifs |
| | | | |
| | | | |

---

**FIN DE LA NOTE DE CADRAGE**

---

**Document rédigé dans le cadre du BTS SIO - Réalisation Professionnelle**  
**École IRIS Nice - Réseau Mediaschool**  
**Mars 2026**
