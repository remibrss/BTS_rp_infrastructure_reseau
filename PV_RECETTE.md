# PROCES-VERBAL DE RECETTE
## Infrastructure Reseau IRIS Nice

---

**Projet** : Infrastructure Reseau Securisee  
**Client** : Ecole IRIS Nice - Mediaschool  
**Date de recette** : ____/____/2026  
**Testeur** : Remi BEARS  
**Valideur** : Yan (Responsable Technique)  

---

## 1. OBJET DU DOCUMENT

Ce proces-verbal de recette atteste de la conformite de l'infrastructure reseau deployee par rapport aux exigences du cahier des charges. Il liste les tests realises, leurs resultats et les eventuelles reserves.

---

## 2. ENVIRONNEMENT DE TEST

### 2.1 Equipements testes

| Equipement | Modele | IP Management | Firmware |
|------------|--------|---------------|----------|
| Switch Core | Cisco Catalyst 2960-S | 192.168.99.10 | IOS 15.x |
| Routeur Gateway | Cisco 1941W | 192.168.99.20 | IOS 15.x |
| AP #1 (EWC) | Cisco C9105AXI-E | 192.168.99.30 | IOS-XE 17.9.x |
| AP #2 | Cisco C9105AXI-E | 192.168.99.31 | IOS-XE 17.9.x |
| Serveur DHCP | Linux Debian 12 | 192.168.99.11 | - |
| Serveur RADIUS | Linux Debian 12 | 192.168.99.21 | FreeRADIUS 3.x |

### 2.2 VLANs configures

| VLAN | Nom | Reseau | Status config |
|------|-----|--------|---------------|
| 10 | ETUDIANTS | 192.168.10.0/24 | [ ] OK  [ ] KO |
| 20 | PROFS | 192.168.20.0/24 | [ ] OK  [ ] KO |
| 30 | ADMINS | 192.168.30.0/24 | [ ] OK  [ ] KO |
| 40 | GUESTS | 192.168.40.0/24 | [ ] OK  [ ] KO |
| 99 | MANAGEMENT | 192.168.99.0/24 | [ ] OK  [ ] KO |

---

## 3. TESTS DE CONNECTIVITE

### 3.1 Test 1 : Connectivite intra-VLAN

**Objectif** : Verifier que deux machines du meme VLAN peuvent communiquer.

| Test | Commande | Resultat attendu | Resultat | Status |
|------|----------|------------------|----------|--------|
| T1.1 | `ping 192.168.10.x` (VLAN 10 vers VLAN 10) | Reponse OK | _________ | [ ] OK [ ] KO |
| T1.2 | `ping 192.168.20.x` (VLAN 20 vers VLAN 20) | Reponse OK | _________ | [ ] OK [ ] KO |
| T1.3 | `ping 192.168.30.x` (VLAN 30 vers VLAN 30) | Reponse OK | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

### 3.2 Test 2 : Isolation inter-VLAN (sans ACL specifique)

**Objectif** : Verifier que les VLANs sont isoles par defaut (pas de communication directe).

| Test | Commande | Resultat attendu | Resultat | Status |
|------|----------|------------------|----------|--------|
| T2.1 | VLAN 10 ping VLAN 20 (poste etudiant) | Timeout/Blocked | _________ | [ ] OK [ ] KO |
| T2.2 | VLAN 10 ping VLAN 30 (poste etudiant) | Timeout/Blocked | _________ | [ ] OK [ ] KO |
| T2.3 | VLAN 40 ping VLAN 10 (poste guest) | Timeout/Blocked | _________ | [ ] OK [ ] KO |
| T2.4 | VLAN 40 ping VLAN 99 (services sauf DHCP) | Timeout/Blocked | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

### 3.3 Test 3 : Acces aux services (DHCP/DNS/RADIUS)

**Objectif** : Verifier que tous les VLANs accedent aux services autorises.

