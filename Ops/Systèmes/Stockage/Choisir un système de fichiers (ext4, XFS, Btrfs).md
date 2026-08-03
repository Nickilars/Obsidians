---
created: 03.08.2026 | 09:40
tags:
  - linux
  - stockage
  - filesystem
---
# Choisir un système de fichiers (ext4, XFS, Btrfs)

Une fois un disque [[Disques, partitions & montage|partitionné]], il faut choisir le système de fichiers qui va le structurer. Règle simple : **ext4** sur Debian/Ubuntu, **XFS** sur RHEL, **Btrfs** quand on veut des snapshots — le défaut de la distribution est presque toujours le bon choix (et celui attendu aux examens LFCS/RHCSA).

## Les 3 questions qui décident

1. **Le volume devra-t-il être réduit un jour ?** → **ext4** (seul à savoir rétrécir ; XFS et Btrfs* non — *Btrfs réduit son FS mais pas les autres).
2. **Besoin de snapshots / compression intégrés ?** → **Btrfs**.
3. **Sinon** → suivre le défaut de la distribution.

| Besoin | Choix |
|---|---|
| Racine Debian/Ubuntu | ext4 (défaut) |
| Racine RHEL/AlmaLinux/Rocky | XFS (défaut) |
| Serveur de fichiers, gros volumes, I/O parallèles | XFS |
| Base de données | XFS ou ext4 |
| Poste avec snapshots/rollback (snapper, Timeshift) | Btrfs |
| Réduction possible plus tard | ext4 |
| Clé USB / multi-OS | exFAT ou FAT32 |
| Partition EFI (ESP) | FAT32 (imposé par l'UEFI) |
| RAID 5/6 logiciel | mdadm + ext4/XFS (jamais RAID Btrfs 5/6) |

## Comparatif rapide

| Critère | ext4 | XFS | Btrfs | ZFS |
|---|---|---|---|---|
| Réduction | ✅ | ❌ | ❌ | ❌ |
| Snapshots natifs | ❌ | ❌ | ✅ | ✅ |
| Compression | ❌ | ❌ | ✅ | ✅ |
| Checksums des données | ❌ | ❌ | ✅ | ✅ |
| RAID intégré fiable | ❌ | ❌ | 1/10 | RAID-Z |
| Quotas par projet | ❌ | ✅ | ❌ | ❌ |
| Dans le noyau Linux | ✅ | ✅ | ✅ | ❌ (CDDL) |

## ext4 — le généraliste éprouvé

Système **journalisé** (les métadonnées sont écrites au journal avant application → récupération après coupure). Fichiers jusqu'à 16 Tio, FS jusqu'à 1 Eio. Structure : **blocs** (4 Kio par défaut), **inodes** (nombre **fixé à la création**), **réserve root** (5 % par défaut).

```bash
sudo mkfs.ext4 -L donnees -m 1 /dev/sda1   # -L label, -m % réservé root (5% par défaut)
sudo tune2fs -l /dev/sda1                  # lire tous les paramètres (état, inodes, réserve)
sudo tune2fs -m 0 /dev/sda1                # supprimer la réserve root (disque de données)
sudo e2label /dev/sda1 data-prod           # renommer le label, sans démonter
sudo resize2fs /dev/sda1                   # agrandir à chaud (après extension du conteneur)
sudo e2fsck -f -y /dev/sda1                # vérifier/réparer — volume DÉMONTÉ obligatoirement
```

> [!warning] Les pièges ext4
> - **Inodes épuisés** : disque « plein » alors que `df -h` montre de l'espace → vérifier `df -i` ; le nombre d'inodes est figé (reformater avec `mkfs.ext4 -N` si besoin).
> - **Réserve root 5 %** : 200 Go « perdus » sur 4 To → `tune2fs -m 0` sur les disques de données.
> - **`e2fsck` sur un volume monté en écriture = corruption**. Toujours démonter (ou live USB pour la racine).
> - **Réduire** exige : démonter → `e2fsck -f` → `resize2fs` à la nouvelle taille.

Options de montage utiles : `noatime` (volumes sollicités), `nodev,nosuid,noexec` (durcir `/tmp`, `/home`, disques externes), `errors=remount-ro`, `fstrim.timer` plutôt que `discard` continu sur SSD.

## XFS — gros volumes et I/O parallèles

Conçu par SGI, dans le noyau depuis 2001, défaut RHEL. Organisé en **groupes d'allocation** qui permettent des écritures parallèles → excellent sur bases de données et serveurs très sollicités.

```bash
sudo mkfs.xfs -L donnees /dev/sda2         # formater (-f pour écraser une signature)
sudo mkfs.xfs -d su=64k,sw=4 /dev/md0      # alignement RAID (stripe unit / nb disques)
sudo xfs_info /mnt/data                    # géométrie du FS monté
sudo xfs_admin -L data-prod /dev/sda2      # changer le label (sans démonter)
sudo xfs_growfs /mnt/data                  # agrandir à chaud (conteneur étendu d'abord)
sudo xfs_repair -n /dev/sda2               # audit sans modification (volume démonté)
sudo xfs_repair /dev/sda2                  # réparer ; -L efface le journal (dernier recours)
sudo xfs_quota -x -c 'limit bsoft=50g bhard=60g alice' /mnt/data   # quotas natifs
```

> [!warning] XFS ne rétrécit JAMAIS
> Un volume XFS ne peut que **grandir**. Pour réduire : sauvegarder → recréer plus petit → restaurer. Prévoir la marge **à la création**. Autres points : pas de snapshots ni compression (passer par LVM/Btrfs), `passno` à **0** dans fstab (pas de fsck au boot), avec LVM utiliser `lvextend -r` qui enchaîne extension + `xfs_growfs`.

## Btrfs — snapshots et intégrité

Basé sur le **copy-on-write** (CoW) : chaque modification écrit de nouveaux blocs → snapshots instantanés, intégrité après coupure, mais **fragmentation** des fichiers réécrits en place (VM, bases). Apporte : **sous-volumes**, **snapshots**, **compression transparente** (zstd/lzo/zlib), **checksums des données**, **send/receive** (sauvegardes incrémentales), **RAID 0/1/10 intégré**, **scrub**, redimensionnement à chaud dans les deux sens.

```bash
sudo mkfs.btrfs -L pool -d raid1 -m raid1 /dev/sdb1 /dev/sdc1   # multi-disques RAID 1 natif
sudo btrfs subvolume create /mnt/data/@home                     # sous-volume (montable, snapshotable)
sudo mount -o subvol=@home /dev/sdb1 /home                      # monter un sous-volume
sudo btrfs subvolume snapshot -r /mnt/data/@home /mnt/data/@home_snap  # snapshot lecture seule
sudo btrfs send /mnt/data/@home_snap | ssh user@remote "btrfs receive /mnt/backup"  # export
sudo btrfs scrub start /mnt/data && sudo btrfs scrub status /mnt/data  # intégrité en ligne
sudo btrfs filesystem usage /mnt/data                           # espace RÉEL (df est trompeur)
sudo btrfs filesystem resize +10G /mnt/data                     # agrandir/réduire à chaud
sudo btrfs device stats /mnt/data                               # compteurs d'erreurs par disque
```

Options fstab typiques : `compress=zstd` (nouvelles écritures seulement — recompresser l'existant avec `btrfs filesystem defragment -r -czstd`), `noatime`, `discard=async` (SSD), `autodefrag` (petits fichiers).

> [!warning] Les pièges Btrfs
> - **RAID 5/6 déconseillé en production** (write hole, incohérence parité/données après coupure) — RAID 1/10 OK ; pour la parité, mdadm ou ZFS RAID-Z.
> - **`df -h` ment** avec Btrfs → toujours `btrfs filesystem usage`. « No space left » possible avec de l'espace libre (métadonnées saturées) → `btrfs balance start -dusage=50`.
> - **CoW fragmente les VM/bases** → `chattr +C` sur le répertoire **avant** d'y créer les fichiers (perd checksums + compression).
> - **La défragmentation casse le partage de blocs avec les snapshots** → explosion de l'espace utilisé.
> - **`btrfs check --repair` est dangereux** : d'abord monter en `ro` et sauvegarder, réparer en tout dernier recours.

## Les autres

| Système | Rôle |
|---|---|
| **ZFS** | intégrité bout-à-bout, pools, RAID-Z — mais licence CDDL → module hors noyau (paquet séparé, Ubuntu le propose) |
| **FAT32 / exFAT** | échange multi-OS ; FAT32 **imposé** pour la partition EFI |
| **F2FS** | flash dédié (mobile/embarqué) |
| **tmpfs** | FS en RAM, volatil (`/tmp`, `/run`) |
| **OverlayFS** | empilement de couches — socle des images de conteneurs |
| **bcachefs, ReiserFS, JFS** | hérités/instables — à ne pas utiliser en production (bcachefs retiré du noyau fin 2025) |

À noter : RAID à parité → **mdadm** (indépendant du FS) ; chiffrement → [[Chiffrement de disque (LUKS)|LUKS]] (couche en dessous) ; quotas par projet → avantage XFS (voir [[Quotas disque & capacité]]).

## Points clés

- **Suivre le défaut de la distro** : ext4 (Debian/Ubuntu), XFS (RHEL) — le plus intégré et testé.
- **ext4 = seul FS qui sait rétrécir** ; réserve root 5 % à ajuster (`tune2fs -m`), inodes figés à la création (`df -i`).
- **XFS = performance/gros volumes, mais ne se réduit jamais** → prévoir la marge à la création ; quotas par projet en bonus.
- **Btrfs = CoW** : snapshots, compression, checksums, send/receive — mais RAID 5/6 à proscrire et `df` trompeur.
- **Réparer démonté** : `e2fsck` / `xfs_repair` / `btrfs check` sur un volume monté = corruption.
- **`chattr +C`** sur les répertoires VM/bases en Btrfs pour neutraliser la fragmentation CoW.
- **FAT32 obligatoire** sur la partition EFI ; ZFS puissant mais hors noyau.

## Liens

- [[Disques, partitions & montage]] · [[LVM (volumes logiques)]] · [[Quotas disque & capacité]] · [[Chiffrement de disque (LUKS)]] · [[RAID logiciel (mdadm)]]
- [[Surveiller l'espace disque (df, du)]] · [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Sources : [Choisir un FS](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/choisir-systeme-fichiers/) · [ext4](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/ext4/) · [XFS](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/xfs/) · [Btrfs](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/btrfs/)
