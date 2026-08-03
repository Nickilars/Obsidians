---
created: 03.08.2026 | 11:10
tags:
  - linux
  - stockage
  - swap
  - mémoire
---
# Le swap

Le **swap** est un espace disque servant d'extension à la RAM : quand la mémoire se remplit, le noyau y déplace les pages inactives. C'est une **soupape de sécurité** contre les pics — pas un substitut de RAM (le disque est ~1000× plus lent) : un système qui swappe en permanence manque de mémoire. Sans swap, la saturation déclenche l'**OOM killer** ; le swap permet aussi l'**hibernation** (copie de la RAM sur disque). Voir aussi [[Disques, partitions & montage]].

```bash
free -h                    # RAM + swap utilisés
swapon --show              # espaces de swap actifs (type, taille, priorité)
sysctl -n vm.swappiness    # agressivité du swap
```

## Créer un swap file (méthode recommandée)

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=512 status=none  # créer le fichier (PAS fallocate !)
sudo chmod 0600 /swapfile     # obligatoire : la mémoire swappée peut contenir des secrets
sudo mkswap /swapfile         # initialiser comme espace de swap
sudo swapon /swapfile         # activer
sudo swapoff /swapfile        # désactiver
```

> [!warning] Jamais `fallocate`/`truncate` sur ext4
> Ils créent un fichier « à trous » → `swapon` échoue avec `swapfile has holes`. Toujours `dd`. Et `mkswap` refuse un fichier aux permissions trop ouvertes (`insecure permissions 0644`). Sur **Btrfs**, cas particulier : `btrfs filesystem mkswapfile --size 512M /swapfile` (NOCOW, non compressé).

## Partition de swap et priorités

```bash
sudo mkswap /dev/sdb1
sudo swapon --priority 10 /dev/sdb1   # PRIO 0-32767 : le plus haut est rempli d'abord
```

À priorité **égale**, les swaps sont utilisés **en parallèle** (striping façon RAID 0) — utile pour répartir sur plusieurs disques. La partition reste l'approche classique pour l'hibernation.

## Swap compressé : zram et zswap

| Aspect | **zram** | **zswap** |
|---|---|---|
| Principe | disque de swap compressé **en RAM** | cache compressé **devant** un swap disque |
| I/O disque | aucun | oui, mais réduits |
| Besoin d'un disque | non | oui (swap existant) |
| Cas d'usage | peu de RAM, pas de disque dédié (défaut Fedora) | accélérer un swap disque existant |

```bash
# zram manuel (sinon paquet zram-generator, config /etc/systemd/zram-generator.conf)
sudo modprobe zram
ZDEV=$(sudo zramctl --find --size 256M --algorithm zstd)
sudo mkswap "$ZDEV" && sudo swapon --priority 100 "$ZDEV"
zramctl "$ZDEV"                                   # colonne COMPR = données après compression

echo 1 | sudo tee /sys/module/zswap/parameters/enabled   # activer zswap
```

Le zram ne se met **pas dans fstab** — géré par `zram-generator`.

## Persistance via /etc/fstab

```bash
sudo blkid -s UUID -o value /dev/sdb1   # UUID de la partition
```

```
UUID=e28f4374-0322-4875-922c-bfe3f274d461 none swap sw,pri=10 0 0
/swapfile none swap sw 0 0
```

> [!warning] Tester avant de rebooter
> Une ligne fstab erronée **bloque le boot**. Sauvegarder (`cp -a /etc/fstab /etc/fstab.bak`) puis valider avec `sudo swapon -a` — aucune erreur = OK.

## Régler la swappiness

`vm.swappiness` (0–200 depuis le noyau 5.8, défaut 60) règle la propension du noyau à swapper :

| Contexte | Valeur |
|---|---|
| Serveur avec assez de RAM | **10** (swap en dernier recours) |
| Machine générale | 30 |
| Avec zram ou NVMe | 100+ (swapper coûte peu) |

```bash
echo "vm.swappiness = 10" | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl -p /etc/sysctl.d/99-swappiness.conf
```

> [!info] Piège RHEL : le profil tuned
> Sur RHEL, le profil **tuned** actif impose sa propre swappiness (`throughput-performance` → 10, `virtual-guest` → 30). Priorité : `/etc/sysctl.d/` **gagne** sur tuned, qui gagne sur le défaut noyau — mais `tuned-adm verify` échouera alors (comportement voulu, pas une panne). Vérifier avec `tuned-adm active`. Autre piège : **supprimer** le fichier sysctl.d ne restaure rien (la valeur vit en mémoire jusqu'au reboot) → `sudo sysctl -w vm.swappiness=30` pour revenir en arrière.

## Dimensionnement (recommandations Red Hat)

| RAM | Swap | Avec hibernation |
|---|---|---|
| ≤ 2 Go | 2 × RAM | 3 × RAM |
| 2–8 Go | = RAM | 2 × RAM |
| 8–64 Go | ≥ 4 Go | 1,5 × RAM |
| > 64 Go | ≥ 4 Go | déconseillée |

La vieille règle « 2 × la RAM » ne vaut plus que pour les petites configs — sur serveur moderne, **4 à 8 Go** suffisent.

## Sécurité & cas particuliers

- **Toujours `0600`** sur un swap file (pages mémoire = clés, mots de passe potentiels).
- **Chiffrer le swap** sur système sensible : volume [[Chiffrement de disque (LUKS)|LUKS]] dédié, ou clé éphémère via `/etc/crypttab` (régénérée à chaque boot — incompatible hibernation).
- **Kubernetes** : kubelet a longtemps refusé le swap (`failSwapOn`) ; le support `NodeSwap` est stable en v1.34 mais **à activer explicitement** (cgroup v2, défaut `NoSwap`) → vérifier la politique du cluster avant d'ajouter du swap sur un nœud.
- **Prévention OOM** : `systemd-oomd` (défaut Fedora/Ubuntu Desktop) ou `earlyoom` tuent un processus **avant** le gel complet — utile avec zram ou gros swap.

| Symptôme | Cause | Solution |
|---|---|---|
| `insecure permissions 0644` | swap file trop ouvert | `chmod 0600` puis `mkswap` |
| `swapfile has holes` | créé avec fallocate | recréer avec `dd` |
| Swap absent après reboot | pas d'entrée fstab | ajouter la ligne, tester `swapon -a` |
| Latence, swap permanent | swappiness trop haute / tuned | baisser à 10, `tuned-adm active` |

## Points clés

- **Swap = soupape**, pas un substitut de RAM ; il évite l'OOM killer et permet l'hibernation.
- **Swap file : `dd` (jamais fallocate sur ext4) + `chmod 0600` + `mkswap` + `swapon`** ; Btrfs a sa commande dédiée.
- **Priorités** : plus haut = rempli d'abord ; égales = striping parallèle.
- **zram** = swap compressé en RAM (pas de disque) ; **zswap** = cache devant un swap disque existant.
- **`vm.swappiness = 10` sur serveur**, ≥ 100 avec zram ; attention au profil **tuned** sur RHEL.
- **Persistance par UUID dans fstab**, validée avec `swapon -a` avant reboot.
- **4–8 Go suffisent** sur un serveur moderne ; chiffrer le swap sur système sensible.

## Liens

- [[Disques, partitions & montage]] · [[Chiffrement de disque (LUKS)]] · [[Surveiller l'espace disque (df, du)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [Le swap — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/swap/)
