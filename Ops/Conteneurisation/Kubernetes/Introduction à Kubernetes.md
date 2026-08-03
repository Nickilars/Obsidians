---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - introduction
---
# Introduction à Kubernetes

## Le problème : et au-delà d'une machine ?

[[Docker Compose|Compose]] orchestre des conteneurs **sur une machine**. Mais en production réelle, on veut : répartir des conteneurs sur **plusieurs serveurs**, **redémarrer** automatiquement ce qui tombe, **scaler** selon la charge, déployer **sans coupure**, équilibrer le trafic. Le faire à la main est ingérable.

<mark style="background: #ADCCFFA6;">Kubernetes</mark> (souvent **K8s**) est l'**orchestrateur** standard : il pilote un **cluster** de machines et y fait tourner tes conteneurs de façon fiable, à l'échelle, automatiquement.

> Image : Compose est un chef qui gère **une cuisine** ; Kubernetes est le directeur qui coordonne **toutes les cuisines d'une chaîne de restaurants** — il place le travail, remplace le personnel absent, ajuste selon l'affluence.

## L'idée centrale : l'état désiré (déclaratif)

C'est LE concept à comprendre. Tu ne donnes pas des ordres impératifs (« lance ce conteneur ici »). Tu **déclares l'état souhaité** (« je veux **3** répliques de cette app, toujours »), et Kubernetes **travaille en continu** pour que la réalité corresponde.

```
Tu déclares :  "3 répliques de l'app"
Un nœud tombe → il n'en reste que 2
Kubernetes :   en relance 1 automatiquement → retour à 3
```

> C'est la **boucle de réconciliation** : Kubernetes compare en permanence l'**état réel** à l'**état désiré** et corrige l'écart. Tu décris le *quoi*, pas le *comment*.

## Ce que Kubernetes apporte

| Capacité | Détail |
|---|---|
| **Auto-réparation** | redémarre/replace les conteneurs défaillants |
| **Scaling** | augmente/réduit le nombre de répliques (manuel ou auto) |
| **Déploiements progressifs** | *rolling updates* et *rollback* sans coupure |
| **Service discovery & load balancing** | les conteneurs se trouvent et le trafic est réparti |
| **Gestion de la config & des secrets** | séparés du code |
| **Orchestration du stockage** | branche des volumes automatiquement |

## Le vocabulaire de base

| Terme | C'est quoi |
|---|---|
| **Cluster** | l'ensemble des machines gérées par Kubernetes |
| **Node** (nœud) | une machine du cluster → [[Architecture de Kubernetes]] |
| **Pod** | la plus petite unité déployable (1+ conteneurs) → [[Pods]] |
| **Deployment** | gère un ensemble de pods identiques → [[Deployments (ReplicaSets & déploiements)]] |
| **Service** | un point d'accès stable vers des pods → [[Services (réseau)]] |
| **Manifeste** | un fichier YAML décrivant un objet → [[kubectl & les manifestes]] |
| **kubectl** | la CLI pour piloter le cluster |

## Quand (ne pas) utiliser Kubernetes

> [!warning] Kubernetes a un coût de complexité réel
> C'est puissant **mais lourd** à apprendre et opérer. Pour une petite appli sur un serveur, [[Docker Compose|Compose]] suffit largement. Kubernetes se justifie quand tu as besoin de **mise à l'échelle, haute disponibilité, multi-machines**. Ne l'adopte pas par défaut.

| Contexte | Outil |
|---|---|
| Dev, petite appli, un serveur | **Compose** |
| Prod à l'échelle, haute dispo, multi-serveurs | **Kubernetes** |
| K8s « clé en main » | distributions managées (cloud) ou légères (k3s, kind en local) |

## Points clés

- Kubernetes = orchestrateur de conteneurs sur un **cluster** (plusieurs machines).
- Modèle **déclaratif** : tu décris l'**état désiré**, K8s réconcilie en continu (auto-réparation).
- Apporte : auto-réparation, scaling, rolling updates, service discovery, config/secrets, stockage.
- **Complexe** → réservé à l'échelle/HA ; sinon **Compose**.
- Briques : cluster, node, **pod**, deployment, service, manifeste, **kubectl**.

## Liens

- [[Architecture de Kubernetes]] · [[kubectl & les manifestes]] · [[Pods]]
- [[Docker Compose]]
- [[🐳 Conteneurisation (MOC)]]
