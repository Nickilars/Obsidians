---
created: 25.06.2026 | 10:30
tags:
  - homelab
  - materiel
---
# Choisir son matériel

## Le principe : commencer avec ce qu'on a

Pas besoin d'acheter quoi que ce soit pour débuter un [[Qu'est-ce qu'un homelab|homelab]] : un **vieux PC** ou un **Raspberry Pi** suffit pour les premiers [[Par où commencer (la démarche)|paliers]]. On investit **ensuite**, selon des besoins réels.

## Les options matérielles

| Option | Pour | Note |
|---|---|---|
| **Vieux PC / portable** | démarrer gratuitement | parfait pour apprendre Docker/Proxmox |
| **Raspberry Pi** (ou SBC) | petits services, faible conso | ARM, peu puissant mais silencieux/économe |
| **Mini-PC** (Intel NUC, etc.) | compact, silencieux, efficace | **excellent rapport** perf/conso/bruit ⭐ |
| **Serveur reconditionné** (Dell/HP) | puissance, RAM, disques | puissant mais **bruyant et énergivore** |
| **NAS** | stockage centralisé + quelques services | pour les données/sauvegardes |

> [!tip] Le mini-PC : le sweet spot du homelab moderne
> Un **mini-PC** (type NUC) offre un excellent compromis : assez puissant pour [[Proxmox VE (présentation)|Proxmox]] + plusieurs VM/conteneurs, **silencieux**, **peu gourmand** en électricité, compact. C'est souvent le meilleur premier achat dédié, devant le serveur rack (bruyant, conso élevée — pèse sur la facture d'un lab qui tourne 24/7).

## Dimensionner : RAM, CPU, stockage

| Ressource | Ce qui compte |
|---|---|
| **RAM** | souvent le **premier facteur limitant** (les VM en consomment vite) → viser large |
| **CPU** | nb de cœurs pour faire tourner plusieurs charges ; ARM vs x86 (compatibilité) |
| **Stockage** | **SSD/NVMe** pour le système et les VM (rapide) ; HDD pour les données/médias en volume |
| **Réseau** | Gigabit minimum ; 2.5G/10G si gros transferts |

> Règle pratique : la **RAM** part en premier (chaque VM/[[Créer des VM & des conteneurs LXC|LXC]] en réserve). Préférer un nœud avec **beaucoup de RAM** qu'un CPU surpuissant pour un homelab d'apprentissage.

## Le stockage : SSD vs HDD, et le NAS

| Usage | Choix |
|---|---|
| OS, VM, conteneurs (perf) | **SSD/NVMe** |
| Médias, archives, sauvegardes (volume) | **HDD** (To pas chers) |
| Stockage **partagé** (plusieurs machines) | **NAS** (NFS/SMB) ou serveur dédié |

> Un **NAS** (Synology, ou un Linux + [[Disques, partitions & montage|disques]]) centralise les données et sert de cible de [[Cluster, haute disponibilité & sauvegarde|sauvegarde]]. Pour de la redondance disque : RAID/ZFS (un disque meurt → données préservées — mais **RAID ≠ sauvegarde**).

## Les critères souvent oubliés

| Critère | Pourquoi |
|---|---|
| **Consommation électrique** | un lab tourne **24/7** → la conso pèse sur la facture (mini-PC ≪ serveur rack) |
| **Bruit** | s'il est dans ton bureau/salon, le silence compte |
| **Chaleur / ventilation** | un placard fermé chauffe |
| **Évolutivité** | peux-tu ajouter RAM/disques plus tard ? |
| **Occasion** | le matériel **reconditionné** offre un excellent rapport qualité/prix |

> [!warning] Le coût caché : l'électricité
> Un vieux serveur d'entreprise gratuit peut **coûter cher** en électricité (200-400 W en continu). Un mini-PC moderne consomme ~10-30 W. Sur l'année, la différence dépasse souvent le prix d'achat du mini-PC. À calculer avant de récupérer un « serveur gratuit ».

## Combien de machines ?

```
Débuter / apprendre        → 1 nœud (mini-PC ou vieux PC)
Plus de services / VM      → 1 nœud costaud (beaucoup de RAM)
Tester le clustering / HA  → 3 nœuds (cf. [[Cluster, haute disponibilité & sauvegarde|quorum Proxmox]])
```

## Points clés

- Débuter avec **ce qu'on a** (vieux PC, Pi) ; investir ensuite selon les besoins réels.
- **Mini-PC** = sweet spot (perf/silence/conso) ; serveur reconditionné = puissant mais **bruyant/énergivore**.
- Dimensionner : la **RAM** part en premier ; **SSD/NVMe** pour VM, **HDD** pour le volume.
- **NAS** pour le stockage partagé & sauvegardes (RAID/ZFS ≠ sauvegarde).
- Critères oubliés : **consommation 24/7** (coût caché !), bruit, chaleur, évolutivité.

## Liens

- [[Qu'est-ce qu'un homelab]] · [[Par où commencer (la démarche)]] · [[La stack logicielle (Proxmox, Docker, k3s)]]
- [[Proxmox VE (présentation)]] · [[Disques, partitions & montage]] · [[Cluster, haute disponibilité & sauvegarde]]
- [[🏠 HomeLab (MOC)]]
