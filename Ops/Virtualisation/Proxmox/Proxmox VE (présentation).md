---
created: 24.06.2026 | 17:30
tags:
  - virtualisation
  - proxmox
---
# Proxmox VE (présentation)

## Qu'est-ce que Proxmox VE

<mark style="background: #ADCCFFA6;">Proxmox VE</mark> (*Virtual Environment*) est une plateforme de virtualisation **open source, tout-en-un** : un [[Hyperviseurs (type 1 vs type 2)|hyperviseur Type 1]] avec une **interface web** complète, qui gère à la fois des **machines virtuelles** et des **conteneurs**. Très populaire en **homelab** et en PME — l'alternative libre à VMware vSphere.

> Proxmox s'installe directement sur le serveur (Type 1, bare-metal) ; il est bâti sur **Debian** + [[KVM & libvirt (la virtualisation Linux)|KVM]] (pour les VM) + **LXC** (pour les conteneurs). Tu administres tout via un navigateur, sans ligne de commande obligatoire.

## Sa particularité : VM **et** conteneurs LXC

Proxmox gère **deux** types de charges, et c'est sa force :

| Type | Technologie | Quand l'utiliser |
|---|---|---|
| **VM (QEMU/KVM)** | [[Qu'est-ce que la virtualisation|virtualisation]] complète | OS différent (Windows), isolation forte, kernel dédié |
| **Conteneur LXC** | conteneur **système** Linux | service Linux léger, démarrage rapide, peu de RAM |

> [!tip] LXC ≠ Docker
> Un **conteneur LXC** est un conteneur **système** : il ressemble à une petite VM Linux (init, plusieurs processus, on s'y connecte en SSH), mais [[Comment fonctionnent les conteneurs|partage le noyau de l'hôte]] (léger). [[Qu'est-ce qu'un conteneur|Docker]], lui, est un conteneur **applicatif** (un process, éphémère). Proxmox utilise LXC pour faire tourner des « serveurs Linux légers » ; on peut ensuite faire tourner Docker **dans** une VM ou un LXC.

## L'interface & l'architecture

```
Navigateur (https://proxmox:8006)
        │
   ┌────▼─────────────────────────────┐
   │  Proxmox VE (sur Debian)           │
   │  ├─ KVM/QEMU  → les VM             │
   │  ├─ LXC       → les conteneurs     │
   │  ├─ stockage (local, ZFS, Ceph…)   │
   │  └─ réseau (bridges, VLAN)         │
   └────────────────────────────────────┘
        Matériel physique (le "node")
```

- **Interface web** sur le port `8006` : créer/cloner/migrer des VM et LXC à la souris.
- **CLI** disponible pour les habitués : `qm` (VM), `pct` (conteneurs LXC).
- Un serveur Proxmox = un **node** ; plusieurs nodes forment un **[[Cluster, haute disponibilité & sauvegarde|cluster]]** (sous-thème suivant).

## Le stockage

Proxmox supporte plusieurs back-ends de stockage pour les disques de VM et les sauvegardes :

| Type | Note |
|---|---|
| **local / LVM** | disque du serveur ([[LVM (volumes logiques)|LVM]]) |
| **ZFS** | système de fichiers avancé (snapshots, compression, intégrité) |
| **Ceph** | stockage **distribué** sur plusieurs nodes → indispensable pour la [[Cluster, haute disponibilité & sauvegarde|haute dispo]] |
| **NFS / partages réseau** | stockage partagé externe |

## Pourquoi Proxmox plait

| Atout | Détail |
|---|---|
| **Tout-en-un** | VM + conteneurs + stockage + sauvegarde + cluster, une seule interface |
| **Open source** | gratuit (support payant en option), pas de licence VMware |
| **Web UI** | accessible sans expertise CLI |
| **Communauté** | très active (homelab, PME) |

## Points clés

- **Proxmox VE** = plateforme de virtualisation **open source tout-en-un** (Type 1, sur Debian), pilotée par une **interface web** (port 8006).
- Gère **VM (KVM)** *et* **conteneurs LXC** — sa force.
- **LXC** = conteneur **système** (≈ petite VM Linux, noyau partagé) ≠ **Docker** (applicatif).
- CLI : `qm` (VM), `pct` (LXC) ; stockage local/ZFS/**Ceph**/NFS.
- Alternative libre à VMware, populaire en homelab/PME.

## Liens

- [[Hyperviseurs (type 1 vs type 2)]] · [[KVM & libvirt (la virtualisation Linux)]] · [[Qu'est-ce qu'un conteneur]]
- [[Créer des VM & des conteneurs LXC]] · [[Cluster, haute disponibilité & sauvegarde]]
- [[🖥️ Virtualisation (MOC)]]
