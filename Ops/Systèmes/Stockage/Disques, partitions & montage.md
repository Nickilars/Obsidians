---
created: 24.06.2026 | 13:30
tags:
  - linux
  - stockage
  - montage
  - partitions
---
# Disques, partitions & montage

## Du disque physique à un dossier utilisable

Rappel de l'[[L'arborescence des fichiers (FHS)|arborescence unique]] : Linux n'a pas de `C:`/`D:`. Un disque devient utilisable en 3 temps :

```
DISQUE  →  PARTITION(S)  →  SYSTÈME DE FICHIERS  →  MONTAGE (rattaché à un dossier)
/dev/sda    /dev/sda1        ext4 / xfs              /mnt/data
```

## La pile de stockage en couches

En pratique, plusieurs couches **optionnelles** peuvent s'empiler entre le disque et le système de fichiers — et leur **ordre est canonique** :

```
DISQUES → [RAID logiciel] → [LVM] → [LUKS] → SYSTÈME DE FICHIERS → MONTAGE
```

| Couche | Rôle | Note |
|---|---|---|
| [[RAID logiciel (mdadm)|RAID (mdadm)]] | redondance, survit à la panne d'un disque | couche la plus basse |
| [[LVM (volumes logiques)|LVM]] | flexibilité, redimensionnement à chaud | s'affranchit des frontières des disques |
| [[Chiffrement de disque (LUKS)|LUKS]] | chiffrement au repos | chiffre des **blocs**, toujours **sous** le FS |
| **Stratis** (RHEL) | pools auto-extensibles (XFS + thin + device-mapper) | alternative à la pile LVM classique |

Et selon la **localité** des données : **DAS/local** (disques attachés, dans `/dev`), **NAS** (partage de fichiers : [[Stockage réseau (NFS, SMB, iSCSI)|NFS, SMB]]), **SAN** (blocs sur réseau : [[Stockage réseau (NFS, SMB, iSCSI)|iSCSI]]), **stockage objet** (API S3, ni FS ni montage).

## Voir les disques : `lsblk`

```bash
lsblk                    # arbre des disques, partitions, points de montage ⭐
lsblk -f                 # + FSTYPE, LABEL, UUID, FSUSE% ← le vrai premier réflexe
fdisk -l /dev/sda        # détails d'un disque (modèle, secteurs, taille)
blkid                    # UUID, TYPE et PARTUUID de chaque partition (sudo)
findmnt /                # ce qui est monté où (lit /proc/self/mountinfo, plus lisible que mount)
parted -l                # tables de partitions (MBR/GPT) de tous les disques
sudo lshw -class disk -short   # inventaire matériel (vendor, modèle, bus)
```

### Nommage des périphériques

| Préfixe | Bus | Exemple | Partition |
|---|---|---|---|
| `sd*` | SATA, SCSI, SAS, USB | `/dev/sda` | `/dev/sda1` |
| `nvme*n*` | NVMe (PCIe) | `/dev/nvme0n1` | `/dev/nvme0n1p1` |
| `vd*` | virtio (VM) | `/dev/vda` | `/dev/vda1` |
| `dm-*` | device-mapper (LVM, LUKS, RAID) | `/dev/dm-0` | — |

Dans `nvme0n1p1` : `nvme0` = contrôleur, `n1` = namespace, `p1` = partition. La colonne `TYPE` de `lsblk` distingue `disk` / `part` / `lvm` / `rom`. Le noyau expose sa vue dans `/sys/block`.

### Identifier le bon disque avant d'agir

```bash
ls -l /dev/disk/by-uuid/     # UUID du système de fichiers (stable)
ls -l /dev/disk/by-id/       # modèle + numéro de série ← viser un disque PHYSIQUE précis
sudo dmesg --follow | grep -i sd    # suivre la détection d'un disque branché à chaud
sudo partprobe /dev/sdb            # forcer la relecture de la table de partitions
```

- **UUID** = identifie le **système de fichiers** (celui à mettre dans fstab).
- **PARTUUID** = identifie l'**entrée de partition GPT**.
- **LABEL** = nom lisible, pas forcément unique.

> [!danger] La plupart des incidents de stockage viennent d'une commande lancée sur le mauvais disque
> `mkfs`, `parted`, `dd`, `wipefs` ne demandent **aucune confirmation** : un `dd of=/dev/sda` au lieu de `/dev/sdb` écrase le système. Avant toute commande destructrice, 3 secondes de vérification : (1) `lsblk` — la bonne taille ? (2) aucun point de montage inattendu ? (3) `/dev/disk/by-id/` correspond au modèle/série visé ?

```
NAME   SIZE TYPE MOUNTPOINT
sda    100G disk
├─sda1   1G part /boot
└─sda2  99G part /
sdb     50G disk            ← un 2e disque, pas encore monté
```

