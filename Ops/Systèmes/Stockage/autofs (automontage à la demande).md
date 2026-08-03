---
created: 03.08.2026 | 10:05
tags:
  - linux
  - stockage
  - autofs
  - montage
---
# autofs (automontage à la demande)

Là où [[Disques, partitions & montage|fstab]] monte tout au boot et pour toujours, **autofs** inverse la logique : il surveille un point de montage et ne monte le système de fichiers **qu'au premier accès** (`ls`, `cd`, ouverture d'un fichier), puis le **démonte automatiquement** après un délai d'inactivité (*timeout*). Idéal pour les partages [[Stockage réseau (NFS, SMB, iSCSI)|NFS]] occasionnels : boot plus résilient (pas de blocage si le serveur est absent) et ressources économisées.

## fstab vs autofs

| | fstab | autofs |
|---|---|---|
| Montage | au boot, permanent | à la demande, au 1er accès |
| Démontage | manuel | automatique après timeout |
| Serveur réseau absent | peut bloquer le boot | aucun impact |
| Usage | montages critiques | montages occasionnels / réseau / parcs de homes |

## Installation

```bash
sudo apt install autofs nfs-common     # Debian/Ubuntu
sudo dnf install autofs nfs-utils      # RHEL/AlmaLinux
sudo systemctl enable --now autofs
```

## Architecture : master map + maps

autofs lit `/etc/auto.master` — en pratique on dépose des fichiers dans **`/etc/auto.master.d/*.autofs`**. Chaque ligne associe un **dossier parent** à un fichier de **map** :

```
# /etc/auto.master.d/local.autofs
/mnt/local   /etc/auto.local   --timeout=30
```

Trois types de maps :

| Type | Principe | Déclaration |
|---|---|---|
| **Indirecte** (la plus courante) | autofs gère un parent et crée les sous-dossiers à la demande | `clé  -options  source` |
| **Directe** | chaque montage a son chemin absolu | parent = `/-` dans auto.master, clé = chemin complet |
| **À joker** | `*` = n'importe quelle clé, `&` réinjecte la clé dans la source | `*  -fstype=nfs,rw  srv:/export/&` |

## Exemple 1 — disque local (image loop) à la demande

```bash
sudo truncate -s 512M /srv/backing/data.img && sudo mkfs.xfs -q /srv/backing/data.img
echo '/mnt/local  /etc/auto.local  --timeout=30' | sudo tee /etc/auto.master.d/local.autofs
echo 'data  -fstype=xfs,loop  :/srv/backing/data.img' | sudo tee /etc/auto.local
sudo systemctl restart autofs
touch /mnt/local/data/preuve.txt   # l'accès DÉCLENCHE le montage
findmnt /mnt/local/data            # monté... puis plus rien 30 s après inactivité
```

(`mkfs.xfs` refuse les images < ~300 Mo — rester à 512 Mo minimum.)

## Exemple 2 — partage NFS à la demande

```bash
echo '/mnt/nfs  /etc/auto.documents  --timeout=60' | sudo tee /etc/auto.master.d/documents.autofs
echo 'documents  -rw,soft  serveur-nfs.exemple:/srv/nfs/documents' | sudo tee /etc/auto.documents
sudo systemctl restart autofs
```

`soft` = pas de blocage infini si le serveur disparaît (données non critiques seulement) ; `hard` (défaut) pour les données sensibles.

> [!warning] NFS local = bind, pas du NFS
> Si la source pointe vers la machine elle-même, autofs crée un simple **bind local** : `findmnt` montre `xfs` au lieu de `nfs4`. Pour tester du vrai NFS, le serveur doit être une **autre machine**.

## Exemple 3 — homes utilisateurs avec joker

```bash
echo '/mnt/homes  /etc/auto.homes  --timeout=30' | sudo tee /etc/auto.master.d/homes.autofs
echo '*  -fstype=nfs,rw  serveur-nfs.exemple:/export/homes/&' | sudo tee /etc/auto.homes
```

`/mnt/homes/alice` monte automatiquement `…/export/homes/alice`, `bob` pareil — **aucune déclaration par utilisateur**. C'est l'argument massue d'autofs pour les parcs de centaines de comptes.

## Recharger : reload vs restart

| Modification | Action |
|---|---|
| Une clé dans une map | **rien** (map relue à chaque accès) |
| La master map (`auto.master.d/`) | `systemctl reload autofs` |
| Panne totale | `systemctl restart autofs` (⚠️ détruit les montages actifs) |

## Diagnostic

```bash
sudo automount -m                      # maps chargées
journalctl -u autofs                   # logs du service
grep '/mnt/local/data' /proc/self/mounts   # lire la table SANS déclencher le montage
sudo systemctl stop autofs && sudo automount -f -v   # démon au premier plan, verbeux
```

> [!tip] Deux pièges de diagnostic classiques
> 1. **`findmnt <chemin>` accède au chemin, donc déclenche l'automontage** — sur un point non monté il sort en rc=1 sans rien afficher (illusion d'échec), mais juste après le montage existe. Lire `/proc/self/mounts` pour observer sans perturber.
> 2. **Un vrai échec de montage (source inexistante) n'apparaît pas dans `journalctl -u autofs`.** Seul `automount -f -v` au premier plan le montre — et il faut solliciter l'accès **depuis un autre terminal**.

| Symptôme | Cause | Solution |
|---|---|---|
| L'accès ne monte rien | erreur de syntaxe dans la map | `automount -f -v`, corriger |
| `Permission denied` NFS avec SELinux | booléen bloquant | `setsebool -P use_nfs_home_dirs on` |
| Type `xfs` au lieu de `nfs4` | serveur = machine locale (bind) | serveur NFS distant |

## Alternatives

- **systemd automount** : option `x-systemd.automount` dans fstab (ou unité `.automount`) — bien pour quelques points fixes déjà dans fstab.
- **fstab classique** (`_netdev`) : le plus simple pour un montage NFS unique et permanent.
- **autofs** gagne dès qu'il y a des **jokers** ou un grand parc de montages.

## Points clés

- **autofs monte au 1er accès et démonte après `--timeout`** — l'inverse de fstab.
- Config : **`/etc/auto.master.d/*.autofs`** (parent → map) puis maps **indirectes / directes (`/-`) / à joker (`*` + `&`)**.
- **La map joker** monte des centaines de homes NFS en 2 lignes.
- **`reload` plutôt que `restart`** (préserve les montages) ; les clés d'une map sont relues à chaque accès sans rechargement.
- **`findmnt` déclenche le montage** → observer via `/proc/self/mounts` ; les échecs réels ne se voient qu'avec `automount -f -v`.
- **NFS `soft`** pour du non-critique, **`hard`** (défaut) sinon ; un serveur NFS local ne produit qu'un bind.

## Liens

- [[Disques, partitions & montage]] · [[Stockage réseau (NFS, SMB, iSCSI)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [autofs — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/autofs/)
