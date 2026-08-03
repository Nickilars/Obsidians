---
created: 24.06.2026 | 13:30
tags:
  - linux
  - stockage
  - lvm
---
# LVM (volumes logiques)

## Le problème : les partitions classiques sont rigides

Une [[Disques, partitions & montage|partition]] classique a une **taille figée**. Si `/var` se remplit, l'agrandir est pénible (il faut déplacer des données, repartitionner). Et on ne peut pas facilement répartir un volume **sur plusieurs disques**.

Le <mark style="background: #ADCCFFA6;">LVM</mark> (*Logical Volume Manager*) ajoute une **couche d'abstraction** entre les disques physiques et les systèmes de fichiers, pour des volumes **redimensionnables** et **flexibles**.

## Les 3 couches de LVM

```
Disques/partitions  →  PV  →  VG (réservoir)  →  LV (volumes utilisables)
/dev/sdb /dev/sdc      │       │                  │
                       │       └ groupe agrégeant  └ "partitions" logiques
                       └ Physical Volume              redimensionnables
```

| Couche | Sigle | Rôle |
|---|---|---|
| **Physical Volume** | **PV** | un disque/partition « offert » à LVM |
| **Volume Group** | **VG** | un **réservoir** agrégeant un ou plusieurs PV |
| **Logical Volume** | **LV** | un volume **découpé** dans le VG, qu'on formate et monte |

> Image : les **PV** sont des bidons d'eau qu'on verse dans une **citerne** (VG) ; on remplit ensuite des **verres** (LV) de la taille voulue, qu'on peut agrandir tant qu'il reste de l'eau dans la citerne.

L'unité d'allocation interne est l'**extent** : un **PE** (*Physical Extent*) est le plus petit bloc qu'on peut assigner à un LV. Le découplage central : un LV n'est plus lié à un disque précis.

## Créer un montage LVM (vue d'ensemble)

```bash
sudo pvcreate /dev/sdb /dev/sdc          # 1. déclarer les disques comme PV
sudo vgcreate data-vg /dev/sdb /dev/sdc  # 2. créer un VG (réservoir) sur ces PV
sudo lvcreate -L 50G -n web-lv data-vg   # 3. créer un LV de 50 Go
sudo mkfs.ext4 /dev/data-vg/web-lv       # 4. formater
sudo mount /dev/data-vg/web-lv /var/www  # 5. monter (puis [[Disques, partitions & montage|fstab]])
```

Le LV est accessible via `/dev/data-vg/web-lv` **ou** `/dev/mapper/data--vg-web--lv`. Pour la persistance, référencer l'**UUID** (`blkid`) dans fstab plutôt que ces chemins.

## L'atout majeur : agrandir à chaud

C'est **la** raison d'utiliser LVM. Étendre un volume **sans démonter, sans interruption** :

```bash
sudo lvextend -r -L +20G /dev/data-vg/web-lv   # -r = étend le LV ET le système de fichiers ⭐
```

