---
created: 03.08.2026 | 10:35
tags:
  - linux
  - stockage
  - lvm
---
# LVM avancé (snapshots, thin provisioning, pvmove)

Au-delà de la création de volumes vue dans [[LVM (volumes logiques)]], LVM offre trois mécanismes puissants : les **snapshots** (états figés pour sauvegarde/rollback), le **thin provisioning** (allocation à l'écriture avec surallocation) et **pvmove** (migration de données entre disques **à chaud**).

## 1. Snapshots LVM

### Principe : copy-on-write

Un snapshot ne duplique pas le volume : LVM ne stocke que les **blocs modifiés** depuis sa prise (table d'exceptions pointant vers l'**origine**). Création quasi instantanée même sur un gros volume ; la taille réservée (`-L`) ne sert qu'à absorber les différences.

```bash
sudo lvcreate -s -L 256M -n lvdata-snap vg_data/lvdata   # -s snapshot, -L espace pour les diffs
sudo lvs -o lv_name,origin,data_percent vg_data          # surveiller le remplissage (Data%)
sudo lvremove -y vg_data/lvdata-snap                     # supprimer quand il a servi
```

### Sauvegarde cohérente à chaud

```bash
sudo lvcreate -s -L 1G -n db-snap vg_data/lv_db          # 1. figer l'état (la base tourne)
sudo mount -o ro /dev/vg_data/db-snap /mnt/snap          # 2. monter le snapshot en lecture seule
sudo tar czf /backup/db-$(date +%F).tar.gz -C /mnt/snap .# 3. archiver l'état figé
sudo umount /mnt/snap && sudo lvremove -y vg_data/db-snap# 4. nettoyer
```

L'origine reste en service pendant toute l'opération — plus de fichiers à moitié modifiés dans la sauvegarde.

### Rollback : `lvconvert --merge`

```bash
sudo umount /mnt/data
sudo lvconvert --merge vg_data/lvdata-snap   # refusionne le snapshot dans l'origine
sudo mount /dev/vg_data/lvdata /mnt/data     # retour à l'état d'avant l'opération
```

Snapshot pris **avant** une opération risquée = bouton « annuler ». Si l'origine est indémontable (racine), la fusion est **différée au prochain redémarrage**.

> [!warning] Un snapshot plein devient invalide (dropped)
> À **100 % de remplissage**, le snapshot est jeté : plus de rollback, sauvegarde compromise — et l'échec est silencieux (avertissement syslog dès **80 %**). Dimensionner selon les écritures attendues (~20 % de marge), surveiller `Data%` (`watch -n 5 'sudo lvs -o lv_name,origin,data_percent'`), vérifier `vgs` (VFree) avant création. Un snapshot est **temporaire** : créer → utiliser → supprimer.

| Symptôme | Cause | Solution |
|---|---|---|
| Création refusée | VG sans espace libre | `vgs`, libérer/ajouter un PV |
| Snapshot disparu | rempli à 100 % | recréer plus grand, surveiller `Data%` |
| `--merge` sans effet | origine encore montée | démonter ou attendre le reboot |
| Merge gelé | processus ouverts | `lsof /mnt/data`, fermer les accès |

## 2. Thin provisioning

### Principe : allouer à l'écriture

Deux couches : un **thin pool** (l'espace physique réel, données + métadonnées) et des **thin volumes** dont la taille est **virtuelle** — l'espace du pool n'est consommé qu'à l'écriture. On peut donc **suralloue** (*overcommit*) : trois volumes de 5 Gio dans un pool de 10 Gio, en pariant qu'ils ne satureront pas tous en même temps. Cas d'usage : disques de VM/conteneurs (Proxmox LVM-thin), snapshots nombreux et quasi gratuits (`lvcreate -s` **sans `-L`**, blocs partagés dans le pool).

```bash
sudo apt install thin-provisioning-tools lvm2            # Debian/Ubuntu (RHEL: device-mapper-persistent-data)
sudo lvcreate --type thin-pool -L 1.5G -n pool0 vg_data  # pool = espace physique réel
sudo lvcreate --thin -V 5G -n thinvol vg_data/pool0      # -V = taille VIRTUELLE (peut dépasser le pool)
sudo lvs -o lv_name,lv_size,pool_lv,data_percent,metadata_percent vg_data   # Data% ET Meta%
```

### Extension automatique du pool

Dans `/etc/lvm/lvm.conf`, section `activation` :

```ini
thin_pool_autoextend_threshold = 80   # étend dès 80 % de remplissage (100 = désactivé)
thin_pool_autoextend_percent  = 20    # de +20 % à chaque fois
```

```bash
sudo lvchange --monitor y vg_data/pool0        # dmeventd surveille et lance lvextend
sudo lvs -o +seg_monitor vg_data/pool0         # doit afficher "monitored"
```

> [!warning] Pool saturé = corruption
> `Data%` à 100 % : les écritures sont mises en file ~60 s puis **échouent** — risque d'endommager les systèmes de fichiers. `Meta%` à 100 % : pool inutilisable même avec des données libres. Et l'autoextend ne fait pas de magie : il faut du **VFree dans le VG** (le thin provisioning **diffère** l'allocation, il ne crée pas d'espace). Un pool non surveillé est « une panne qui attend son heure » : monitorer **Data% ET Meta%**.

| Symptôme | Cause | Solution |
|---|---|---|
| « thin pool target not detected » | module `dm-thin-pool` absent | `modprobe dm-thin-pool` |
| « thin_check not found » | outils thin manquants | installer thin-provisioning-tools |
| Écritures bloquées | pool à 100 % | `lvextend` du pool, `vgextend` si VG plein |
| Pool ne s'étend pas | non monitoré ou VG plein | `lvchange --monitor y`, vérifier `vgs` |

## 3. pvmove — migrer les données entre disques

`pvmove` déplace les extents physiques d'un PV vers les autres PV du VG, **à chaud**, applications en marche. Cas type : remplacer un disque vieillissant.

```bash
# Remplacement d'un disque fonctionnel
sudo pvcreate /dev/sdc && sudo vgextend vg_data /dev/sdc  # 1. ajouter le nouveau disque au VG
sudo pvmove /dev/sdb /dev/sdc                             # 2. vider l'ancien (cible explicite)
sudo vgreduce vg_data /dev/sdb                            # 3. sortir le PV du VG
sudo pvremove /dev/sdb                                    # 4. effacer l'étiquette LVM

sudo pvmove /dev/sdb                # sans cible : répartit sur tous les PV libres
sudo pvmove /dev/sdb:1000-1999      # migrer une plage d'extents seulement
sudo pvmove -b                      # en tâche de fond
sudo pvmove                         # sans argument : REPREND une migration interrompue
sudo pvmove --abort                 # annuler
sudo pvresize /dev/sdb              # après agrandissement d'un disque (VM) : LVM voit l'espace
```

> [!tip] L'ordre est immuable : pvmove → vgreduce → pvremove
> `vgreduce` refuse tant que des extents restent alloués ; `pvremove` refuse tant que le PV est membre du VG (le forcer avec `-ff` est déconseillé). Prérequis : assez d'espace libre **sur les autres PV** pour accueillir les extents (sinon « no extents available » → `vgextend` d'abord).

> [!warning] Lent, intensif en I/O, mais robuste
> `pvmove` dégrade les performances pendant toute sa durée → **heures creuses**, et sauvegarde préalable. Il écrit des points de contrôle : il survit à un crash/reboot et se relance avec `pvmove` sans argument. Pour un disque **déjà mort** (extents illisibles) : `vgreduce --removemissing --force vg_data` puis **restauration depuis sauvegarde**.

## Points clés

- **Snapshot = CoW** : seuls les blocs modifiés sont stockés ; création instantanée, taille `-L` = budget de différences.
- **Snapshot plein à 100 % = invalidé silencieusement** (alerte syslog à 80 %) → surveiller `lvs … data_percent`, usage temporaire.
- **`lvconvert --merge`** = rollback vers l'état du snapshot (différé au reboot pour la racine).
- **Thin provisioning** : pool réel + volumes virtuels (`-V`), surallocation possible — surveiller **Data% et Meta%**, sinon corruption.
- **Autoextend** (`thin_pool_autoextend_threshold` + `lvchange --monitor y`) exige du VFree dans le VG.
- **`pvmove` migre à chaud**, reprenable après interruption ; ordre **pvmove → vgreduce → pvremove**.
- **`pvresize`** après agrandissement d'un disque virtuel pour rendre l'espace allouable.

## Liens

- [[LVM (volumes logiques)]] · [[Disques, partitions & montage]] · [[Choisir un système de fichiers (ext4, XFS, Btrfs)]] · [[Quotas disque & capacité]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Sources : [Snapshots LVM](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/lvm-snapshots/) · [Thin provisioning](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/lvm-thin-provisioning/) · [pvmove](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/lvm-pvmove/)
