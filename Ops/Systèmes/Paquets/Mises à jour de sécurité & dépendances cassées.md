---
created: 03.08.2026 | 15:05
tags:
  - linux
  - paquets
  - sécurité
  - mises-a-jour
  - dépannage
---
# Mises à jour de sécurité & dépendances cassées

Deux faces de la maintenance des [[Gérer les paquets (apt & dnf)|paquets]] : appliquer les **correctifs de sécurité** (idéalement automatiquement) et **réparer** un système dont les dépendances sont cassées. Principe directeur : *la sécurité s'automatise, le fonctionnel se planifie, le redémarrage se décide.*

## Les 4 types de mises à jour

| Type | Risque de régression | Urgence | Automatisable ? |
|---|---|---|---|
| **Sécurité** (CVE) | faible | haute | ✅ oui |
| **Bugfix** | moyen | moyenne | à planifier |
| **Feature** | élevé | basse | non |
| **Migration majeure** (Debian 12→13) | très élevé | — | jamais |

| Environnement | Sécurité | Fonctionnel | Redémarrage |
|---|---|---|---|
| Dev/Test | auto immédiat | auto | auto |
| Staging | auto immédiat | hebdomadaire | planifié |
| **Production** | **auto (sécurité seule)** | fenêtre + validation staging | fenêtre de maintenance |

## Sécurité côté Debian/Ubuntu (apt)

```bash
sudo apt update
apt list --upgradable 2>/dev/null | grep -i security   # le suffixe -security identifie le dépôt
```

> [!warning] Le piège deb822 : la commande « sécurité seule » qui ne fait rien
> Depuis Debian 12 / Ubuntu 24.04, les sources sont au format **deb822** dans `/etc/apt/sources.list.d/*.sources` et `/etc/apt/sources.list` est **vide**. La vieille astuce `apt-get upgrade -o Dir::Etc::SourceList=/etc/apt/sources.list ...` pointe donc un fichier vide : elle renvoie 0 et n'installe **rien**, silencieusement. La bonne réponse : **unattended-upgrades**, le seul outil qui comprend « sécurité » en lisant l'**origine** des paquets.

### unattended-upgrades

```bash
sudo apt install unattended-upgrades apt-listchanges
sudo unattended-upgrades --dry-run -v        # simulation : que ferait-il ?
sudo dpkg-reconfigure -plow unattended-upgrades
systemctl enable --now apt-daily-upgrade.timer   # le timer qui déclenche tout
```

Configuration dans `/etc/apt/apt.conf.d/50unattended-upgrades` :

```bash
Unattended-Upgrade::Allowed-Origins {
//      "${distro_id}:${distro_codename}";        # ← COMMENTER : sinon TOUT est mis à jour
        "${distro_id}:${distro_codename}-security";
};
Unattended-Upgrade::Automatic-Reboot "false";     # le reboot reste une décision humaine
Unattended-Upgrade::Mail "admin@example.com";     # traçabilité
Unattended-Upgrade::Remove-Unused-Dependencies "true";
```

Vérifier l'application :

```bash
grep " upgrade " /var/log/apt/history.log | tail -5
sudo tail -20 /var/log/unattended-upgrades/unattended-upgrades.log
apt-cache policy openssl          # Installed == Candidate → à jour
[ -f /run/reboot-required ] && cat /run/reboot-required.pkgs   # /run/, pas /var/run
```

## Sécurité côté RHEL/Rocky/AlmaLinux (dnf)

DNF comprend nativement la notion de sécurité grâce aux **avis** (*errata*) publiés par Red Hat, qui lient paquets et CVE :

```bash
sudo dnf updateinfo list security                 # lister les avis (RLSA-... Important/Sec.)
sudo dnf update --security                        # appliquer la sécurité seule
sudo dnf update --security --sec-severity=Critical   # filtrer par sévérité
```

Délais recommandés : **Critical** = immédiat, **Important** = sous 48 h, **Moderate/Low** = fenêtre de maintenance.