L'option **`-r`/`--resizefs`** est le réflexe à avoir : LVM détecte le type de FS et appelle le bon outil — `resize2fs` (ext4) ou `xfs_growfs` (XFS). **Sans `-r`, le volume grandit mais l'espace reste invisible** au système de fichiers (il faut alors lancer l'outil à la main).

```bash
sudo pvcreate /dev/sdb && sudo vgextend data-vg /dev/sdb   # VG plein ? ajouter un disque au réservoir
```

> [!tip] Le scénario qui sauve : « /var est plein »
> Avec LVM, si un VG a de l'espace libre (ou si on ajoute un disque comme nouveau PV), on **agrandit** le LV concerné en quelques commandes, **en production, sans coupure**. Impossible avec des partitions classiques. C'est pour ça que LVM est standard sur les serveurs.

> [!warning] `lvextend -r` en script sur un volume démonté
> Il demande alors une confirmation (« Continue with xfs file system extend steps: mount, xfs_growfs? [y/n] ») et, sans réponse, **répond non et annule l'extension**. Monter le volume avant, ou expliciter la réponse dans le script.

## Réduire un volume

```bash
sudo umount /var/www
sudo e2fsck -f /dev/data-vg/web-lv        # 1. vérifier
sudo resize2fs /dev/data-vg/web-lv 20G   # 2. RÉDUIRE LE FS D'ABORD
sudo lvreduce -L 20G /dev/data-vg/web-lv # 3. puis le volume
```

> [!danger] L'ordre est vital — et XFS ne se réduit jamais
> Réduire le LV avant le système de fichiers = **perte de données**. Toujours : FS d'abord, volume ensuite, démonté, avec une sauvegarde. Et un volume en **XFS ne peut pas être réduit du tout** : sauvegarder → recréer plus petit → restaurer (cf. [[Choisir un système de fichiers (ext4, XFS, Btrfs)]]).

## Les snapshots

LVM permet de prendre un **snapshot** (instantané figé) d'un LV — utile pour une **sauvegarde cohérente** d'une base de données pendant qu'elle tourne, ou pour tester un changement avec possibilité de revenir en arrière (`lvconvert --merge`).

```bash
sudo lvcreate -s -L 512M -n web-snap /dev/data-vg/web-lv   # -s = snapshot ; -L = budget de blocs modifiés
sudo lvs -o lv_name,origin,data_percent                    # surveiller Data% : à 100 % le snapshot est INVALIDÉ
```

Détails complets (dimensionnement, rollback, thin provisioning, pvmove) : [[LVM avancé (snapshots, thin provisioning, pvmove)]].

## Inspecter

```bash
pvs        # PV : VG associé, PSize, PFree
vgs        # VG : nb de PV/LV, VSize et surtout VFree (espace du réservoir) ⭐
lvs        # LV : VG parent, LSize, pool, Data%
lsblk      # voir l'empilement disque → LVM → montage
```

Les variantes `pvdisplay` / `vgdisplay` / `lvdisplay` donnent le détail complet.

## Supprimer (ordre inverse de la création)

```bash
sudo umount /var/www
sudo lvremove /dev/data-vg/web-lv
sudo vgremove data-vg
sudo pvremove /dev/sdb
```

## Quand utiliser LVM

| Contexte | LVM ? |
|---|---|
| Serveur où le stockage peut **évoluer** | ✅ oui (standard) |
| Besoin d'**agrandir sans coupure**, snapshots | ✅ oui |
| Poste simple / conteneur / usage fixe | pas nécessaire |

## Pièges courants

| Symptôme | Cause | Solution |
|---|---|---|
| Espace ajouté invisible | oubli de `-r` dans `lvextend` | relancer avec `-r`, ou `resize2fs`/`xfs_growfs` à la main |
| `lvcreate` refusé | VG plein (`VFree` nul) | `vgs`, puis `vgextend` avec un nouveau PV |
| Snapshot disparu | snapshot saturé (100 %) | surveiller `Data%`, recréer plus grand |
| Réduction impossible | volume en XFS | sauvegarder, recréer plus petit, restaurer |

## Points clés

- LVM = couche d'abstraction pour des volumes **flexibles et redimensionnables** (vs partitions rigides) ; unité interne = **extent (PE)**.
- 3 couches : **PV** (disque offert) → **VG** (réservoir) → **LV** (volume formaté/monté).
- Atout clé : **agrandir à chaud avec `lvextend -r`** (étend LV **et** FS ; sans `-r` l'espace reste invisible) → résout « disque plein ».
- **`vgextend`** pour agrandir le réservoir avec un nouveau disque ; surveiller **`VFree`** (`vgs`).
- **Réduire : FS d'abord (`e2fsck` + `resize2fs`), puis `lvreduce`** — démonté ; impossible en XFS.
- **Snapshots** (`lvcreate -s`) pour sauvegardes cohérentes et rollback ; inspecter avec `pvs`/`vgs`/`lvs`.
- Standard sur les **serveurs** ; superflu pour un usage fixe. Suppression en ordre inverse : `lvremove` → `vgremove` → `pvremove`.

## Liens

- [[LVM avancé (snapshots, thin provisioning, pvmove)]] · [[Disques, partitions & montage]] · [[Choisir un système de fichiers (ext4, XFS, Btrfs)]]
- [[Surveiller l'espace disque (df, du)]] · [[Quotas disque & capacité]] · [[RAID logiciel (mdadm)]] · [[Chiffrement de disque (LUKS)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [LVM — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/lvm/)
