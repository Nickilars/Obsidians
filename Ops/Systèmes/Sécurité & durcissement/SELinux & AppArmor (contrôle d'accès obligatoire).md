---
created: 03.08.2026 | 15:48
tags:
  - linux
  - securite
  - durcissement
  - mac
  - selinux
  - apparmor
---

# SELinux & AppArmor (contrôle d'accès obligatoire)

Le modèle Unix classique (**DAC**) laisse le propriétaire d'un fichier décider des droits : un processus compromis hérite de tout ce que peut son compte. Le **MAC** (Mandatory Access Control) inverse la logique : une politique système, non modifiable par l'utilisateur, définit ce que chaque processus a le droit de faire — même root n'y échappe pas. SELinux et AppArmor sont les deux **LSM** (Linux Security Modules) qui l'implémentent ; ils complètent le [[Sandboxing systemd (durcir un service)]] dans la logique de [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]].

## DAC vs MAC, et le choix du LSM

- **DAC** : `rw-r--r--`, le propriétaire décide. Insuffisant seul : une faille dans nginx donne à l'attaquant tous les droits de l'utilisateur nginx.
- **MAC** : même avec des permissions Unix permissives, l'action est refusée si la politique ne l'autorise pas.
- **Un seul LSM MAC principal actif** par machine : SELinux **ou** AppArmor, jamais les deux.

| Critère | SELinux | AppArmor |
|---|---|---|
| Modèle | Étiquettes (labels) sur l'inode | Chemins de fichiers (pathname) |
| Unité | Contextes `type` + politique globale | Un profil par application |
| Granularité | Très fine (Type Enforcement, MLS) | Plus grossière mais lisible |
| Apprentissage | Raide (contextes, booléens, AVC) | Doux (profils en texte clair) |
| Robustesse | L'étiquette suit l'inode | Lien dur / bind mount / renommage peut contourner |
| Distributions | RHEL, Fedora, Rocky, Alma | Debian, Ubuntu, openSUSE |

Règle simple : **suivre le MAC natif de sa distribution**, en mode enforcing (permissive/disabled ne confinent rien). CIS et ANSSI-BP-028 exigent SELinux enforcing côté RHEL.

## SELinux

### Contextes et modes

Un contexte suit la forme `utilisateur:rôle:type:niveau`, ex. `system_u:object_r:httpd_sys_content_t:s0` — le **type** est l'élément décisif (Type Enforcement). La politique par défaut est `targeted` : seules les applications critiques (Apache, PostgreSQL, SSH...) sont confinées.

| Mode | Comportement |
|---|---|
| **Enforcing** | Bloque les violations et les journalise |
| **Permissive** | Journalise sans bloquer (tests) |
| **Disabled** | SELinux coupé |

```bash
getenforce                # mode actuel
sudo setenforce 0         # permissive jusqu'au reboot
sudo setenforce 1         # enforcing
# Permanent : /etc/selinux/config → SELINUX=enforcing, SELINUXTYPE=targeted
sestatus                  # état général
ls -Z /var/www/html       # contextes des fichiers
ps -eZ | grep httpd       # contextes des processus
```

> [!warning] Désactiver SELinux sur RHEL 9
> `SELINUX=disabled` n'est plus supporté : il faut `grubby --update-kernel ALL --args selinux=0` puis `touch /.autorelabel && reboot`. Et surtout : ne pas désactiver — corriger les contextes.

### Gérer contextes, ports et booléens

```bash
# Contexte persistant sur un chemin (LA bonne méthode)
sudo semanage fcontext -a -t httpd_sys_content_t "/data/html(/.*)?"
sudo restorecon -Rv /data/html            # appliquer les étiquettes

matchpathcon /opt/mon_site                # étiquette attendue pour un chemin
sudo chcon -t httpd_sys_content_t fichier # TEMPORAIRE — effacé au prochain relabel

# Ports non standard
sudo semanage port -a -t http_port_t -p tcp 9090   # nouveau port
sudo semanage port -m -t http_port_t -p tcp 8080   # port déjà défini → -m
semanage port -l | grep http_port_t

# Booléens (interrupteurs de politique)
getsebool -a
sudo setsebool -P httpd_can_network_connect on     # -P = persistant
```

> [!warning] chcon vs semanage
> `chcon` ne modifie que l'inode : le prochain `restorecon` ou relabel efface tout. Toujours `semanage fcontext` + `restorecon` pour du persistant.

### Diagnostiquer les refus (AVC)

Un refus AVC se lit : processus (`scontext=...httpd_t`) → action (`denied { read }`) → cible (`tcontext=...user_home_t`) → classe (`tclass=file`).

```bash
sudo ausearch -m avc --success no                       # refus AVC
sudo ausearch -m avc --input /var/log/audit/audit.log   # source explicite
cat /var/log/audit/audit.log | audit2why                # explication + pistes
cat /var/log/audit/audit.log | audit2allow -M monmodule # module d'exception
sudo semodule -i monmodule.pp                           # installer (DERNIER recours)
sealert -a /var/log/audit/audit.log                     # analyse (setroubleshoot-server)
```

> [!tip] `dmesg | grep denied` ne remonte rien quand auditd tourne — utilisez `ausearch`. Et `audit2allow` vient en dernier, après vérification des étiquettes puis des booléens.

### Cas pratique : nginx sur /data/html

