---
created: 03.08.2026 | 15:50
tags:
  - linux
  - démarrage
  - grub
  - systemd
  - noyau
---
# Démarrage, reboot & paramètres noyau

Arrêter et redémarrer proprement, comprendre les **targets** [[systemd & les services|systemd]] (héritières des runlevels), entrer en mode rescue, et passer des **paramètres au noyau** via GRUB — avec le piège BLS des distributions Red Hat.

## Runlevels SysV → targets systemd

| Runlevel | Target systemd | Rôle |
|---|---|---|
| 0 | `poweroff.target` | arrêt complet |
| 1 | `rescue.target` | mono-utilisateur (maintenance) |
| 2–4 | `multi-user.target` | multi-utilisateur (même cible pour les trois !) |
| 5 | `graphical.target` | interface graphique |
| 6 | `reboot.target` | redémarrage |

## Arrêter & redémarrer

```bash
sudo shutdown -h now              # arrêt immédiat
sudo shutdown -h +10 "Maintenance"  # dans 10 min, avec message wall aux connectés
sudo shutdown -h 23:00            # à heure fixe
sudo shutdown -r +5 "Patch kernel"  # REBOOT planifié — le choix en production
sudo shutdown -c                  # annuler (tant que la phase finale n'a pas commencé)
sudo reboot                       # reboot immédiat, sans préavis
sudo poweroff                     # arrêt + coupure ACPI explicite (serveur physique)
sudo systemctl reboot --force --force   # forcé, saute le démontage — DERNIER recours (corruption possible)
```

`halt`, `init 0`/`telinit 6` : héritage SysV, à connaître pour lire de vieux scripts. Chaque service a **90 s** (`DefaultTimeoutStopSec`) pour s'arrêter — d'où les reboots qui « traînent ».

> [!tip] Bonnes pratiques prod
> `shutdown -r +N "message"` plutôt que `reboot` sec ; annoncer avant ; vérifier `systemctl list-units --failed` **avant** le reboot (un service en échec ne reviendra pas par magie) ; contrôler avec `last reboot` / `last -x shutdown` (via `/var/log/wtmp`, indépendant de journald).

## Gérer les targets

```bash
systemctl get-default                       # cible par défaut (multi-user.target attendu sur serveur)
sudo systemctl set-default multi-user.target  # au prochain boot (lien /etc/systemd/system/default.target)
sudo systemctl isolate multi-user.target    # bascule IMMÉDIATE (arrête ce qui n'en dépend pas)
systemctl show -p AllowIsolate --value graphical.target   # yes/no
```

Seules les cibles « état complet » sont isolables (`multi-user`, `graphical`, `rescue`, `emergency`) ; les jalons intermédiaires (`basic`, `sysinit`, `network-online`) ont `AllowIsolate=no`.

> [!warning] `isolate rescue.target` via SSH = accès coupé
> `rescue.target` n'embarque **ni réseau ni sshd** (`StandardInput=tty-force` : shell sur console physique uniquement). À ne lancer que depuis une console physique/IPMI/cloud. Récupération : console, puis `isolate multi-user.target`.

> [!info] Serveur headless en graphical.target
> Ubuntu Server 24.04 peut livrer `graphical.target` par défaut sans aucun paquet graphique — aucune erreur, car `Wants=display-manager.service` est une dépendance **faible** (contrairement à `Requires=`). Vérifier `systemctl get-default` sur un serveur.

## Rescue, emergency & mot de passe root perdu

Au menu GRUB, touche `e` sur l'entrée, ajouter en fin de ligne `linux`, puis `Ctrl+X` :

- `systemd.unit=rescue.target` : maintenance mono-utilisateur.
- `systemd.unit=emergency.target` : dégradation maximale, racine montée **read-only** (`mount -o remount,rw /` pour écrire).

**Reset root — RHEL/Alma/Rocky** (paramètre `rd.break`) :

```bash
# shell initramfs (switch_root:/#), racine réelle sous /sysroot
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel     # CRITIQUE : relabel SELinux, sinon login refusé au reboot
exit; exit
```

**Reset root — Debian/Ubuntu** (paramètre `init=/bin/bash`) :

```bash
mount -o remount,rw /
passwd root
exec /sbin/init
```

> [!warning] Protéger GRUB en production
> Ces procédures montrent que l'accès GRUB = accès root. Un mot de passe GRUB (cf. durcissement ANSSI BP-028) est impératif, et garder toujours un accès de secours (console physique, IPMI, console cloud).

## Journal persistant entre les boots

