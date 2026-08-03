---
created: 03.08.2026 | 16:02
tags:
  - linux
  - securite
  - durcissement
  - audit
  - journalisation
---

# auditd (journalisation d'audit)

**auditd** enregistre au niveau du noyau les actions système critiques : modifications de fichiers sensibles, chargement de modules, changements d'heure. Contrairement aux logs applicatifs de [[Les journaux (journald & journalctl)]], cette piste d'audit résiste aux tentatives d'effacement par un attaquant — c'est l'exigence R73 de l'ANSSI-BP-028 ([[Référentiels de durcissement (CIS, ANSSI BP-028)]]).

## Architecture

| Couche | Rôle |
|---|---|
| Sous-système noyau | Génère les événements à la source (syscalls, accès fichiers) |
| Démon `auditd` (userspace) | Reçoit les événements, écrit dans `/var/log/audit/audit.log` |
| Outils (`auditctl`, `ausearch`, `aureport`) | Charger les règles, rechercher, synthétiser |

> [!warning] Le framework audit n'est pas isolé par namespace : auditd fonctionne en **VM ou machine physique**, pas dans un conteneur.

## Installation

```bash
# Debian/Ubuntu
sudo apt-get install -y auditd audispd-plugins

# RHEL/AlmaLinux/Rocky
sudo dnf install -y audit
sudo systemctl enable --now auditd

# Vérifier : enabled 1 = le noyau audite ; pid non nul = auditd tourne
sudo auditctl -s
```

## Écrire des règles

Deux formes principales :

```bash
# 1. Surveillance de fichier : -w chemin -p permissions -k clé
#    perms : r (lecture) w (écriture) x (exécution) a (attributs)
-w /etc/shadow -p wa -k identity

# 2. Appel système : -a always,exit -F arch=... -S syscall -k clé
-a always,exit -F arch=b64 -S adjtimex,settimeofday -k time-change
```

La clé `-k` est l'étiquette qui permet de retrouver les événements ensuite (`ausearch -k`).

## Jeu de règles aligné CIS

Les règles persistent dans `/etc/audit/rules.d/` (convention : `10-*.rules` pour les directives de base, `30-*.rules` pour le métier, `99-*.rules` pour le verrou). Exemple `/etc/audit/rules.d/hardening.rules` :

```bash
-D                  # repartir d'une base propre au chargement
-b 8192             # buffer noyau (éviter les pertes sous charge)
-f 1                # si saturation : 1 = consigner (2 = kernel panic, à éviter)

## Heure système (b64 ET b32 : anti-évasion des binaires 32 bits)
-a always,exit -F arch=b64 -S adjtimex,settimeofday,clock_settime -k time-change
-a always,exit -F arch=b32 -S adjtimex,settimeofday,clock_settime -k time-change
-w /etc/localtime -p wa -k time-change

## Identité : comptes, groupes, mots de passe
-w /etc/group -p wa -k identity
-w /etc/passwd -p wa -k identity
-w /etc/gshadow -p wa -k identity
-w /etc/shadow -p wa -k identity

## Élévation de privilèges
-w /etc/sudoers -p wa -k scope
-w /etc/sudoers.d/ -p wa -k scope

## Modules noyau
-a always,exit -F arch=b64 -S init_module,finit_module,delete_module -k modules
-a always,exit -F arch=b32 -S init_module,finit_module,delete_module -k modules
-w /sbin/insmod -p x -k modules
-w /sbin/modprobe -p x -k modules

## Environnement réseau
-a always,exit -F arch=b64 -S sethostname,setdomainname -k system-locale
-a always,exit -F arch=b32 -S sethostname,setdomainname -k system-locale
-w /etc/hosts -p wa -k system-locale

## Config et journaux d'audit eux-mêmes
-w /etc/audit/ -p wa -k auditconfig
-w /var/log/audit/ -p r -k auditlog

-e 2                # règles IMMUABLES jusqu'au reboot (TOUJOURS en dernier)
```

```bash
sudo augenrules --load       # charger les règles depuis rules.d/
sudo auditctl -l | wc -l     # vérifier : nombre non nul
```

> [!info] Les clés (`identity`, `scope`, `time-change`, `modules`) reprennent la nomenclature CIS, ce qui facilite le mapping avec [[Auditer un serveur (OpenSCAP, Lynis)]].

## Lire la piste d'audit

> [!warning] Le piège majeur d'ausearch
> `sudo ausearch -k identity` peut retourner `<no matches>` alors que les événements existent (faux négatif). Toujours préciser le fichier : `ausearch -if /var/log/audit/audit.log -k identity`.