```bash
mkdir -p /data/html && echo "<h1>Test</h1>" > /data/html/index.html
ls -Zd /data/html                                    # default_t → incompatible
sudo semanage fcontext -a -t httpd_sys_content_t "/data/html(/.*)?"
sudo restorecon -Rv /data/html
sudo setsebool -P httpd_can_network_connect on       # si proxy/connexions sortantes
sudo systemctl restart nginx && curl http://localhost
```

## AppArmor

### Profils et modes

AppArmor confine par **profil texte** attaché au chemin du binaire, stocké dans `/etc/apparmor.d/` (ex. `usr.sbin.nginx`).

- **Enforce** : bloque et journalise `apparmor="DENIED"` ;
- **Complain** : journalise sans bloquer (`ALLOWED`) — sauf les règles `deny` explicites, appliquées même en complain ;
- **Unconfined** : aucun confinement.

```bash
sudo apt install apparmor apparmor-utils apparmor-profiles apparmor-profiles-extra
sudo aa-status                                   # profils chargés, enforce/complain
cat /sys/module/apparmor/parameters/enabled      # Y
cat /sys/kernel/security/lsm                     # doit contenir apparmor
```

### Syntaxe d'un profil

```bash
# /etc/apparmor.d/usr.sbin.nginx
abi <abi/4.0>,
include <tunables/global>

/usr/sbin/nginx {
  include <abstractions/base>          # règles communes réutilisables
  include <abstractions/nameservice>
  include <abstractions/web-data>

  capability dac_override,
  capability setuid,

  /usr/sbin/nginx mr,                  # m = mmap exécutable, r = lecture
  /etc/nginx/nginx.conf r,
  /var/log/nginx/*.log w,
  /var/www/html/ r,
  /var/www/html/** r,                  # ** = récursif
  owner /run/nginx.pid rw,             # owner = seulement si propriétaire
}
```

Permissions : `r` lecture, `w` écriture, `x` exécution, `m` mmap, `l` lien. Variables de tunables : `@{HOME}`, `@{PROC}`. Les **abstractions** (`/etc/apparmor.d/abstractions/`) mutualisent les règles courantes.

### Workflow : générer, observer, appliquer

```bash
sudo aa-genprof /usr/sbin/nginx     # assistant interactif (charge en complain)
sudo aa-complain /usr/sbin/nginx    # mode observation
# ... exercer tous les cas d'usage de l'application ...
sudo aa-logprof                     # propose des règles depuis les logs
sudo aa-enforce /usr/sbin/nginx     # passage en bloquant
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx   # recharger un profil édité
sudo journalctl | grep -i apparmor  # refus DENIED
# Désactiver un profil précis
sudo ln -s /etc/apparmor.d/usr.sbin.nginx /etc/apparmor.d/disable/ && sudo systemctl reload apparmor
```

> [!warning] Pièges AppArmor
> - Un **profil écrit à la main est chargé directement en enforce** (contrairement à aa-genprof) : basculer aussitôt en complain pour tester.
> - Le modèle **par chemin** se contourne par lien dur ou bind mount — angle mort structurel face à SELinux.
> - `aa-genprof` propose souvent des **abstractions hors sujet** (dovecot, postfix...) : les refuser.
> - Sur Debian 12 sans rsyslog, pas de `/var/log/syslog` : `journalctl -b -k -f > /var/tmp/aa.log &` puis `aa-genprof -f /var/tmp/aa.log <binaire>`.

## Points clés

- **MAC > DAC** : la politique système prime sur les permissions du propriétaire ; un processus compromis reste confiné.
- **Un seul LSM principal** : SELinux (RHEL/Fedora/Alma/Rocky) ou AppArmor (Debian/Ubuntu/SUSE) — suivre le natif, en **enforcing**.
- **SELinux = étiquettes sur inodes** (robuste, fin, MLS) ; **AppArmor = chemins** (simple, mais contournable par lien dur/bind mount).
- **SELinux** : `semanage fcontext` + `restorecon` (jamais `chcon` seul), booléens `setsebool -P`, ports `semanage port`.
- **Diagnostic SELinux en 4 temps** : `ausearch -m avc` → `audit2why` → `ls -Z` → corriger le contexte ; `audit2allow` en dernier recours.
- **AppArmor** : cycle `aa-genprof` → complain → `aa-logprof` → `aa-enforce`, une application à la fois.
- **Les règles `deny` AppArmor s'appliquent même en complain**.
- **Ne jamais désactiver le MAC par facilité** — corriger étiquettes ou profils ; compléter avec le sandboxing systemd.

## Liens

- [[Sandboxing systemd (durcir un service)]] — confinement complémentaire par service
- [[fapolicyd (liste blanche d'exécutables)]] — l'autre question : *qu'est-ce qui a le droit de s'exécuter ?*
- [[Modules noyau, GRUB & noyau durci (KSPP)]] — LSM Yama/Lockdown côté noyau
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[Durcir le noyau (sysctl)]] · [[Durcir SSH]] · [[systemd & les services]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Sources : [MAC](https://blog.stephane-robert.info/docs/securiser/durcissement/controle-acces-obligatoire/) · [SELinux](https://blog.stephane-robert.info/docs/securiser/durcissement/selinux/) · [AppArmor](https://blog.stephane-robert.info/docs/securiser/durcissement/apparmor/) — blog.stephane-robert.info