Par défaut `journald` écrit en mémoire (`/run/log/journal/`) → `journalctl -b -1` échoue après reboot (« no persistent journal was found »).

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
journalctl --list-boots        # vérifier les boots disponibles
```

> [!info] Deux reboots nécessaires
> Après activation, le premier `journalctl -b -1` échoue encore (« No journal boot entry found ») : un seul boot est enregistré, l'historique d'avant était en RAM. Normal — rien à corriger.

## Paramètres noyau au démarrage

**Source de vérité unique : `/proc/cmdline`** — un paramètre n'existe que s'il y apparaît après reboot.

### Le piège BLS (RHEL 8+, Alma, Rocky, Fedora)

Chaque noyau a sa propre entrée sous `/boot/loader/entries/` (ligne `options`) : c'est **elle** qui est lue au boot, pas `/etc/default/grub`. Éditer `/etc/default/grub` + `grub2-mkconfig` **réussit silencieusement sans rien changer** aux entrées existantes. Le bon outil est **`grubby`** :

```bash
sudo grubby --update-kernel=ALL --args="audit=1"      # tous les noyaux + templates
sudo grubby --update-kernel=ALL --remove-args="audit" # retirer
sudo grubby --info=ALL | grep '^args'                 # vérifier AVANT reboot
sudo grubby --default-kernel                          # entrée par défaut (peut différer de uname -r !)
```

`--update-kernel=DEFAULT` (entrée par défaut seule) ou `=/boot/vmlinuz-<version>` (un seul noyau — pratique pour tester en gardant un fallback). `/etc/kernel/cmdline` sert de **modèle pour les futurs noyaux** : un paramètre mis seulement dans `/etc/default/grub` apparaîtra… à la prochaine installation de kernel, des semaines plus tard (fausse impression que « ça a fini par marcher »).

### Debian/Ubuntu (pas de grubby)

```bash
sudo nano /etc/default/grub     # GRUB_CMDLINE_LINUX="... audit=1"
sudo update-grub
```

`GRUB_CMDLINE_LINUX` s'applique à **toutes** les entrées (y compris rescue — à préférer pour le durcissement) ; `GRUB_CMDLINE_LINUX_DEFAULT` au boot normal seulement.

### Vérifier & tester

```bash
grep -o 'audit=1' /proc/cmdline                        # après reboot
journalctl -k -b | grep -i 'unknown kernel command line'  # paramètre non reconnu (typo ?)
```

Un paramètre inconnu ne fait pas échouer le boot (« will be passed to user space »). Test **sans risque** : éditer la ligne `linux` au menu GRUB (`e` puis `Ctrl+X`) — valable pour ce boot uniquement. Boot cassé après ajout : menu GRUB → noyau précédent, ou `e` pour retirer le paramètre. Menu GRUB une fois : `systemctl reboot --boot-loader-menu=10`.

## Dépannage rapide

| Symptôme | Cause | Action |
|---|---|---|
| `reboot` rend la main mais rien ne redémarre | service bloqué au stop | attendre 90 s ou `--force --force` |
| Boot en rescue inattendu | `/etc/fstab` cassé / device absent | corriger fstab, `daemon-reload`, reboot |
| Login root refusé après reset (RHEL) | relabel SELinux oublié | `touch /.autorelabel` avant reboot |
| Boucle de redémarrage | kernel/driver cassé | GRUB → Advanced options → noyau précédent |
| Paramètre absent de `/proc/cmdline` (RHEL) | BLS ignoré par grub2-mkconfig | `grubby --update-kernel=ALL` |
| `grubby: command not found` | Debian/Ubuntu | `/etc/default/grub` + `update-grub` |
| Services en échec après reboot | dépendances mal ordonnées | `journalctl -xe -u <service>` |

## Points clés

- **`shutdown -r +N "message"`** en prod (préavis + annulable avec `-c`) ; `reboot`/`poweroff` pour l'immédiat.
- Targets : **`get-default`/`set-default`** (au boot) vs **`isolate`** (immédiat) — seules les cibles complètes sont isolables.
- **`isolate rescue.target` via SSH coupe l'accès** (pas de réseau/sshd) : console physique obligatoire.
- Reset root : **`rd.break` + chroot + `.autorelabel`** (RHEL) ; **`init=/bin/bash`** (Debian).
- Journal persistant : créer **`/var/log/journal/`** (sinon `journalctl -b -1` impossible) ; 2 reboots pour l'historique.
- Paramètres noyau : la vérité est dans **`/proc/cmdline`** ; RHEL = **`grubby --update-kernel=ALL`** (BLS !), Debian = `/etc/default/grub` + `update-grub`.
- Tester d'abord **non persistant** au menu GRUB (`e`), et protéger GRUB par mot de passe.

## Liens

- [[systemd & les services]] · [[Les journaux (journald & journalctl)]] · [[Identifier son système (os-release, uname, hostnamectl)]]
- [[tuned (profils de performance)]] · [[Méthode de dépannage]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Reboot & arrêt](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/demarrage-reboot/) · [Paramètres noyau au boot](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/parametres-noyau-demarrage/)
