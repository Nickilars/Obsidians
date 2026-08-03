---
created: 23.06.2026 | 14:30
tags:
  - conteneurs
  - fondamentaux
  - oci
  - runtime
---
# L'écosystème des conteneurs (OCI, moteurs, runtimes)

« Conteneur » est souvent confondu avec « Docker ». En réalité, c'est un **écosystème standardisé** où Docker n'est qu'un acteur. Comprendre les couches évite bien des confusions.

## L'OCI : le standard qui rend tout interopérable

L'<mark style="background: #ADCCFFA6;">OCI</mark> (*Open Container Initiative*) est l'organisme qui **normalise** les conteneurs via trois spécifications :

| Spécification | Définit… |
|---|---|
| **Image spec** | le format d'une [[Qu'est-ce qu'un conteneur|image]] (les couches, les métadonnées) |
| **Runtime spec** | comment **exécuter** un conteneur à partir d'une image |
| **Distribution spec** | comment **distribuer** les images (les registres) |

> [!tip] Pourquoi l'OCI change tout
> Grâce à ces standards, une image construite avec **Docker** peut tourner avec **Podman**, être stockée dans **n'importe quel registre** et exécutée par **n'importe quel runtime**. Pas de verrou propriétaire — c'est la même idée que les standards du web.

## Les 3 couches d'exécution

On empile trois niveaux, du plus haut (ce que tu utilises) au plus bas (ce qui parle au noyau) :

```
┌───────────────────────────────────────────────┐
│  MOTEUR / CLI   (Docker, Podman, nerdctl)       │  ← ce que TU utilises
│  build, push, gestion, expérience utilisateur   │
├───────────────────────────────────────────────┤
│  RUNTIME HAUT NIVEAU  (containerd, CRI-O)        │  ← gère images & cycle de vie
├───────────────────────────────────────────────┤
│  RUNTIME BAS NIVEAU   (runc, crun)               │  ← crée le conteneur (namespaces/cgroups)
├───────────────────────────────────────────────┤
│  NOYAU LINUX  (namespaces, cgroups)              │
└───────────────────────────────────────────────┘
```

| Couche | Rôle | Exemples |
|---|---|---|
| **Moteur / CLI** | l'outil que tu pilotes (build, run, push) | Docker, Podman, nerdctl |
| **Runtime haut niveau** | gère les images et le cycle de vie | **containerd**, CRI-O |
| **Runtime bas niveau** | crée concrètement le conteneur via le [[Comment fonctionnent les conteneurs|noyau]] | **runc**, crun |

> Exemple : quand tu tapes `docker run`, Docker délègue à **containerd**, qui appelle **runc**, qui utilise les **namespaces/cgroups** du noyau. Tu ne vois que la commande ; trois couches travaillent dessous.

## Les principaux moteurs

| Moteur | Particularité |
|---|---|
| **Docker** | le plus répandu, écosystème complet → sous-thème B |
| **Podman** | sans démon (*daemonless*), **rootless** par défaut, compatible Docker → sous-thème H |
| **containerd** | runtime utilisé par Docker **et** par [[🐳 Conteneurisation (MOC)|Kubernetes]] |
| **nerdctl** | CLI façon Docker, directement sur containerd |

## Et Kubernetes là-dedans ?

[[🐳 Conteneurisation (MOC)|Kubernetes]] (sous-thème G) **orchestre** des conteneurs mais ne les exécute pas lui-même : il s'appuie sur un runtime via l'interface **CRI** (*Container Runtime Interface*), généralement **containerd**. (Docker n'est plus utilisé directement par Kubernetes depuis quelques versions — mais les images Docker, étant **OCI**, fonctionnent toujours.)

## Points clés

- **OCI** = standards (image, runtime, distribution) → interopérabilité totale (une image marche partout).
- 3 couches : **moteur/CLI** (Docker/Podman) → **runtime haut niveau** (containerd) → **runtime bas niveau** (runc) → noyau.
- Docker n'est qu'un moteur parmi d'autres ; **Podman** (rootless), **containerd** (cœur de K8s).
- Kubernetes orchestre et délègue l'exécution à un runtime via **CRI** (souvent containerd).
- Une image **OCI** (même construite par Docker) tourne avec n'importe quel outil conforme.

## Liens

- [[Qu'est-ce qu'un conteneur]] · [[Comment fonctionnent les conteneurs]] · [[Conteneurs vs machines virtuelles]]
- [[🐳 Conteneurisation (MOC)]]
