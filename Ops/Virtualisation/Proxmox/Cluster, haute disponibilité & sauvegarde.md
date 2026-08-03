---
created: 24.06.2026 | 17:30
tags:
  - virtualisation
  - proxmox
  - cluster
  - haute-disponibilite
---
# Cluster, haute disponibilité & sauvegarde

Un seul serveur [[Proxmox VE (présentation)|Proxmox]] (*node*) a une limite : s'il tombe, **tout** s'arrête. Regrouper plusieurs nodes en **cluster** permet de gérer l'ensemble d'un coup et d'assurer la **continuité** en cas de panne.

## Le cluster Proxmox

Un <mark style="background: #ADCCFFA6;">cluster</mark> = plusieurs nodes Proxmox administrés comme **un seul** système, via **une** interface web.

| Apport du cluster | Détail |
|---|---|
| **Administration centralisée** | gérer toutes les VM/LXC de tous les nodes depuis une UI |
| **Migration** | déplacer une VM d'un node à un autre |
| **Haute disponibilité** | redémarrer automatiquement une VM ailleurs si son node tombe |

```bash
pvecm create mon-cluster        # créer le cluster (sur le 1er node)
pvecm add 192.168.1.10          # ajouter un node au cluster
pvecm status                    # état du cluster
```

> Proxmox utilise **Corosync** pour la communication entre nodes. Un **quorum** (majorité de nodes d'accord) est nécessaire pour éviter le *split-brain* (deux moitiés qui se croient seules maîtres) → un cluster sain a un **nombre impair** de nodes (3 minimum recommandé pour la HA).

## La migration de VM

```
Node 1 (surchargé / à redémarrer)  ──migration──►  Node 2
```

| Type | Effet |
|---|---|
| **Migration à froid** | VM arrêtée, déplacée, redémarrée |
| **Migration à chaud** (*live*) | VM déplacée **sans coupure** (la RAM est copiée en direct) |

> La migration à chaud exige un **stockage partagé** (Ceph/NFS) : les deux nodes doivent accéder au même disque. C'est ce qui permet de vider un serveur pour maintenance **sans interruption** de service.

## La haute disponibilité (HA)

La <mark style="background: #FF5582A6;">haute disponibilité</mark> automatise la reprise : si un node tombe, le cluster **redémarre ses VM sur un autre node** automatiquement.

```
Node 2 tombe en panne  →  le cluster le détecte  →  ses VM redémarrent sur Node 1/3
```

> [!warning] HA ≠ zéro coupure
> La HA **redémarre** les VM ailleurs (quelques minutes d'indisponibilité, la VM reboote) — ce n'est pas de la tolérance de panne instantanée. Et elle suppose un **stockage partagé** (sinon le node mort emporte les disques). Pour viser un meilleur [[SLI, SLO & SLA|SLO]], on combine HA + redondance applicative.

## Le stockage partagé : Ceph

Pour la migration à chaud et la HA, les disques ne doivent **pas** vivre sur un seul node. **Ceph** (intégré à Proxmox) fournit un stockage **distribué et répliqué** sur tous les nodes :

- chaque disque est **répliqué** sur plusieurs nodes → la perte d'un node ne perd pas les données ;
- tous les nodes voient le **même** stockage → migration/HA possibles.

> Ceph apporte la résilience du **stockage** ; le cluster apporte la résilience du **calcul**. Les deux ensemble = un Proxmox réellement hautement disponible.

## La sauvegarde (le filet indispensable)

> [!danger] Cluster/HA ne remplacent PAS les sauvegardes
> La HA protège d'une **panne matérielle**, pas d'une **erreur humaine** (suppression), d'une corruption ou d'un ransomware. Il faut **toujours** des sauvegardes (rappel de [[Créer des VM & des conteneurs LXC|snapshot ≠ sauvegarde]]).

- **vzdump** : sauvegarde planifiée des VM/LXC.
- **Proxmox Backup Server (PBS)** : serveur dédié, sauvegardes **incrémentales** dédupliquées, vers un stockage **séparé** (et idéalement hors-site).
- Tester la **restauration** régulièrement (une sauvegarde non testée n'en est pas une).

## Points clés

- **Cluster** = plusieurs nodes gérés comme un seul (admin centralisée, migration, HA) ; **Corosync** + **quorum** (nombre impair, 3+).
- **Migration** à froid (arrêt) ou **à chaud** (sans coupure, exige du **stockage partagé**).
- **HA** : redémarre auto les VM d'un node mort sur un autre → quelques min d'indispo (pas du zéro-coupure), suppose stockage partagé.
- **Ceph** : stockage distribué/répliqué → résilience des données + migration/HA.
- **Sauvegardes obligatoires** (vzdump / **PBS**, stockage séparé) : HA ne remplace pas les backups ; tester la restauration.

## Liens

- [[Proxmox VE (présentation)]] · [[Créer des VM & des conteneurs LXC]]
- [[SLI, SLO & SLA]] · [[LVM (volumes logiques)]] · [[Introduction à Kubernetes]]
- [[🖥️ Virtualisation (MOC)]]
