---
created: 03.08.2026 | 16:15
tags:
  - linux
  - stockage
  - performance
---
# Performances disques (iostat, fio)

Mesurer un stockage, c'est distinguer trois grandeurs — un service lent ne souffre presque jamais des trois à la fois. Complète [[Surveiller l'espace disque (df, du)]] (capacité) par l'angle **performance** : observation en temps réel (`iostat`) et benchmark (`fio`).

## Les 3 métriques

| Métrique | Définition | Quand elle compte |
|---|---|---|
| **Débit** (throughput) | Mo/s transférés | gros transferts, sauvegardes, vidéo |
| **IOPS** | opérations d'E/S par seconde | bases de données, myriades de petits fichiers |
| **Latence** (await) | temps de réponse (ms/µs) | ressenti utilisateur, applis interactives |

Une base de données lente = problème d'**IOPS ou de latence**, presque jamais de débit brut. Ordres de grandeur : HDD ~100–200 IOPS (latence en ms) ; SSD SATA = dizaines de milliers ; NVMe > 1 M d'IOPS (latence en µs).

## Avant tout : la santé du disque (S.M.A.R.T.)

```bash
sudo smartctl -a /dev/sda              # Reallocated_Sector_Ct, Current_Pending_Sector, Wear_Leveling_Count (SSD)
sudo smartctl -t short /dev/sda        # auto-test non destructif
sudo smartctl -l selftest /dev/sda     # résultat
```

## Observer en temps réel : iostat

```bash
sudo apt install sysstat               # (dnf install sysstat sur RHEL)
iostat -dx 1                           # -d disques, -x colonnes étendues, rafraîchi chaque seconde
```

| Colonne | Signification |
|---|---|
| `r/s`, `w/s` | IOPS réels lecture/écriture |
| `rkB/s`, `wkB/s` | débit |
| `r_await`, `w_await` | **latence moyenne (ms) — l'indicateur clé d'un goulot** |
| `aqu-sz` | taille de file d'attente ; élevée = disque débordé |
| `%util` | % de temps occupé |

> [!warning] %util ment sur SSD/NVMe
> Ces disques traitent les requêtes **en parallèle** : `%util` proche de 100 % ne signifie pas saturation. Se fier à **`await` + `aqu-sz`** (la colonne `svctm`, trompeuse, a disparu de sysstat 12+).

### Qui sature le disque ?

```bash
sudo iotop -oP        # Debian/Ubuntu : -o cache les inactifs, -P par processus
pidstat -d 2          # RHEL (iotop absent des dépôts standard) : ko lus/écrits par processus
```

## Benchmarker : fio

> [!warning] Jamais sur un périphérique brut
> Tester sur un **fichier** dans `/var/tmp`, jamais sur `/dev/sdX` (destruction des données).

```bash
# IOPS aléatoires 4k — le cas critique des bases de données
fio --name=randread --directory=/var/tmp --rw=randread \
    --bs=4k --size=1G --runtime=30 --time_based \
    --ioengine=libaio --direct=1 --group_reporting
# → ex.: read: IOPS=19.8k, lat avg=49.62 usec

# Débit séquentiel 1M — gros transferts
fio --name=seqread --directory=/var/tmp --rw=read \
    --bs=1M --size=2G --runtime=30 --time_based \
    --ioengine=libaio --direct=1 --group_reporting
# → ex.: BW=1900MiB/s
```

| Paramètre | Rôle |
|---|---|
| `--rw` | `randread`/`randwrite`/`read`/`write`/`randrw` |
| `--bs` | 4k (aléatoire) / 1M (séquentiel) |
| `--direct=1` | **non négociable** : contourne le cache Linux |
| `--runtime=30 --time_based` | minimum, sinon on mesure un pic |
| `--ioengine=libaio` | I/O asynchrones |
| `--iodepth`, `--numjobs` | requêtes en vol / workers parallèles |

## Les pièges de mesure

> [!warning] Le cache fausse tout
> - Sans `--direct=1`, on mesure la **RAM**, pas le disque. Idem `dd` : ajouter `oflag=direct` (sinon débits fantaisistes en Go/s).
> - **En VM**, `--direct=1` contourne le cache de l'invité mais **pas celui de l'hyperviseur** : une latence moyenne < 50 µs en VM = cache hôte, pas un NVMe réel (80–100 µs typiques à iodepth=1). Mesurer depuis l'hôte ou configurer `cache=none` sur le disque virtuel.
> - **Test trop court** = pic : un SSD bon marché s'effondre une fois son cache SLC saturé → 30 s minimum.
> - **Mesurer à vide** ne dit rien : reproduire le motif réel de l'application (aléatoire/séquentiel, taille de bloc).

| Symptôme | Cause probable | Résolution |
|---|---|---|
| `await` > 20 ms sur SSD | disque saturé ou défaillant | `smartctl`, répartir les I/O |
| `%util` 100 % mais appli lente | faux positif SSD/NVMe | regarder `await` et `aqu-sz` |
| IOPS aléatoires très bas | HDD, ou cache non contourné | vérifier type de disque et `--direct=1` |
| Débit fio irréaliste (Go/s) | cache non contourné | `--direct=1` |
| Un processus sature le disque | logs/backup mal réglés | `iotop -oP`, ajuster la cadence |

## Points clés

- **Débit ≠ IOPS ≠ latence** — identifier laquelle manque avant d'agir ; une DB lente = IOPS/latence.
- **`iostat -dx 1`** : lire **`await` et `aqu-sz`**, pas `%util` (trompeur sur SSD/NVMe).
- **`smartctl -a`** avant tout benchmark : un disque malade fausse tout.
- **fio avec `--direct=1` et `--runtime=30 --time_based`**, sur un fichier, jamais sur `/dev/sdX`.
- **4k aléatoire** simule une base, **1M séquentiel** un transfert — coller au profil réel.
- **En VM, latence < 50 µs = cache hyperviseur**, pas le disque.
- **`iotop -oP` / `pidstat -d`** pour trouver le processus coupable.

## Liens

- [[Surveiller l'espace disque (df, du)]] · [[Disques, partitions & montage]] · [[RAID logiciel (mdadm)]] · [[Stockage réseau (NFS, SMB, iSCSI)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [Performances disques — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/performances-disques/)
