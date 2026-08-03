---
created: 25.06.2026 | 10:30
tags:
  - homelab
  - proxmox
  - docker
  - k3s
---
# La stack logicielle (Proxmox, Docker, k3s)

## Les couches logicielles d'un homelab

Sur le [[Choisir son matériel|matériel]], on empile des couches. Le homelab moderne combine typiquement **hyperviseur → conteneurs → (orchestration)** :

```
┌─────────────────────────────────────────────┐
│ Services (apps self-hosted)                    │
├─────────────────────────────────────────────┤
│ Docker / Compose   (ou k3s pour apprendre K8s) │
├─────────────────────────────────────────────┤
│ VM / LXC (Proxmox)                             │
├─────────────────────────────────────────────┤
│ Matériel + Linux                               │
└─────────────────────────────────────────────┘
```

## La base : Proxmox (l'hyperviseur)

[[Proxmox VE (présentation)|Proxmox VE]] est le **choix par défaut** du homelab : il transforme ton nœud en [[Hyperviseurs (type 1 vs type 2)|hyperviseur]] avec une interface web, et fait tourner **VM** (KVM) **et** **conteneurs [[Créer des VM & des conteneurs LXC|LXC]]**.

> Pourquoi Proxmox en base : tu peux **cloisonner** tes usages (une VM Docker, un LXC pour un service, une VM de test à casser), prendre des **snapshots** avant chaque expérimentation, et tout gérer depuis le navigateur. C'est le couteau suisse du homelab.

## La couche conteneurs : Docker / Compose

Dans une VM (ou un LXC), on installe [[Installer Docker|Docker]] et on déploie les services en [[Docker Compose|Compose]] :

```yaml
# un service self-hosted typique, en Compose
services:
  app:
    image: une-app
    volumes: ["data:/data"]            # [[Les volumes (persister les données)|persistance]]
    labels: ["traefik.enable=true"]    # routé par [[Traefik & Caddy (reverse proxy modernes)|Traefik]]
volumes:
  data:
```

> [[Docker Compose|Compose]] est le **format de référence** du self-hosting : un fichier par stack, versionnable, reproductible. La plupart des apps self-hosted fournissent un `docker-compose.yml` prêt à l'emploi.

## La couche orchestration (optionnelle) : k3s

Pour **apprendre [[Introduction à Kubernetes|Kubernetes]]** sans serveur lourd, **k3s** est une distribution K8s **légère** (un binaire, faible empreinte), idéale en homelab (mini-PC, Raspberry Pi).

| | Docker Compose | k3s (Kubernetes) |
|---|---|---|
| Complexité | simple | élevée |
| Pour | la **plupart** des homelabs | **apprendre K8s**, simuler la prod |
| Empreinte | légère | k3s = K8s allégé (mais reste plus lourd que Compose) |

> [!tip] Compose d'abord, k3s pour apprendre
> Pour **héberger** des services, [[Docker Compose|Compose]] suffit largement et reste plus simple. On ajoute **k3s** quand l'objectif est d'**apprendre Kubernetes** (manifestes, Ingress, Helm) dans un environnement réaliste. Ne pas mettre k3s « parce qu'il faut du K8s » si Compose répond au besoin.

## Combinaisons typiques

```
Simple / efficace   : Proxmox → 1 VM Docker → Compose (la majorité des homelabs)
Tout conteneur léger: Proxmox → LXC pour chaque service
Apprendre K8s       : Proxmox → 1-3 VM → k3s (cluster)
Minimaliste         : 1 machine + Docker (sans Proxmox)
```

> [!tip] Reproductibilité dès la stack
> Quelle que soit la couche, viser le **[[Qu'est-ce que l'Infrastructure as Code|code]]** : `docker-compose.yml` versionnés, voire [[Ansible (les bases)|Ansible]] pour configurer les VM. Ainsi, un nœud qui meurt se **reconstruit** depuis [[🌿 Git (MOC)|Git]] (rappel du [[Par où commencer (la démarche)|réflexe reproductible]]).

## Alternatives à connaître

| Outil | Note |
|---|---|
| **Proxmox** | l'hyperviseur de référence du homelab |
| **TrueNAS** | NAS + virtualisation/conteneurs (orienté stockage) |
| **Portainer** | interface web pour gérer Docker/Compose |
| **k3s / k0s** | Kubernetes léger pour apprendre |

## Points clés

- Stack type : **Proxmox** (hyperviseur, VM+LXC) → **Docker/Compose** (services) → **k3s** (optionnel, pour apprendre K8s).
- **Proxmox** = base par défaut : cloisonner, snapshots, web UI.
- **Compose** = format de référence du self-hosting (1 fichier/stack, reproductible) ; suffit pour la plupart.
- **k3s** = Kubernetes léger → pour **apprendre K8s**, pas indispensable pour héberger.
- Viser le **reproductible** (Compose/Ansible versionnés) dès le départ.

## Liens

- [[Choisir son matériel]] · [[Proxmox VE (présentation)]] · [[Créer des VM & des conteneurs LXC]]
- [[Docker Compose]] · [[Introduction à Kubernetes]] · [[Qu'est-ce que l'Infrastructure as Code]]
- [[🏠 HomeLab (MOC)]]
