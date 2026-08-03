---
created: 25.06.2026 | 11:45
tags:
  - conteneurs
  - alternatives
  - containerd
  - buildah
---
# Buildah, containerd & nerdctl

## L'idée : Docker n'est pas indispensable

Docker est **monolithique** : il fait tout (construire, stocker, exécuter). Mais l'écosystème [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|OCI]] est en réalité un **assemblage de briques** spécialisées, qu'on peut utiliser **sans Docker**. Trois outils reviennent souvent : **Buildah** (construire), **containerd** (exécuter), **nerdctl** (piloter).

> Toutes ces briques produisent et consomment des **images OCI** standard — donc compatibles entre elles et avec Docker/[[Podman (alternative à Docker)|Podman]]. Tu peux construire avec Buildah et exécuter sous containerd ou Kubernetes.

## Buildah — construire des images (sans démon)

<mark style="background: #FFF3A3A6;">Buildah</mark> (Red Hat) sert **uniquement à construire** des images, en rootless et sans démon. Il sait lire un [[Écrire un Dockerfile|Dockerfile]]… mais aussi construire **par script**, sans Dockerfile.

```bash
# Construire depuis un Dockerfile (comme docker build)
buildah build -t mon-app .

# OU construire étape par étape, en script (le mode "natif" Buildah)
ctr=$(buildah from alpine)        # partir d'une image de base
buildah run $ctr apk add python3  # exécuter une commande dans l'image
buildah commit $ctr mon-app       # figer le résultat en image
```

> [!tip] Pourquoi scripter une image ?
> Construire en script (boucles, conditions du shell) est plus souple qu'un [[Écrire un Dockerfile|Dockerfile]] figé. Buildah est souvent le **moteur de build** derrière `podman build`. Compagnon fréquent : **Skopeo**, pour copier/inspecter des images entre [[Les registres d'images|registres]] sans les exécuter ([[skopeo (inspecter & copier des images)|note dédiée]]).

## containerd — le runtime qui fait tourner les conteneurs

<mark style="background: #ADCCFFA6;">containerd</mark> est le **moteur de bas niveau** qui gère réellement le cycle de vie des conteneurs (tirer l'image, monter le système de fichiers, lancer via [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|runc]]). Point clé : **Docker lui-même l'utilise en interne**.

```
Docker  ─┐
Podman  ─┼──► (build OCI) ──► containerd ──► runc ──► conteneur
K8s     ─┘
```

> [!warning] Tu utilises déjà containerd sans le savoir
> [[Architecture de Kubernetes|Kubernetes]] parle aux runtimes via le [[Architecture de Kubernetes|CRI]] (Container Runtime Interface). Depuis l'abandon de `dockershim`, **containerd est le runtime par défaut** de la plupart des clusters K8s. Docker n'est **pas** requis sur les nœuds : c'est containerd qui exécute les [[Pods|pods]].

## nerdctl — la CLI conviviale de containerd

containerd seul s'administre avec `ctr`, un outil **bas niveau et austère**. **nerdctl** lui ajoute une CLI **calquée sur Docker** : mêmes commandes, plus pratiques.

| Tu connais (Docker) | Équivalent nerdctl |
|---|---|
| `docker run -d -p 80:80 nginx` | `nerdctl run -d -p 80:80 nginx` |
| `docker build -t app .` | `nerdctl build -t app .` |
| `docker compose up` | `nerdctl compose up` |

> nerdctl donne l'**ergonomie de Docker** directement sur containerd, et expose des fonctions avancées (images chiffrées, lazy-pulling). Pratique pour travailler au plus près du runtime utilisé par Kubernetes.

## Récap : qui fait quoi

| Outil | Rôle | Remplace, dans Docker… |
|---|---|---|
| **Buildah** | construire des images (rootless, scriptable) | `docker build` |
| **containerd** | exécuter les conteneurs (runtime) | le cœur de `dockerd` |
| **nerdctl** | CLI conviviale pour containerd | la CLI `docker` |
| **runc** | lancer le processus isolé (bas niveau) | identique (Docker l'utilise aussi) |
| **Skopeo** | copier/inspecter des images entre registres | `docker pull`/`push` (sans exécuter) |

## Points clés

- L'écosystème conteneur est **modulaire** : on peut construire/stocker/exécuter **sans Docker**, avec des briques [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|OCI]] interopérables.
- **Buildah** : construit des images en rootless/sans démon, depuis un Dockerfile **ou** en script ; souvent le moteur derrière `podman build`.
- **containerd** : le runtime réel — **Docker l'utilise en interne**, et c'est le **défaut de Kubernetes** (via le CRI, depuis l'abandon de dockershim).
- **nerdctl** : une CLI **type Docker** posée sur containerd (commandes identiques, compose inclus).
- Tout produit des **images OCI** : construire avec l'un, exécuter avec l'autre, sans verrouillage.

## Liens

- [[L'écosystème des conteneurs (OCI, moteurs, runtimes)]] · [[Podman (alternative à Docker)]] · [[Écrire un Dockerfile]]
- [[Architecture de Kubernetes]] · [[Pods]] · [[skopeo (inspecter & copier des images)]]
- [[Les registres d'images]] · [[🐳 Conteneurisation (MOC)]]