> Les **périphériques bloc** apparaissent dans `/dev` (`/dev/sda`, `/dev/nvme0n1`…) — principe [[Qu'est-ce que Linux|« tout est fichier »]]. `lsblk` est le réflexe pour « quels disques ai-je, où sont-ils montés ? ».

## Partitionner : MBR ou GPT

| | MBR (msdos) | **GPT** |
|---|---|---|
| Partitions | 4 primaires | 128 (usage courant) |
| Taille disque | ≤ 2 Tio | bien au-delà |
| Norme | BIOS legacy | **UEFI** (standard depuis 2010) |
| Table de secours | non | oui (copie) |

**GPT est le choix par défaut** ; MBR ne sert plus qu'aux vieux systèmes sans UEFI. En UEFI/GPT, une partition **ESP** en FAT32 (~512 Mio, montée sur `/boot/efi`) porte les fichiers d'amorçage.

```bash
sudo parted -s /dev/sda mklabel gpt                     # créer la table (EFFACE l'existante)
sudo parted -s /dev/sda mkpart data1 ext4 1MiB 3GiB     # créer une partition (alignée 1 MiB)
sudo parted /dev/sda print                              # afficher la table
sudo parted -s /dev/sda rm 2                            # supprimer la partition n°2
sudo fdisk /dev/sda                                     # interactif : n créer, d supprimer, p afficher, w écrire
```

`parted` aligne automatiquement à **1 MiB** (et non 0) — indispensable aux performances sur SSD et baies modernes. `fdisk` est désormais pleinement compatible GPT ; `gdisk` (spécialisé GPT, types GUID fins) **n'est pas dans les dépôts par défaut d'AlmaLinux/RHEL** (EPEL requis) → préférer `parted`/`fdisk` en production.

> [!warning] Deux pièges de partitionnement
> - **`parted -s` répond les valeurs par défaut, souvent « non »** : supprimer une partition montée en mode scripté laisse la partition intacte avec un code retour 1 — un script peut échouer silencieusement.
> - **`wipefs -a /dev/sdb` n'efface que la tête du disque** : les signatures de FS dormantes subsistent et **resurgissent** (avec leur ancien UUID) si on recrée une partition au même offset. Faire **deux passes : les partitions d'abord, le disque ensuite.**
> - Un disque n'est pas verrouillé en entier : **ajouter** une partition alors qu'une autre est montée fonctionne ; **supprimer** une partition montée échoue.

> [!tip] Sur un serveur : une seule grande partition LVM
> Plutôt que plusieurs partitions figées, on crée souvent une partition unique confiée à [[LVM (volumes logiques)|LVM]], qui la découpe en volumes logiques **redimensionnables à chaud** — ce qu'une table de partitions ne permet pas.

## Les systèmes de fichiers

Une partition créée n'est qu'un conteneur vide : elle doit être **formatée** avant de stocker des données (détails et critères de choix dans [[Choisir un système de fichiers (ext4, XFS, Btrfs)]]).

| Système | Usage |
|---|---|
| **ext4** | défaut Debian/Ubuntu, robuste, **seul à savoir rétrécir** |
| **xfs** | défaut RHEL/AlmaLinux : gros volumes, I/O parallèles (ne se réduit jamais) |
| **btrfs / zfs** | snapshots, compression, checksums |
| **vfat / exfat** | clés USB, compatibilité Windows ; FAT32 imposé pour l'ESP |

```bash
sudo mkfs.ext4 /dev/sdb1      # formater une partition en ext4
sudo mkfs.xfs /dev/sdb1       # ou en XFS
```

## Monter / démonter

<mark style="background: #ADCCFFA6;">Monter</mark> = rattacher un système de fichiers à un **point de montage** (un dossier existant) dans l'arbre.

```bash
sudo mkdir -p /mnt/data            # le point de montage doit exister
sudo mount /dev/sdb1 /mnt/data     # monter
findmnt /mnt/data                  # vérifier : SOURCE, FSTYPE, OPTIONS actives
df -h /mnt/data
sudo umount /mnt/data              # démonter (umount, sans "n" !)
```

> Avant montage : le dossier `/mnt/data` est vide. Après : son contenu = celui du disque. Démonté, le disque disparaît de l'arbre (mais les données restent dessus).

> [!tip] « umount: target is busy »
> Un processus travaille dans le répertoire. L'identifier avec `sudo fuser -vm /mnt/data` ou `lsof /mnt/data`, puis quitter le dossier ou arrêter le processus.

## Montage permanent : `/etc/fstab`

Un `mount` manuel est **perdu au redémarrage**. Pour qu'un disque soit monté **automatiquement au boot**, on l'ajoute à `/etc/fstab` (6 colonnes) :

```
# <device>            <point de montage>  <type>  <options>      <dump> <pass>
UUID=abc-123...        /mnt/data           ext4    defaults        0      2
UUID=def-456...        /mnt/backup         ext4    defaults,nofail,x-systemd.device-timeout=5  0 2
UUID=ghi-789...        /mnt/archive        ext4    ro              0      2
```

| Option | Effet |
|---|---|
| `defaults` | rw, suid, dev, exec, auto, nouser, async |
| `noatime` | pas de mise à jour de la date d'accès (performance) |
| `ro` | lecture seule |
| **`nofail`** | le boot continue si le disque est absent — **indispensable** pour un disque externe ou réseau |
| `x-systemd.device-timeout=5` | n'attend que 5 s un périphérique lent |

La colonne **passno** (vérification fsck au boot) : `0` pour **XFS et Btrfs** (pas de fsck au démarrage), `1` pour une racine ext4, `2` ailleurs.

> [!tip] Monter par UUID, pas par /dev/sdX
> Le nom `/dev/sdb` peut **changer** selon l'ordre de détection des disques au boot → un fstab par `/dev/sdb1` peut monter le mauvais disque. On utilise l'**UUID** (stable, donné par `blkid` ou `lsblk -f`), qui suit le disque.

> [!danger] Une erreur dans /etc/fstab peut empêcher le boot
> Une entrée invalide peut bloquer le démarrage (mode *emergency*). La séquence de validation complète **avant** de redémarrer :
> ```bash
> sudo mount -a               # monte tout ce qui n'est pas déjà monté
> sudo findmnt --verify       # RELIT le fichier et le confronte au disque — LIRE la sortie
> sudo systemctl daemon-reload  # systemd garde sa propre copie de fstab et ses units .mount
> ```
> **`mount -a` ne suffit pas** : il sort en 0 (silencieux) sur au moins trois configurations cassées — mauvais type de FS sur un point déjà monté, source introuvable avec `nofail`, ligne incomplète (« parse error » mais rc=0). Et `findmnt --verify` sort **toujours** en 0 même avec des avertissements → lire le texte, ne pas tester `$?`.

## Le swap (mémoire d'échange)

Le **swap** est un espace disque utilisé comme **extension de la RAM** quand elle est pleine (les pages les moins utilisées y sont déplacées). Plus lent que la RAM → un système qui « swappe » beaucoup est en manque de mémoire. Détails : [[Le swap]].

```bash
free -h            # voir RAM et swap
swapon --show
```

## Points clés

- Disque → partition → **système de fichiers** → **montage** (rattaché à un dossier ; pas de `C:`).
- Pile complète et **ordre canonique** : disques → **RAID → LVM → LUKS → FS** → montage.
- **`lsblk -f`** = premier réflexe (type, LABEL, UUID) ; nommage `sd*` / `nvme*n*p*` / `vd*` / `dm-*` ; `/dev/disk/by-id/` pour viser un disque physique précis.
- ⚠️ **Vérifier le disque cible avant `mkfs`/`parted`/`dd`/`wipefs`** — aucune confirmation demandée.
- **GPT par défaut** (MBR = legacy, ≤ 2 Tio, 4 partitions) ; alignement 1 MiB ; `wipefs` en deux passes.
- Formater : `mkfs.ext4` / `mkfs.xfs` ; **ext4** (défaut Debian), **xfs** (défaut RHEL).
- `mount`/`umount` (manuel, perdu au reboot) ; **`/etc/fstab`** pour le montage **permanent** (par **UUID**, `nofail` sur le non critique, passno 0 en XFS).
- ⚠️ fstab cassé = boot bloqué → **`mount -a` + `findmnt --verify` + `systemctl daemon-reload`** avant reboot.

## Liens

- [[L'arborescence des fichiers (FHS)]] · [[LVM (volumes logiques)]] · [[LVM avancé (snapshots, thin provisioning, pvmove)]] · [[Surveiller l'espace disque (df, du)]]
- [[Choisir un système de fichiers (ext4, XFS, Btrfs)]] · [[RAID logiciel (mdadm)]] · [[Chiffrement de disque (LUKS)]] · [[Le swap]]
- [[autofs (automontage à la demande)]] · [[Stockage réseau (NFS, SMB, iSCSI)]] · [[Quotas disque & capacité]] · [[Performances disques (iostat, fio)]]
- [[Qu'est-ce que Linux]] · [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Sources : [Vue d'ensemble](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/vue-ensemble/) · [Identifier les disques](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/identifier-disques/) · [Partitions](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/partitions/) · [Montage & persistance](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/montage-persistance/)
