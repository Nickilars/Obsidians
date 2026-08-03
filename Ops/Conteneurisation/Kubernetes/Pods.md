---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - pod
---
# Pods

## La plus petite unité de Kubernetes

Un <mark style="background: #ADCCFFA6;">pod</mark> est l'unité de base déployée par Kubernetes. Surprise : ce n'est **pas** un conteneur, mais une **enveloppe autour d'un ou plusieurs conteneurs** qui partagent le même réseau et le même stockage.

> En pratique, un pod = **un conteneur** la plupart du temps. Le multi-conteneurs est réservé à des cas précis (voir plus bas).

| Ce que partagent les conteneurs d'un pod | Conséquence |
|---|---|
| **Réseau** (même IP, mêmes ports) | ils se parlent via `localhost` |
| **Stockage** (volumes du pod) | ils partagent des fichiers |
| **Cycle de vie** | créés et détruits ensemble |

## Un manifeste de pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl describe pod web      # événements (cf. [[kubectl & les manifestes]])
```

## Le point crucial : les pods sont éphémères

> [!warning] On ne crée (presque) jamais un Pod directement
> Un pod est **jetable** : s'il meurt, il **n'est pas recréé** tout seul, et son IP disparaît. On déclare donc rarement des pods « nus ». On utilise un [[Deployments (ReplicaSets & déploiements)|Deployment]] qui **gère** les pods : il les recrée, les scale, les met à jour. Le pod « nu » ne sert qu'à tester.

C'est la même idée que la [[Comment fonctionnent les conteneurs|couche éphémère]] de Docker, à l'échelle du cluster : on ne s'attache pas à un pod précis.

## Le cycle de vie d'un pod

`Pending` (en attente de placement) → `Running` (en cours) → `Succeeded` / `Failed` (terminé). `kubectl get pods` montre cet état, plus `Restarts` (nombre de redémarrages).

## Les conteneurs spéciaux

| Type | Rôle |
|---|---|
| **init containers** | tournent **avant** les conteneurs principaux (préparer un volume, attendre une dépendance) |
| **sidecar** | un conteneur **compagnon** qui tourne à côté (proxy, collecteur de logs) |

> Le pattern **sidecar** est le cas typique du multi-conteneurs : ex. un conteneur applicatif + un sidecar qui exporte ses logs. Ils partagent réseau et volumes, d'où l'intérêt d'être dans le **même pod**.

## Santé des pods : les probes (aperçu)

Kubernetes surveille les pods avec des **probes** (sondes) : *liveness* (le conteneur est-il vivant ? sinon redémarrage), *readiness* (est-il prêt à recevoir du trafic ?). Détaillé dans [[Santé, ressources & namespaces]].

## Points clés

- Un **pod** = enveloppe d'**un ou plusieurs** conteneurs partageant **réseau, stockage, cycle de vie**.
- En général **1 conteneur par pod** ; multi-conteneurs = pattern **sidecar** / init containers.
- Les pods sont **éphémères et jetables** → on ne les crée pas à la main, on passe par un **Deployment**.
- États : `Pending` → `Running` → `Succeeded`/`Failed` ; surveillés par des **probes**.

## Liens

- [[Deployments (ReplicaSets & déploiements)]] · [[Services (réseau)]] · [[Santé, ressources & namespaces]]
- [[kubectl & les manifestes]]
- [[🐳 Conteneurisation (MOC)]]