| Test | Commande | Resultat attendu | Resultat | Status |
|------|----------|------------------|----------|--------|
| T3.1 | VLAN 10 -> DHCP (renouvellement IP) | IP obtenue 192.168.10.x | _________ | [ ] OK [ ] KO |
| T3.2 | VLAN 10 -> DNS (`nslookup google.com`) | Resolution OK | _________ | [ ] OK [ ] KO |
| T3.3 | VLAN 20 -> DHCP (renouvellement IP) | IP obtenue 192.168.20.x | _________ | [ ] OK [ ] KO |
| T3.4 | VLAN 30 -> DHCP (renouvellement IP) | IP obtenue 192.168.30.x | _________ | [ ] OK [ ] KO |
| T3.5 | VLAN 40 -> DHCP (renouvellement IP) | IP obtenue 192.168.40.x | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

### 3.4 Test 4 : Acces Internet (NAT)

**Objectif** : Verifier que tous les VLANs autorises accedent a Internet via NAT.

| Test | Commande | Resultat attendu | Resultat | Status |
|------|----------|------------------|----------|--------|
| T4.1 | VLAN 10 `ping 8.8.8.8` | Reponse OK | _________ | [ ] OK [ ] KO |
| T4.2 | VLAN 10 `curl https://google.com` | Page OK | _________ | [ ] OK [ ] KO |
| T4.3 | VLAN 20 `ping 8.8.8.8` | Reponse OK | _________ | [ ] OK [ ] KO |
| T4.4 | VLAN 30 `ping 8.8.8.8` | Reponse OK | _________ | [ ] OK [ ] KO |
| T4.5 | VLAN 40 `ping 8.8.8.8` | Reponse OK | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

## 4. TESTS D'AUTHENTIFICATION WI-FI

### 4.1 Test 5 : Authentification 802.1X reussie

**Objectif** : Verifier qu'un utilisateur valide peut se connecter au SSID IRIS-SECURE.

| Test | Action | Resultat attendu | Resultat | Status |
|------|--------|------------------|----------|--------|
| T5.1 | Connexion etudiant (remi.bears@etudiant...) | Connecte VLAN 10 | _________ | [ ] OK [ ] KO |
| T5.2 | Verification IP obtenue | 192.168.10.x | _________ | [ ] OK [ ] KO |
| T5.3 | Connexion prof (yan.prof@prof...) | Connecte VLAN 20 | _________ | [ ] OK [ ] KO |
| T5.4 | Verification IP obtenue | 192.168.20.x | _________ | [ ] OK [ ] KO |
| T5.5 | Connexion admin (sophie.secretariat@admin...) | Connecte VLAN 30 | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

### 4.2 Test 6 : Rejet utilisateur invalide

**Objectif** : Verifier qu'un utilisateur avec mauvais identifiants est rejete.

| Test | Action | Resultat attendu | Resultat | Status |
|------|--------|------------------|----------|--------|
| T6.1 | Connexion avec mauvais password | Rejet (Access-Reject) | _________ | [ ] OK [ ] KO |
| T6.2 | Connexion avec user inexistant | Rejet (Access-Reject) | _________ | [ ] OK [ ] KO |
| T6.3 | Verification log RADIUS | Tentative loguee | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

### 4.3 Test 7 : SSID GUESTS (WPA2-PSK)

**Objectif** : Verifier que le reseau invite fonctionne et est isole.

| Test | Action | Resultat attendu | Resultat | Status |
|------|--------|------------------|----------|--------|
| T7.1 | Connexion au SSID IRIS-GUESTS (PSK) | Connecte | _________ | [ ] OK [ ] KO |
| T7.2 | IP obtenue | 192.168.40.x | _________ | [ ] OK [ ] KO |
| T7.3 | Acces Internet | OK | _________ | [ ] OK [ ] KO |
| T7.4 | Ping vers 192.168.10.1 | Timeout/Blocked | _________ | [ ] OK [ ] KO |
| T7.5 | Ping vers 192.168.99.21 (RADIUS) | Timeout/Blocked | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

## 5. TESTS DE SECURITE

### 5.1 Test 8 : Port Security

**Objectif** : Verifier que le port security est actif sur le switch.

| Test | Commande | Resultat attendu | Resultat | Status |
|------|----------|------------------|----------|--------|
| T8.1 | `show port-security` | Ports secures actifs | _________ | [ ] OK [ ] KO |
| T8.2 | `show port-security interface fa0/1` | Max MAC = 2 | _________ | [ ] OK [ ] KO |
| T8.3 | Ajout 3eme MAC sur port | Violation logged | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

