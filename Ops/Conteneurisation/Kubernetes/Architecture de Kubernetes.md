---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - architecture
---
# Architecture de Kubernetes

Un cluster Kubernetes se divise en deux rôles : le **control plane** (le cerveau qui décide) et les **nodes** (les machines qui exécutent).

```
┌──────────── CONTROL PLANE (le cerveau) ────────────┐
│  API Server  ·  etcd  ·  Scheduler  ·  Controllers  │
└─────────────────────────┬───────────────────────────┘
                          │ (ordres / état)
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
   ┌─────────┐       ┌─────────┐       ┌─────────┐
   │  NODE 1 │       │  NODE 2 │       │  NODE 3 │   ← machines
   │ kubelet │       │ kubelet │       │ kubelet │
   │  Pods   │       │  Pods   │       │  Pods   │   ← tes conteneurs
   └─────────┘       └─────────┘       └─────────┘
```

## Le control plane (le cerveau)

Il prend les décisions et maintient l'[[Introduction à Kubernetes|état désiré]].

| Composant | Rôle |
|---|---|
| **API Server** | la **porte d'entrée** unique : tout passe par lui ([[kubectl & les manifestes|kubectl]], les composants, toi). API REST. |
| **etcd** | la **base de données** clé-valeur : stocke **tout** l'état du cluster (la « source de vérité »). |
| **Scheduler** | décide **sur quel node** placer chaque nouveau [[Pods|pod]] (selon ressources, contraintes). |
| **Controller Manager** | fait tourner les **boucles de réconciliation** (replace les pods manquants, etc.). |

> Tout dialogue avec l'**API Server** ; lui seul écrit dans **etcd**. Perdre etcd = perdre l'état du cluster → on le **sauvegarde** précieusement.

## Les nodes (les muscles)

Chaque node est une machine (physique ou VM) qui **exécute les pods**. Composants présents sur chaque node :

| Composant | Rôle |
|---|---|
| **kubelet** | l'**agent** : reçoit les ordres de l'API Server et lance/surveille les pods sur sa machine |
| **kube-proxy** | gère le **réseau** du node (règles pour router le trafic vers les pods → [[Services (réseau)]]) |
| **Container runtime** | exécute réellement les conteneurs ([[L'écosystème des conteneurs (OCI, moteurs, runtimes)|containerd]] via **CRI**) |

## Comment une demande circule

Exemple : tu déclares « 3 répliques » via [[kubectl & les manifestes|kubectl]].

```
1. kubectl → API Server (l'ordre est validé, écrit dans etcd)
2. Controller Manager voit "il faut 3 pods" → en crée la définition
3. Scheduler choisit les nodes où les placer
4. kubelet du node concerné lance les pods (via le runtime)
5. Si un pod meurt → le controller le voit → on en recrée un (réconciliation)
```

> C'est la mise en pratique du modèle déclaratif : aucun composant ne « pilote » à la main ; chacun observe l'état et agit pour le rapprocher du désiré.

## Notions d'opérateur

| Notion | À savoir |
|---|---|
| **Haute dispo du control plane** | plusieurs nodes control plane (etcd répliqué) pour éviter le point unique de panne |
| **Distributions** | managées (cloud), ou légères pour apprendre : **k3s**, **kind**, **minikube** |
| **Add-ons** | DNS interne (CoreDNS), réseau (CNI), [[Ingress (exposer ses services)|ingress controller]] |

## Points clés

- 2 rôles : **control plane** (décide) + **nodes** (exécutent).
- Control plane : **API Server** (porte d'entrée), **etcd** (état/source de vérité), **Scheduler** (placement), **Controllers** (réconciliation).
- Node : **kubelet** (agent), **kube-proxy** (réseau), **runtime** (containerd via CRI).
- Tout passe par l'**API Server** ; **etcd** se sauvegarde.
- Pour apprendre en local : **k3s / kind / minikube**.

## Liens

- [[Introduction à Kubernetes]] · [[kubectl & les manifestes]] · [[Pods]] · [[Services (réseau)]]
- [[L'écosystème des conteneurs (OCI, moteurs, runtimes)]]
- [[🐳 Conteneurisation (MOC)]]
