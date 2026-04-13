# PROCEDURES DE MAINTENANCE ET SAUVEGARDE
## Infrastructure Reseau IRIS Nice

---

**Projet** : Infrastructure Reseau Securisee  
**Date** : Mars 2026  
**Auteur** : Remi BEARS - BTS SIO SISR  
**Destinataire** : Yan (Responsable Technique)  

---

## 1. OBJECTIF

Ce document decrit les procedures de maintenance quotidienne, les sauvegardes de configurations et les actions de depannage courant pour l'infrastructure reseau IRIS Nice.

**Public cible** : Responsable technique unique, capable d'executer ces procedures sans intervention externe.

---

## 2. INVENTAIRE DES EQUIPEMENTS

| Equipement | IP | Acces | Credentials |
|------------|-----|-------|-------------|
| Switch 2960-S | 192.168.99.10 | SSH / Console | admin / [voir coffre] |
| Routeur 1941W | 192.168.99.20 | SSH / Console | admin / [voir coffre] |
| EWC (AP #1) | 192.168.99.30 | HTTPS / SSH | admin / [voir coffre] |
| AP #2 | 192.168.99.31 | Via EWC | - |
| Serveur DHCP | 192.168.99.11 | SSH | admin / [voir coffre] |
| Serveur RADIUS | 192.168.99.21 | SSH | admin / [voir coffre] |
| Serveur DNS | 192.168.99.53 | SSH | admin / [voir coffre] |
| Monitoring | 192.168.99.100 | HTTPS / SSH | admin / [voir coffre] |

---

## 3. SAUVEGARDES

### 3.1 Frequence recommandee

| Element | Frequence | Retention | Methode |
|---------|-----------|-----------|---------|
| Config switch | Hebdomadaire + apres modif | 4 versions | TFTP |
| Config routeur | Hebdomadaire + apres modif | 4 versions | TFTP |
| Config EWC | Hebdomadaire + apres modif | 4 versions | GUI export |
| dhcpd.conf | Hebdomadaire | 4 versions | cp + tar |
| FreeRADIUS (users, clients.conf) | Hebdomadaire | 4 versions | cp + tar |

### 3.2 Serveur de sauvegarde

| Parametre | Valeur |
|-----------|--------|
| Serveur TFTP | 192.168.99.100 (monitoring) |
| Repertoire | /srv/tftp/backups/ |
| Convention nommage | `equipement_YYYYMMDD.cfg` |

### 3.3 Procedure sauvegarde Switch

```bash
# Connexion SSH au switch
ssh admin@192.168.99.10

# Sauvegarder vers TFTP
SW-IRIS-CORE# copy running-config tftp://192.168.99.100/backups/switch_$(date +%Y%m%d).cfg

# Ou sauvegarde locale
SW-IRIS-CORE# copy running-config startup-config
SW-IRIS-CORE# show running-config | redirect tftp://192.168.99.100/backups/switch_latest.cfg
```

### 3.4 Procedure sauvegarde Routeur

```bash
# Connexion SSH au routeur
ssh admin@192.168.99.20

# Sauvegarder vers TFTP
RT-IRIS-GW# copy running-config tftp://192.168.99.100/backups/routeur_$(date +%Y%m%d).cfg

# Sauvegarde locale
RT-IRIS-GW# copy running-config startup-config
```

### 3.5 Procedure sauvegarde EWC

**Via GUI** :
1. Acceder a https://192.168.99.30
2. Administration > Management > Backup & Restore
3. Cliquer "Backup"
4. Telecharger le fichier `ewc_backup_YYYYMMDD.tar.gz`
5. Copier vers `/srv/tftp/backups/`

**Via CLI** :
```bash
EWC# copy running-config tftp://192.168.99.100/backups/ewc_$(date +%Y%m%d).cfg
```

### 3.6 Procedure sauvegarde serveurs Linux

```bash
# Sur le serveur de monitoring (192.168.99.100)

# Creer le script de sauvegarde
sudo nano /opt/scripts/backup_configs.sh
```

**Contenu du script** :
```bash
#!/bin/bash
# Script de sauvegarde des configurations serveurs
# A executer hebdomadairement via cron

DATE=$(date +%Y%m%d)
BACKUP_DIR="/srv/backups/configs"
mkdir -p $BACKUP_DIR

# Sauvegarde DHCP
scp admin@192.168.99.11:/etc/dhcp/dhcpd.conf $BACKUP_DIR/dhcpd_$DATE.conf

# Sauvegarde FreeRADIUS
scp admin@192.168.99.21:/etc/freeradius/3.0/clients.conf $BACKUP_DIR/radius_clients_$DATE.conf
scp admin@192.168.99.21:/etc/freeradius/3.0/users $BACKUP_DIR/radius_users_$DATE.conf

# Compression
tar -czf $BACKUP_DIR/backup_$DATE.tar.gz $BACKUP_DIR/*_$DATE.*

# Rotation (garder 4 versions)
find $BACKUP_DIR -name "backup_*.tar.gz" -mtime +28 -delete

echo "Sauvegarde terminee : $DATE"
```

```bash
# Rendre executable
sudo chmod +x /opt/scripts/backup_configs.sh

# Ajouter au cron (tous les dimanches a 2h)
sudo crontab -e
# Ajouter : 0 2 * * 0 /opt/scripts/backup_configs.sh >> /var/log/backup.log 2>&1
```

---

## 4. RESTAURATION

### 4.1 Restauration config Switch

```bash
# Connexion SSH
ssh admin@192.168.99.10

# Restaurer depuis TFTP
SW-IRIS-CORE# copy tftp://192.168.99.100/backups/switch_20260315.cfg running-config

# Sauvegarder en NVRAM
SW-IRIS-CORE# copy running-config startup-config

# Redemarrer si necessaire
SW-IRIS-CORE# reload
```

### 4.2 Restauration config Routeur

```bash
ssh admin@192.168.99.20

RT-IRIS-GW# copy tftp://192.168.99.100/backups/routeur_20260315.cfg running-config
RT-IRIS-GW# copy running-config startup-config
RT-IRIS-GW# reload
```

### 4.3 Restauration EWC

**Via GUI** :
1. Acceder a https://192.168.99.30
2. Administration > Management > Backup & Restore
3. Cliquer "Restore"
4. Selectionner le fichier `ewc_backup_YYYYMMDD.tar.gz`
5. Attendre le redemarrage

### 4.4 Restauration DHCP

```bash
ssh admin@192.168.99.11

# Restaurer le fichier
sudo cp /srv/backups/configs/dhcpd_20260315.conf /etc/dhcp/dhcpd.conf

# Verifier la syntaxe
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

# Redemarrer le service
sudo systemctl restart isc-dhcp-server
```

### 4.5 Restauration FreeRADIUS

```bash
ssh admin@192.168.99.21

# Restaurer les fichiers
sudo cp /srv/backups/configs/radius_clients_20260315.conf /etc/freeradius/3.0/clients.conf
sudo cp /srv/backups/configs/radius_users_20260315.conf /etc/freeradius/3.0/users

# Verifier les permissions
sudo chown freerad:freerad /etc/freeradius/3.0/clients.conf
sudo chown freerad:freerad /etc/freeradius/3.0/users

# Redemarrer
sudo systemctl restart freeradius
```

---

## 5. MAINTENANCE QUOTIDIENNE

### 5.1 Checklist journaliere (5 min)

| Verification | Commande/Action | OK |
|--------------|-----------------|-----|
| Switch accessible | `ping 192.168.99.10` | [ ] |
| Routeur accessible | `ping 192.168.99.20` | [ ] |
| EWC accessible | `ping 192.168.99.30` | [ ] |
| Internet fonctionnel | `ping 8.8.8.8` depuis VLAN 10 | [ ] |
| Wi-Fi diffuse | SSID IRIS-SECURE visible | [ ] |
| Pas d'alerte monitoring | Dashboard Zabbix/Nagios | [ ] |

### 5.2 Checklist hebdomadaire (15 min)

| Verification | Commande/Action | OK |
|--------------|-----------------|-----|
| Sauvegardes executees | Verifier `/srv/backups/` | [ ] |
| Espace disque serveurs | `df -h` sur chaque serveur | [ ] |
| Logs RADIUS | `grep -i error /var/log/freeradius/` | [ ] |
| Baux DHCP | `cat /var/lib/dhcp/dhcpd.leases` | [ ] |
| Port security violations | `show port-security` sur switch | [ ] |

### 5.3 Checklist mensuelle (30 min)

| Verification | Commande/Action | OK |
|--------------|-----------------|-----|
| Mises a jour securite | `apt update && apt upgrade` | [ ] |
| Certificats RADIUS | Verifier date expiration | [ ] |
| Mots de passe | Rotation si politique l'exige | [ ] |
| Test restauration | Restaurer config en lab | [ ] |
| Documentation a jour | Verifier schemas/procedures | [ ] |

---

## 6. DEPANNAGE COURANT

### 6.1 Pas d'IP obtenue (DHCP)

```bash
# 1. Verifier le service DHCP
ssh admin@192.168.99.11
sudo systemctl status isc-dhcp-server

# 2. Verifier les logs
sudo tail -50 /var/log/syslog | grep dhcp

# 3. Verifier le relay sur routeur
ssh admin@192.168.99.20
RT-IRIS-GW# show ip interface brief
RT-IRIS-GW# show running-config | include helper

# 4. Verifier DHCP snooping sur switch
ssh admin@192.168.99.10
SW-IRIS-CORE# show ip dhcp snooping
```

### 6.2 Wi-Fi ne connecte pas (802.1X)

```bash
# 1. Verifier le service RADIUS
ssh admin@192.168.99.21
sudo systemctl status freeradius

# 2. Tester l'authentification
radtest testuser testpass localhost 0 testing123

# 3. Verifier les logs en temps reel
sudo tail -f /var/log/freeradius/radius.log

# 4. Verifier la connectivite EWC -> RADIUS
# Sur EWC CLI :
ping 192.168.99.21
test aaa radius server RADIUS-IRIS username testuser password testpass
```

### 6.3 Pas d'acces Internet

```bash
# 1. Verifier NAT sur routeur
ssh admin@192.168.99.20
RT-IRIS-GW# show ip nat translations
RT-IRIS-GW# show ip nat statistics

# 2. Verifier interface WAN
RT-IRIS-GW# show ip interface brief
RT-IRIS-GW# ping 8.8.8.8

# 3. Verifier ACLs
RT-IRIS-GW# show access-lists
```

### 6.4 VLAN non accessible

```bash
# 1. Verifier les VLANs sur switch
ssh admin@192.168.99.10
SW-IRIS-CORE# show vlan brief
SW-IRIS-CORE# show interfaces trunk

# 2. Verifier le port du poste
SW-IRIS-CORE# show interfaces fa0/X switchport

# 3. Verifier sous-interface routeur
ssh admin@192.168.99.20
RT-IRIS-GW# show ip interface brief
RT-IRIS-GW# show running-config interface gi0/0.XX
```

---

## 7. CONTACTS D'ESCALADE

| Niveau | Contact | Telephone | Email | Delai |
|--------|---------|-----------|-------|-------|
| N1 | Yan (Responsable Technique) | _________ | yan@iris-nice.fr | Immediat |
| N2 | Support Cisco (contrat) | _________ | _________ | 4h ouvrees |
| N3 | Prestataire reseau | _________ | _________ | 24h |

---

## 8. COMMANDES CISCO ESSENTIELLES

### 8.1 Switch

```
show vlan brief                    # Liste des VLANs
show interfaces trunk              # Ports trunk
show interfaces status             # Etat des ports
show port-security                 # Securite des ports
show ip dhcp snooping              # DHCP snooping
show spanning-tree summary         # STP
show running-config                # Config complete
copy running-config startup-config # Sauvegarder
```

### 8.2 Routeur

```
show ip interface brief            # Interfaces et IPs
show ip route                      # Table de routage
show access-lists                  # ACLs
show ip nat translations           # Traductions NAT
show running-config                # Config complete
copy running-config startup-config # Sauvegarder
debug ip nat                       # Debug NAT (temporaire)
```

### 8.3 EWC

```
show ap summary                    # Liste des APs
show wlan summary                  # Liste des WLANs
show wireless client summary       # Clients connectes
show aaa servers                   # Serveurs RADIUS
test aaa radius ...                # Test auth RADIUS
```

---

## 9. HISTORIQUE DES INTERVENTIONS

| Date | Intervenant | Description | Duree |
|------|-------------|-------------|-------|
| ___/___/___ | ____________ | ________________________________ | _____ |
| ___/___/___ | ____________ | ________________________________ | _____ |
| ___/___/___ | ____________ | ________________________________ | _____ |

---

**Document cree le** : Mars 2026  
**Version** : 1.0  
**Prochaine revision** : ___/___/2026