### 5.2 Test 9 : DHCP Snooping

**Objectif** : Verifier que le DHCP snooping protege contre les serveurs DHCP malveillants.

| Test | Commande | Resultat attendu | Resultat | Status |
|------|----------|------------------|----------|--------|
| T9.1 | `show ip dhcp snooping` | Actif sur VLANs 10,20,30,40 | _________ | [ ] OK [ ] KO |
| T9.2 | DHCP rogue sur port access | Bloque | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

### 5.3 Test 10 : ACLs administration

**Objectif** : Verifier que seul le VLAN ADMINS peut administrer les equipements.

| Test | Action | Resultat attendu | Resultat | Status |
|------|--------|------------------|----------|--------|
| T10.1 | SSH depuis VLAN 10 vers switch | Refuse | _________ | [ ] OK [ ] KO |
| T10.2 | SSH depuis VLAN 30 vers switch | Accepte | _________ | [ ] OK [ ] KO |
| T10.3 | HTTPS vers EWC depuis VLAN 10 | Refuse | _________ | [ ] OK [ ] KO |
| T10.4 | HTTPS vers EWC depuis VLAN 30 | Accepte | _________ | [ ] OK [ ] KO |

**Observations** : _______________________________________________________________

---

## 6. SYNTHESE DES RESULTATS

### 6.1 Tableau recapitulatif

| Categorie | Tests OK | Tests KO | Taux reussite |
|-----------|----------|----------|---------------|
| Connectivite intra-VLAN | ___/3 | ___/3 | ___% |
| Isolation inter-VLAN | ___/4 | ___/4 | ___% |
| Acces services | ___/5 | ___/5 | ___% |
| Acces Internet | ___/5 | ___/5 | ___% |
| Auth 802.1X reussie | ___/5 | ___/5 | ___% |
| Rejet invalide | ___/3 | ___/3 | ___% |
| SSID Guests | ___/5 | ___/5 | ___% |
| Port Security | ___/3 | ___/3 | ___% |
| DHCP Snooping | ___/2 | ___/2 | ___% |
| ACLs admin | ___/4 | ___/4 | ___% |
| **TOTAL** | **___/39** | **___/39** | **___%** |

### 6.2 Anomalies detectees

| N° | Description anomalie | Severite | Action corrective | Status |
|----|---------------------|----------|-------------------|--------|
| A1 | _________________________ | Critique/Majeure/Mineure | _____________ | [ ] Corrige |
| A2 | _________________________ | Critique/Majeure/Mineure | _____________ | [ ] Corrige |
| A3 | _________________________ | Critique/Majeure/Mineure | _____________ | [ ] Corrige |

---

## 7. DECISION DE RECETTE

### 7.1 Verdict

[ ] **RECETTE ACCEPTEE SANS RESERVE**
    L'infrastructure est conforme au cahier des charges.

[ ] **RECETTE ACCEPTEE AVEC RESERVES**
    L'infrastructure est conforme mais des anomalies mineures subsistent.
    Delai correction : _______________

[ ] **RECETTE REFUSEE**
    L'infrastructure n'est pas conforme. Anomalies critiques a corriger.
    Delai re-test : _______________

### 7.2 Observations du valideur

_____________________________________________________________________________
_____________________________________________________________________________
_____________________________________________________________________________

---

## 8. SIGNATURES

| Role | Nom | Date | Signature |
|------|-----|------|-----------|
| Testeur | Remi BEARS | ___/___/2026 | _________________ |
| Valideur | Yan | ___/___/2026 | _________________ |

---

## 9. ANNEXES

### 9.1 Captures d'ecran

- [ ] Capture `show vlan brief` (switch)
- [ ] Capture `show ip interface brief` (routeur)
- [ ] Capture `show access-lists` (routeur)
- [ ] Capture connexion Wi-Fi 802.1X reussie
- [ ] Capture log RADIUS (authentification)

### 9.2 Fichiers joints

- [ ] config_switch_2960s.txt
- [ ] config_routeur_1941w.txt
- [ ] /etc/dhcp/dhcpd.conf
- [ ] /etc/freeradius/3.0/clients.conf
- [ ] /etc/freeradius/3.0/users

---

**Document genere le** : Mars 2026  
**Version** : 1.0
