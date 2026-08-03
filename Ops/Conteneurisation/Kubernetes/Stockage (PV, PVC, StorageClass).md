---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - stockage
  - volumes
---
# Stockage (PV, PVC, StorageClass)

## Le problème : persister dans un cluster

Comme les conteneurs Docker, les [[Pods|pods]] sont **éphémères** : leurs données disparaissent à la recréation. Et dans un **cluster**, un pod peut renaître sur **un autre node** → il faut un stockage **accessible depuis n'importe quel node**. C'est plus complexe que les [[Les volumes (persister les données)|volumes Docker]] (mono-machine).

Kubernetes sépare le problème en deux rôles : **fournir** du stockage (PV) et **en demander** (PVC).

## Les 3 objets

| Objet | Rôle | Analogie |
|---|---|---|
| **PersistentVolume (PV)** | un **morceau de stockage** disponible dans le cluster | une place de parking existante |
| **PersistentVolumeClaim (PVC)** | une **demande** de stockage par une app | un ticket « je veux une place de 10 Go » |
| **StorageClass** | comment **provisionner** du stockage **à la demande** | le service qui crée la place automatiquement |

> Le pod réclame un **PVC** ; Kubernetes le lie à un **PV** (existant ou créé via une **StorageClass**). L'app ne connaît que son PVC, pas les détails du stockage sous-jacent.

## Le flux moderne (provisionnement dynamique)

En pratique, on ne crée pas les PV à la main : une **StorageClass** les **génère automatiquement** quand un PVC arrive.

```yaml
# 1. La demande (PVC)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard        # quelle StorageClass utiliser
  resources:
    requests:
      storage: 10Gi
```

```yaml
# 2. L'utiliser dans un pod
spec:
  containers:
    - name: db
      image: postgres:16
      volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data             # référence le PVC ci-dessus
```

## Les modes d'accès

| Mode | Signifie |
|---|---|
| **ReadWriteOnce** (RWO) | monté en lecture/écriture par **un seul node** (le plus courant : bases) |
| **ReadOnlyMany** (ROX) | lecture seule par plusieurs nodes |
| **ReadWriteMany** (RWX) | lecture/écriture par plusieurs nodes (nécessite un stockage adapté, ex. NFS) |

## Stateless vs Stateful

> [!tip] Pour une base de données : StatefulSet + PVC
> Un [[Deployments (ReplicaSets & déploiements)|Deployment]] convient aux apps **sans état**. Pour une app **avec état** (base de données), on utilise un **StatefulSet** : chaque pod a une **identité stable** et son **propre PVC** (via `volumeClaimTemplates`), pour que la donnée suive le pod. C'est la bonne façon de faire tourner une base dans Kubernetes.

## Points clés

- Pods éphémères + multi-node → besoin d'un stockage persistant et déplaçable.
- **PV** (le stockage) ↔ **PVC** (la demande de l'app) ↔ **StorageClass** (provisionnement **dynamique**).
- L'app référence un **PVC** ; les détails du stockage lui sont transparents.
- Modes d'accès : **RWO** (1 node, cas courant), ROX, **RWX** (multi-node, stockage spécial).
- Données avec état (bases) → **StatefulSet** + PVC, pas un Deployment.

## Liens

- [[Pods]] · [[Deployments (ReplicaSets & déploiements)]] · [[Les volumes (persister les données)]]
- [[🐳 Conteneurisation (MOC)]]