> [!warning] Sur Fedora, `--security` ne fait rien
> Fedora ne publie pas d'avis de sécurité : `dnf update --security` retourne 0 **sans rien faire**. Utiliser simplement `dnf update` (Fedora = mise à jour continue).

### dnf-automatic

```bash
sudo dnf install dnf-automatic
# /etc/dnf/automatic.conf :
#   [commands] upgrade_type = security   (défaut "default" = TOUT)
#              apply_updates = yes       (défaut no = télécharge seulement)
#   [emitters] emit_via = email,stdio  +  [email] email_to = admin@example.com
sudo systemctl enable --now dnf-automatic.timer
systemctl status dnf-automatic.timer
```

Vérifier et revenir en arrière :

```bash
sudo dnf history list && sudo dnf history info last
sudo dnf history undo <id>            # rollback d'une transaction
dnf check-update openssl              # code 0 = à jour, 100 = maj dispo
sudo dnf install dnf-utils && sudo needs-restarting -r   # reboot nécessaire ? (pas installé par défaut !)
```

> [!warning] Installé ≠ actif : le cas du noyau
> Après une mise à jour du noyau, `uname -r` affiche toujours l'**ancien** noyau jusqu'au reboot. Noyau, glibc et systemd ne prennent effet qu'après redémarrage : un serveur « à jour » tournant sur un noyau vulnérable est un audit échoué. Trois états distincts : paquet installé → correctif actif → redémarrage réalisé.

## Dépendances cassées : diagnostic (lecture seule, sans risque)

Trois causes classiques : mise à jour **interrompue**, dépôt tiers **incompatible**, suppression **manuelle** de paquets critiques.

```bash
# Debian/Ubuntu
sudo dpkg --audit                     # paquets en état incohérent
sudo apt-get check                    # silence = système sain
dpkg -l | grep -E '^(iU|iF|iH|rc)'    # iU=déballé non configuré, iF=config échouée, rc=bénin (config restante)

# RHEL/Fedora
sudo dnf check                        # dépendances manquantes, doublons, conflits
sudo dnf repoquery --unsatisfied      # quelles dépendances sont introuvables
sudo dnf history list                 # dernière transaction avant la panne
```

## Réparation Debian/Ubuntu (dans l'ordre)

```bash
sudo dpkg --configure -a          # 1. terminer les configurations en attente (TOUJOURS en premier)
sudo apt --fix-broken install     # 2. résoudre les dépendances (LIRE le résumé avant de valider)
sudo apt update                   # 3. métadonnées fraîches
sudo apt install -f               # 4. forcer la résolution
sudo dpkg --audit && sudo apt-get check   # 5. vérifier (aucune sortie = OK)
```

Cas spéciaux :

```bash
# dpkg verrouillé — supprimer les locks SEULEMENT si aucun processus apt/dpkg ne tourne
ps aux | grep -E 'apt|dpkg'
sudo rm /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock && sudo dpkg --configure -a

# Paquet marqué "Reinst-required" (dpkg --configure -a boucle)
sudo dpkg --remove --force-remove-reinstreq <paquet>
sudo apt --fix-broken install

# Fichiers corrompus : réinstaller par-dessus (configs préservées)
sudo apt install --reinstall <paquet>
```

## Réparation RHEL/Fedora (dans l'ordre)

```bash
sudo dnf distro-sync              # 1. réaligner TOUT sur les dépôts (y compris rétrogradations)
sudo dnf reinstall <paquet>       # 2. réinstallation ciblée
sudo rpm --rebuilddb              # 3. reconstruire la base RPM si erreurs d'accès
sudo dnf clean all && sudo dnf makecache   # 4. métadonnées fraîches
sudo dnf check                    # 5. vérifier
```

Cas spéciaux :

```bash
sudo dnf history undo 8           # annuler une transaction (échoue si anciennes versions purgées)
dnf repoquery --info <paquet>     # identifier le dépôt source d'un conflit
sudo dnf update --disablerepo=<depot-tiers>   # tester sans le dépôt fautif
```