```bash
# Déclencher un événement de test (modifie /etc/passwd -> clé identity)
sudo useradd demo-audit

# Rechercher avec interprétation des champs (-i)
sudo ausearch -if /var/log/audit/audit.log -k identity -i | tail

# Synthèses avec aureport
sudo aureport -if /var/log/audit/audit.log -k     # clés déclenchées
sudo aureport -if /var/log/audit/audit.log -m     # modifications de comptes
```

Champs clés d'un événement `type=SYSCALL` : `comm`/`exe` (le programme), `success` (résultat), et surtout **`AUID`** — l'utilisateur d'origine de la session, qui **persiste après `sudo`**. C'est l'AUID (pas l'uid) qui fonde l'imputabilité.

## Verrouiller en production

`-e 2` en dernière ligne rend les règles **immuables** : toute modification est refusée jusqu'au redémarrage (lui-même traçable). Protège contre un attaquant ayant obtenu root. Pour modifier : éditer `rules.d/`, puis rebooter.

## Configuration du stockage (`auditd.conf`)

```bash
max_log_file = 100                  # taille max d'un fichier (Mo)
max_log_file_action = ROTATE        # action au dépassement
space_left_action = SYSLOG          # espace faible : alerter
admin_space_left_action = ROTATE    # JAMAIS "halt" : arrêterait la machine
log_format = ENRICHED               # résout UID/GID/syscalls avant écriture (lisible hors machine, SIEM)
```

> [!warning] `admin_space_left_action = halt` **arrête le serveur** quand le disque sature — à proscrire en production. Bonne pratique : isoler `/var/log/audit/` sur une **partition dédiée** pour découpler la saturation des logs de la vie du système.

## Bonnes pratiques

- **Protéger les journaux** : `/var/log/audit/` en `0750 root:root` ; la règle `-w /var/log/audit/ -p r -k auditlog` trace toute lecture (y compris les vôtres).
- **Doubler chaque règle syscall en `arch=b32` ET `arch=b64`** : un binaire 32 bits échappe aux règles b64 seules.
- **Forwarder vers un SIEM** : `audispd-plugins`/`audisp` envoient les événements vers syslog ou un collecteur central — un root local ne peut plus effacer les traces.
- **Lier au reste du durcissement** : surveiller `/etc/sudoers*` (voir [[Déléguer & durcir sudo (sudoers)]]) et `/etc/fstab` (voir [[Durcir les points de montage (noexec, nosuid, nodev)]]).

## Cas d'usage courants

```bash
# Qui a modifié sudoers ?
ausearch -if /var/log/audit/audit.log -k scope -i

# Chargements de modules noyau (rootkits)
ausearch -if /var/log/audit/audit.log -k modules -i

# Changements d'heure (évasion temporelle)
ausearch -if /var/log/audit/audit.log -k time-change -i

# Synthèse des changements de comptes
aureport -if /var/log/audit/audit.log -m
```

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `ausearch` renvoie `<no matches>` | Fichier non précisé | Ajouter `-if /var/log/audit/audit.log` |
| Peu de règles après chargement | Erreur de syntaxe / syscall inconnu | `augenrules --load` puis `auditctl -l` |
| `lost > 0` dans `auditctl -s` | Buffer noyau saturé | Augmenter `-b` (8192+) |
| Avertissement 32/64 bit mismatch | Variante `arch=b32` manquante | L'ajouter |
| Impossible de modifier les règles | Mode immuable `-e 2` actif | Éditer `rules.d/` puis rebooter |

## Points clés

- **auditd trace au niveau noyau** : la piste résiste à l'effacement, contrairement aux logs applicatifs.
- **Règles : `-w fichier -p wa -k clé`** (fichiers) et **`-a always,exit -F arch -S syscall -k clé`** (syscalls).
- **Persistance dans `/etc/audit/rules.d/` + `augenrules --load`** ; `auditctl` seul est volatile.
- **Toujours `ausearch -if /var/log/audit/audit.log`** — sans le fichier, faux négatifs garantis.
- **Doubler b32/b64** pour chaque règle syscall, sinon les binaires 32 bits passent sous le radar.
- **`-e 2` rend les règles immuables jusqu'au reboot** : verrou anti-root en production, toujours en dernière ligne.
- **`AUID` (pas uid) pour l'imputabilité** : il survit au passage par `sudo`.
- **Partition dédiée pour `/var/log/audit` et jamais `halt` sur saturation** ; forwarder vers un SIEM.

## Liens

- [[Les journaux (journald & journalctl)]]
- [[Déléguer & durcir sudo (sudoers)]]
- [[Référentiels de durcissement (CIS, ANSSI BP-028)]]
- [[Auditer un serveur (OpenSCAP, Lynis)]]
- [[Durcir les points de montage (noexec, nosuid, nodev)]]
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [auditd : journalisation et traçabilité](https://blog.stephane-robert.info/docs/securiser/durcissement/auditd/)
