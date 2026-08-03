---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - deployment
---
# Deployments (ReplicaSets & déploiements)

## Ce que gère un Deployment

Un <mark style="background: #ADCCFFA6;">Deployment</mark> est l'objet qu'on utilise vraiment pour faire tourner une application. Il **gère un ensemble de [[Pods|pods]] identiques** et garantit l'[[Introduction à Kubernetes|état désiré]] :
- maintenir **N répliques** (auto-réparation : un pod meurt → recréé),
- **scaler** (changer N),
- **déployer une nouvelle version** sans coupure (et revenir en arrière si besoin).

> Hiérarchie : **Deployment** → crée un **ReplicaSet** → qui crée les **Pods**. Tu pilotes le Deployment ; le ReplicaSet (qui maintient le compte de pods) est géré pour toi.

## Un manifeste de Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3                    # état désiré : 3 pods
  selector:
    matchLabels:
      app: web                   # ce Deployment gère les pods portant ce label
  template:                      # le MODÈLE de pod à créer (= un manifeste de Pod)
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

> Le `selector.matchLabels` doit correspondre aux `template.metadata.labels` : c'est par les **labels** que le Deployment « reconnaît » ses pods.

```bash
kubectl apply -f deploy.yaml
kubectl get deploy,rs,pods       # le Deployment, son ReplicaSet, ses pods
```

## Scaler

```bash
kubectl scale deploy/web --replicas=5     # impératif rapide
# ou : modifier replicas dans le YAML + kubectl apply  (déclaratif, recommandé)
```

Pour scaler **automatiquement** selon la charge : un **HPA** (*Horizontal Pod Autoscaler*) ajuste les répliques selon le CPU/mémoire (nécessite des [[Santé, ressources & namespaces|requests]] définies).

## Les rolling updates (déploiement sans coupure)

C'est l'atout majeur. Quand tu changes l'image (`nginx:1.27` → `1.28`) et appliques, Kubernetes remplace les pods **progressivement** : il en crée des nouveaux, attend qu'ils soient [[Santé, ressources & namespaces|prêts]], puis supprime les anciens. Le service reste disponible tout du long.

```bash
kubectl set image deploy/web nginx=nginx:1.28    # ou modifier le YAML + apply
kubectl rollout status deploy/web                 # suivre le déploiement
```

```
[v1][v1][v1]  →  [v2][v1][v1]  →  [v2][v2][v1]  →  [v2][v2][v2]
                progressif, sans interruption de service
```

## Revenir en arrière (rollback)

> [!tip] Un mauvais déploiement se défait en une commande
> Kubernetes garde l'historique des révisions :
> ```bash
> kubectl rollout history deploy/web      # voir les révisions
> kubectl rollout undo deploy/web         # revenir à la version précédente
> ```
> C'est le filet de sécurité : déployer devient peu risqué puisque le retour arrière est immédiat.

## Au-delà du Deployment

Selon le besoin, d'autres contrôleurs gèrent les pods :

| Objet | Pour |
|---|---|
| **Deployment** | applications **sans état** (stateless) — le cas général |
| **StatefulSet** | applications **avec état** (bases de données) : identité stable, stockage dédié |
| **DaemonSet** | **un pod par node** (agents de logs/monitoring) |
| **Job / CronJob** | tâches **ponctuelles** / **planifiées** (batch) |

## Points clés

- **Deployment** = l'objet pour faire tourner une app : maintient **N répliques**, scale, déploie sans coupure.
- Hiérarchie : Deployment → **ReplicaSet** → Pods ; lien par **labels** (`selector`).
- `kubectl scale` ou modifier `replicas` ; **HPA** pour l'autoscaling.
- **Rolling update** (remplacement progressif) + **`rollout undo`** (rollback immédiat).
- Variantes : **StatefulSet** (avec état), **DaemonSet** (1/node), **Job/CronJob** (batch).

## Liens

- [[Pods]] · [[Services (réseau)]] · [[Santé, ressources & namespaces]] · [[kubectl & les manifestes]]
- [[🐳 Conteneurisation (MOC)]]