## Dépôts tiers : identifier, désactiver, verrouiller

```bash
# Voir les dépôts actifs — attention au format deb822 (Ubuntu 24.04+) : utiliser apt policy
grep -r "^deb " /etc/apt/sources.list /etc/apt/sources.list.d/   # Debian (ancien format)
dnf repolist                                                      # RHEL

# Désactiver temporairement
sudo mv /etc/apt/sources.list.d/tiers.list{,.disabled} && sudo apt update   # Debian
sudo dnf --disablerepo=tiers update                                          # RHEL

# Repérer les paquets tiers (heuristique apt)
apt list --installed 2>/dev/null | grep -v "ubuntu\|debian"

# Geler un paquet
sudo apt-mark hold <paquet>   / apt-mark showhold  / sudo apt-mark unhold <paquet>
sudo dnf install dnf-plugin-versionlock
sudo dnf versionlock add <paquet>  / dnf versionlock list  / sudo dnf versionlock delete <paquet>
```

> [!tip] Prévention
> Ne jamais interrompre une mise à jour (sinon `dpkg --configure -a` / `dnf distro-sync` immédiatement) ; limiter les dépôts tiers/PPA ; tester avant prod (`apt upgrade --dry-run`, `dnf update --assumeno`) ; `apt update` avant toute installation ; **documenter les verrous** — un `hold`/`versionlock` oublié bloque aussi les correctifs de sécurité et devient une dette technique.

## Dépannage rapide

| Symptôme | Cause | Remède |
|---|---|---|
| `Could not get lock /var/lib/dpkg/lock` | autre processus actif | `ps aux`, attendre ou supprimer le lock |
| Unmet dependencies après install | dépôt incompatible | désactiver le dépôt, `apt --fix-broken install` |
| `dpkg --configure -a` boucle | script postinst cassé | `dpkg --remove --force-remove-reinstreq` |
| `dnf check` : doublons | mise à jour partielle | `dnf remove --duplicates`, `dnf distro-sync` |
| La commande « sécurité seule » n'installe rien | sources.list vide (deb822) | unattended-upgrades |
| `dnf --security` muet | Fedora (pas d'avis) | `dnf update` |
| `needs-restarting: command not found` | absent par défaut | `dnf install dnf-utils` |
| L'automate ne tourne jamais | timer désactivé | `systemctl enable --now apt-daily-upgrade.timer` / `dnf-automatic.timer` |

## Points clés

- **La sécurité s'automatise** : `unattended-upgrades` (Debian) / `dnf-automatic` avec `upgrade_type = security` (RHEL) — le fonctionnel se planifie.
- Piège Debian : la config par défaut d'unattended-upgrades inclut `${distro_codename}` → **commenter** pour ne garder que `-security`.
- Piège deb822 : `/etc/apt/sources.list` est **vide** depuis Debian 12/Ubuntu 24.04 — les vieilles recettes « échouent en silence ».
- **`dnf update --security`** marche sur RHEL/Rocky/Alma (errata), **pas sur Fedora**.
- Un correctif noyau/glibc/systemd n'est **actif qu'après reboot** : vérifier avec `/run/reboot-required` ou `needs-restarting -r`.
- Réparation apt : **`dpkg --configure -a` d'abord**, puis `apt --fix-broken install` ; réparation dnf : **`distro-sync`** est l'outil de sortie de crise.
- `dnf history undo` = rollback d'une transaction ; `apt-mark hold` / `dnf versionlock` gèlent un paquet (à documenter !).
- Diagnostic toujours possible sans risque : `dpkg --audit`, `apt-get check`, `dnf check`, `dnf history list`.

## Liens

- [[Gérer les paquets (apt & dnf)]] · [[Autres gestionnaires de paquets (apk, pacman, zypper)]] · [[Autres méthodes d'installation]]
- [[systemd & les services]] · [[Les journaux (journald & journalctl)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Mises à jour de sécurité](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/mises-a-jour-securite/) · [Dépendances cassées](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/dependances-cassees/)
