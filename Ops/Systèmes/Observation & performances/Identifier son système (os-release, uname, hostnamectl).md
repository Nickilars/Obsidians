---
created: 03.08.2026 | 16:35
tags:
  - linux
  - système
  - inventaire
  - hostnamectl
---
# Identifier son système (os-release, uname, hostnamectl)

Avant toute intervention (ou en début de [[Méthode de dépannage]]) : savoir **sur quoi on est** — distribution, noyau, architecture, virtualisation, uptime, santé [[systemd & les services|systemd]] — et faire un inventaire matériel rapide.

## Identifier la distribution

```bash
cat /etc/os-release     # LA source canonique (standardisée par systemd)
# NAME, VERSION_ID, VERSION_CODENAME, ID (ubuntu/rocky/debian), ID_LIKE (familles compatibles)

# En script : sourcer le fichier
. /etc/os-release
echo "$ID $VERSION_ID"          # ex : ubuntu 24.04
echo "$ID_LIKE"                 # ex : rhel centos fedora
```

> [!warning] `lsb_release` est mort
> Plus installé par défaut sur Debian 12+, Ubuntu 24.04, RHEL 10 (`command not found`). Ne plus l'utiliser dans les scripts : toujours `/etc/os-release`.

## `hostnamectl` : la synthèse en une commande

```bash
hostnamectl             # hostname, chassis, Machine ID, Virtualization, OS, Kernel, Architecture
```

Champs clés : `Operating System` (distribution + version), `Kernel`, `Architecture` (x86-64, aarch64…), `Virtualization` (kvm, docker, lxc, vmware, none). Idéal en premier réflexe de diagnostic.

### Nom d'hôte

```bash
hostname                # nom court
hostname -f             # FQDN
sudo hostnamectl set-hostname admin-prod-01              # --static : permanent (défaut)
sudo hostnamectl set-hostname "Poste Admin" --pretty     # libellé humain
sudo hostnamectl set-hostname temp-01 --transient        # éphémère (perdu au reboot)
```

> [!warning] Synchroniser /etc/hosts
> Après un changement de nom, vérifier les entrées en dur dans `/etc/hosts` : Nginx, Postfix ou l'authentification peuvent échouer si l'ancien nom y traîne. `hostname -f` vide = FQDN absent de `/etc/hosts`/DNS.

## Noyau & architecture : `uname`

```bash
uname -a                # tout : noyau, build, architecture
uname -r                # version du noyau (6.8.0-58-generic)
uname -m                # architecture (x86_64) — pour choisir binaires/images
uname -n                # hostname court ; -v build ; -s Linux
```

Reboot nécessaire après mise à jour du noyau ?

```bash
test -f /var/run/reboot-required && echo "Reboot requis"   # Debian/Ubuntu
sudo needs-restarting -r                                    # RHEL (dnf-utils)
```

## Uptime & charge

```bash
uptime                  # up X days, users, load average 1/5/15 min
uptime -p               # format humain ("up 5 days, 2 hours")
uptime -s               # date/heure exacte du boot
nproc                   # nb de cœurs — pour interpréter le load
```

Ratio load ÷ cœurs : < 0,7 confortable · 0,7–1,0 chargé · > 1,0 soutenu = contention → détail dans [[Performances & charge système (load average)]]. Un uptime étrangement court = reboot inattendu → `journalctl -b -1`.

## Santé globale systemd

```bash
systemctl is-system-running     # running / degraded / starting / maintenance...
systemctl list-units --failed   # services en échec (si degraded)
loginctl list-sessions          # sessions utilisateur actives
timedatectl                     # date, fuseau, "System clock synchronized: yes" + "NTP service: active"
```

> [!tip] Après chaque reboot
> Vérifier `systemctl is-system-running`, `list-units --failed` et la synchro NTP de `timedatectl`. NTP inactif → `sudo systemctl enable --now systemd-timesyncd`.

## Boot : logs & analyse

```bash
journalctl -b           # logs du boot courant
journalctl -b -1        # boot précédent (nécessite un journal persistant → [[Démarrage, reboot & paramètres noyau]])
journalctl --list-boots
systemd-analyze         # temps de démarrage (kernel + initrd + userspace)
systemd-analyze blame | head -10   # services les plus lents au boot
systemd-analyze plot > boot.svg    # graphique des dépendances
last reboot | head -5   # historique des reboots (wtmp)
```

## Inventaire matériel rapide

| Commande | Donne |
|---|---|
| `lscpu` | architecture, cœurs/threads, modèle CPU, **Vulnerabilities** (Spectre/Meltdown) |
| `free -h` | mémoire (regarder `available` → [[Surveiller la mémoire]]) |
| `lsblk -f` | disques, partitions, LVM, LUKS, filesystems + UUID |
| `df -hT` | espace par point de montage → [[Surveiller l'espace disque (df, du)]] |
| `lspci` | matériel PCI (réseau, GPU, contrôleurs) ; `-v -s 00:1f.6` pour un slot |
| `lsusb` | périphériques USB (clés, Yubikey…) |
| `systemd-detect-virt` | kvm / vmware / docker / lxc / oracle / **none** (bare metal) |

```bash
lscpu | grep -E "Architecture|CPU\(s\)|Model name"
```

`lscpu` affichant `Vulnerable` sur une CVE = mitigations noyau absentes → mettre à jour le kernel.

## Ordre recommandé & dépannage

1. `hostnamectl` (synthèse) → 2. `systemctl is-system-running` (santé) → 3. `cat /etc/os-release` (scripts) → 4. `timedatectl` (NTP) → 5. `systemd-analyze blame` (si boot lent).

| Symptôme | Cause | Action |
|---|---|---|
| `hostnamectl: command not found` | pas de systemd / shell restreint | `uname -n` + `/etc/os-release` |
| `hostname -f` vide | FQDN absent | compléter `/etc/hosts` |
| uptime court inattendu | crash / OOM killer | `journalctl -b -1 \| tail` |
| `is-system-running` = degraded | service/mount en échec | `systemctl --failed` |
| NTP inactive | synchro désactivée | `enable --now systemd-timesyncd` |

## Points clés

- Distribution : **`/etc/os-release`** (sourçable en script : `$ID`, `$VERSION_ID`) — **jamais `lsb_release`** (absent des distros récentes).
- **`hostnamectl`** = synthèse complète (OS, kernel, architecture, **virtualisation**) + modification du nom d'hôte (`--static`/`--pretty`/`--transient`, penser à `/etc/hosts`).
- **`uname -r` / `-m`** : noyau et architecture ; reboot requis → `/var/run/reboot-required` ou `needs-restarting -r`.
- **`uptime`** (+ `nproc`) : durée de fonctionnement et load ; `-s` pour la date de boot.
- Santé : **`systemctl is-system-running`**, **`list-units --failed`**, **`timedatectl`** (NTP !).
- Boot : **`journalctl -b`**, **`systemd-analyze blame`** ; historique par `last reboot`.
- Matériel : **`lscpu`, `lsblk -f`, `lspci`, `lsusb`, `systemd-detect-virt`**.

## Liens

- [[Performances & charge système (load average)]] · [[Surveiller la mémoire]] · [[Surveiller l'espace disque (df, du)]]
- [[Démarrage, reboot & paramètres noyau]] · [[systemd & les services]] · [[Méthode de dépannage]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Commandes système](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/commandes-systemes/)
