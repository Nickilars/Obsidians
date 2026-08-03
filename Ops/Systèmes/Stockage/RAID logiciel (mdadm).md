---
created: 03.08.2026 | 13:20
tags:
  - linux
  - stockage
  - raid
---
# RAID logiciel (mdadm)

Le RAID logiciel Linux (**mdadm**) agrège plusieurs disques en un périphérique `/dev/mdX` pour survivre à la panne d'un disque (redondance) et/ou gagner en performance. Il se place **sous** [[LVM (volumes logiques)|LVM]] et le [[Choisir un système de fichiers (ext4, XFS, Btrfs)|système de fichiers]] dans la pile de stockage.

## Niveaux RAID

| Niveau | Disques min | Tolérance de panne | Capacité utile | Usage |
|---|---|---|---|---|
| **RAID 0** | 2 | aucune (1 disque perdu = tout perdu) | 100 % | caches jetables uniquement |
| **RAID 1** (miroir) | 2 | 1 disque | 50 % | disque système, petit volume critique |
| **RAID 5** | 3 | 1 disque | (n-1)/n | serveur, charge standard |
| **RAID 6** | 4 | 2 disques | (n-2)/n | gros arrays (reconstruction longue) |
| **RAID 10** | 4 | 1 par miroir | 50 % | bases de données, charge mixte |

## Créer un array

```bash
sudo mdadm --create /dev/md0 --level=5 \
  --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd \
  --spare-devices=1 /dev/sde \
  --bitmap=internal --run          # non interactif (sinon mdadm pose des questions)
sudo mkfs.xfs /dev/md0
sudo mount /dev/md0 /mnt/raid      # puis fstab par UUID, avec option "nofail"
```

`--bitmap=internal` (write-intent bitmap) accélère les resynchronisations et limite le risque de *write hole* ; sur RAID 5, `--consistency-policy=ppl` est l'alternative.

## Surveiller

```bash
cat /proc/mdstat                   # [UUU]=OK, [_UU]=disque manquant, (S)=spare, (F)=failed
sudo mdadm --detail /dev/md0       # état (clean/degraded/recovering), disques actifs/spare
mdadm --detail --test /dev/md0     # code retour ≠ 0 si panne → parfait pour la supervision
```

### Alertes automatiques : mdmonitor

```bash
# déclarer d'abord MAILADDR root@localhost dans mdadm.conf
sudo systemctl enable --now mdmonitor
```

## Persistance au boot (mdadm.conf + initramfs)

```bash
# Debian/Ubuntu
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u
# RHEL/AlmaLinux
sudo dnf install -y mdadm
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf
sudo dracut --force
```

> [!warning] Array absent après reboot
> Cause n°1 : mdadm.conf ou initramfs non régénéré. Toujours enchaîner `mdadm --detail --scan >> conf` **puis** `update-initramfs -u`/`dracut --force`.

## Remplacer un disque défaillant

```bash
sudo mdadm /dev/md0 --fail /dev/sdb      # 1. marquer en panne → le spare prend le relais
sudo mdadm /dev/md0 --remove /dev/sdb    # 2. retirer de l'array
sudo mdadm /dev/md0 --add /dev/sdf       # 3. ajouter le remplaçant
watch -n1 cat /proc/mdstat               # suivre la reconstruction (recovery = XX%)
```

> [!warning] La fenêtre de reconstruction
> Un spare **raccourcit** la fenêtre sans protection, il ne la **supprime** pas : pendant la reconstruction (des heures sur un gros array), une **seconde panne détruit tout** en RAID 5 — et c'est précisément là que les disques du même lot, même âge, sursollicités par la reconstruction, lâchent. D'où RAID 6 sur les baies multi-To.

## RAID + LVM

Ordre recommandé : **RAID en dessous, LVM au-dessus** — `/dev/md0` devient un PV LVM. LVM sait faire du RAID lui-même (`lvcreate --type raid5`), mais mdadm reste la couche RAID pure et éprouvée. Éviter le RAID 5/6 de Btrfs (write hole).

> [!info] Le RAID n'est PAS une sauvegarde
> Il protège de la **panne matérielle d'un disque** — pas d'une suppression, d'un ransomware ni d'une corruption logique.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Array absent après reboot | conf/initramfs non à jour | régénérer conf + initramfs/dracut |
| `[U_U]` dans mdstat | disque en panne | `--detail`, puis fail/remove/add |
| Reconstruction lente | charge I/O | patienter, surveiller mdstat |
| « cannot open /dev/sdX » | disque déjà membre d'un array | `mdadm --zero-superblock /dev/sdX` |
| Aucune alerte de panne | mdmonitor inactif | activer + MAILADDR |

## Points clés

- **RAID 1** = miroir simple ; **RAID 5** = 1 panne tolérée ; **RAID 6** = 2 pannes (gros arrays) ; **RAID 10** = perfs + redondance ; **RAID 0** = aucune protection.
- **`mdadm --create … --bitmap=internal --run`** pour scripter ; état via **`/proc/mdstat`** et `mdadm --detail`.
- **Persistance = mdadm.conf + initramfs** (`update-initramfs -u` / `dracut --force`) — l'oubli classique.
- **Remplacement : `--fail` → `--remove` → `--add`** ; le spare réduit mais ne supprime pas la fenêtre de risque.
- **mdmonitor + MAILADDR** = alertes de panne ; `mdadm --detail --test` pour la supervision scriptée.
- **Pile : RAID → LVM → FS** ; et le RAID **n'est pas une sauvegarde**.

## Liens

- [[Disques, partitions & montage]] · [[LVM (volumes logiques)]] · [[Choisir un système de fichiers (ext4, XFS, Btrfs)]] · [[Performances disques (iostat, fio)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [RAID logiciel mdadm — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/raid-mdadm/)
