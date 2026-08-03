---
created: 03.08.2026 | 15:30
tags:
  - linux
  - stockage
  - quotas
---
# Quotas disque & capacité

Deux volets complémentaires de la gestion de capacité : **diagnostiquer** ce qui remplit un disque (approfondit [[Surveiller l'espace disque (df, du)]]) et **limiter en amont** la consommation par utilisateur/groupe avec les **quotas**.

## Diagnostiquer l'espace disque

```bash
df -hT -x tmpfs -x devtmpfs        # espace par FS (type inclus, FS virtuels exclus) → colonne Use%
df -i -x tmpfs -x devtmpfs         # INODES — le piège classique
du -h --max-depth=1 /var | sort -h # localiser les gros répertoires
du -sh /var                        # total d'un répertoire (avec sudo, sinon sous-estimé)
sudo ncdu /var                     # exploration interactive triée par taille
```

> [!warning] Disque « plein » avec de l'espace libre = inodes épuisés
> Un FS peut refuser d'écrire alors que `df -h` montre 20 % d'utilisation : les **inodes** (fixés à la création, cf. [[Choisir un système de fichiers (ext4, XFS, Btrfs)|ext4]]) sont à 100 % (`df -i`, colonne IUse%). Coupables typiques : sessions PHP, caches, mails. Solution : supprimer les petits fichiers ou recréer le FS avec plus d'inodes.

### Le fichier supprimé encore ouvert

Un `rm` ne libère rien tant qu'un processus garde le fichier ouvert (cas type : log supprimé sans reload du service).

```bash
sudo lsof +L1                              # fichiers "(deleted)" encore ouverts
sudo lsof +L1 | grep '/var/log'            # filtrer (ne PAS passer le montage en argument)
sudo ls -l /proc/<PID>/fd | grep deleted   # trouver le descripteur
sudo sh -c ': > /proc/<PID>/fd/<FD>'       # vider PAR LE DESCRIPTEUR : espace rendu, service intact
```

Alternatives : `systemctl restart <service>` ; `kill -9` en dernier recours. Attention : les descripteurs sont **hérités par les enfants** — compter tous les détenteurs avant de conclure.

### Autres gisements

```bash
journalctl --disk-usage                    # poids des journaux systemd
sudo journalctl --vacuum-size=200M         # limiter à 200 Mo (ou --vacuum-time=2weeks)
```

`/boot` plein → purger les anciens noyaux. `df` à 100 % mais root écrit encore → réserve ext4 5 % (`tune2fs -m 1`). Pour agrandir durablement : `lvextend -r` ([[LVM (volumes logiques)|LVM]]), `resize2fs` (ext4), `xfs_growfs` (XFS — ne se réduit jamais).

## Les quotas : concepts

- **Quota de blocs** (espace) et **quota d'inodes** (nombre de fichiers), par **utilisateur** ou **groupe**.
- **Limite souple (soft)** : dépassable pendant la **période de grâce** (7 jours par défaut) ; **limite stricte (hard)** : infranchissable. Ex. soft=5 Go, hard=6 Go → l'utilisateur peut monter à 6 Go mais doit revenir sous 5 Go avant la fin de la grâce, sinon le soft devient bloquant.

## Quotas sur ext4

```bash
sudo apt install quota
# 1. fstab : UUID=xxx /home ext4 defaults,usrquota,grpquota 0 2
sudo systemctl daemon-reload && sudo mount -o remount /home
findmnt /home                        # vérifier usrquota/grpquota dans OPTIONS
sudo quotacheck -cugm /home          # -c crée aquota.user/group, -u users, -g groupes, -m sans remount ro
sudo quotaon /home                   # activer l'application des limites
```

```bash
sudo edquota alice                                   # éditer interactivement (soft/hard blocs+inodes, 0=illimité)
sudo setquota -u alice 5242880 6291456 0 0 /home     # scripter : soft 5 Go, hard 6 Go (blocs de 1 Ko)
sudo edquota -t                                      # régler la période de grâce
sudo repquota -s /home                               # rapport admin lisible
quota -us alice                                      # vue utilisateur
```

Décompte désynchronisé (arrêt brutal, retour de snapshot) : `quotaoff` → `quotacheck -avugm` → `quotaon`.

## Quotas sur XFS

Mécanisme interne, activé **au montage uniquement** : fstab avec `uquota`/`gquota`/`pquota` (quota par **projet** = par arborescence, exclusivité XFS).

```bash
sudo umount /data && sudo mount /data                # remount NE SUFFIT PAS sur XFS !
sudo xfs_quota -x -c 'state' /data                   # Accounting: ON / Enforcement: ON
sudo xfs_quota -x -c 'limit -u bsoft=5g bhard=6g alice' /data
sudo xfs_quota -x -c 'report -h' /data
```

> [!warning] Pièges XFS
> - `mount -o remount` **n'active pas** les quotas XFS → démontage/remontage complet ; pour la racine : `rootflags=uquota` dans GRUB + reboot.
> - Pas de `quotacheck` sur XFS (erreur) — tout passe par `xfs_quota`.

## Btrfs, ZFS, LVM

| Système | Mécanisme |
|---|---|
| **Btrfs** | pas de quotas user/group : **qgroups par sous-volume** — `btrfs quota enable /mnt` puis `btrfs qgroup limit 5G /mnt/sousvol` (surcoût avec beaucoup de snapshots) |
| **ZFS** | propriétés : `zfs set quota=10G tank/home`, `zfs set userquota@alice=5G tank/home` — modifiables à chaud |
| **LVM** | pas de quotas (couche volumes) : ils se posent sur le **FS au-dessus** ; après un `lvconvert --merge` ([[LVM avancé (snapshots, thin provisioning, pvmove)|snapshot]]), resynchroniser ext4 avec `quotacheck -avugm` (XFS se recale seul) |

| Symptôme | Cause | Remède |
|---|---|---|
| `quotacheck` : « aucun FS trouvé » | options fstab absentes | corriger fstab, remonter, `findmnt` |
| Quotas XFS inactifs après remount | XFS exige umount complet | `umount` + `mount` |
| « Disk quota exceeded » sous le hard | grâce écoulée sur le soft | `quota -us`, `edquota -t` |
| `repquota` ≠ `du` | décompte désynchronisé (ext4) | `quotaoff` → `quotacheck -avugm` → `quotaon` |

Bonnes pratiques : soft < hard (marge pour nettoyer), monitoring (`repquota -a` en cron + mail), informer les utilisateurs, réviser périodiquement.

## Points clés

- **`df -h` ET `df -i`** : l'espace peut être là mais les **inodes** épuisés.
- **`lsof +L1`** : un fichier supprimé mais ouvert occupe l'espace → vider via `/proc/<PID>/fd/<FD>` sans couper le service.
- **`journalctl --vacuum-size/time`** = maintenance régulière des journaux.
- **Soft + grâce (7 j) + hard** : le trio des quotas ; `0` = illimité.
- **ext4** : options fstab `usrquota,grpquota` + `quotacheck -cugm` + `quotaon` ; **XFS** : `uquota/gquota/pquota` au montage **initial** + `xfs_quota` (et quotas par projet).
- **Btrfs = qgroups par sous-volume, ZFS = propriétés, LVM = quotas du FS au-dessus.**
- **`edquota`/`setquota`/`repquota`** : éditer, scripter, auditer.

## Liens

- [[Surveiller l'espace disque (df, du)]] · [[Choisir un système de fichiers (ext4, XFS, Btrfs)]] · [[LVM (volumes logiques)]] · [[LVM avancé (snapshots, thin provisioning, pvmove)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Sources : [Quotas](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/quotas/) · [Espace disque](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/espace-disque/)
