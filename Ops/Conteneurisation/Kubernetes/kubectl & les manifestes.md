---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - kubectl
  - manifestes
---
# kubectl & les manifestes

`kubectl` est la **CLI** pour piloter le cluster, et les **manifestes** YAML sont la façon déclarative de décrire les objets. C'est l'outil de travail quotidien — à voir tôt car utilisé partout ensuite.

## Le manifeste : décrire l'état désiré en YAML

Un <mark style="background: #ADCCFFA6;">manifeste</mark> décrit un objet Kubernetes en [[Manipuler des données YAML|YAML]]. Tous suivent la **même structure** en 4 champs :

```yaml
apiVersion: apps/v1          # la version d'API de l'objet
kind: Deployment             # le TYPE d'objet (Pod, Service, Deployment...)
metadata:
  name: mon-app              # nom (et labels, namespace...)
  labels:
    app: mon-app
spec:                        # l'ÉTAT DÉSIRÉ (le cœur, varie selon le kind)
  replicas: 3
  # ...
```

| Champ | Rôle |
|---|---|
| `apiVersion` | quelle API gère cet objet (`v1`, `apps/v1`…) |
| `kind` | le type d'objet |
| `metadata` | nom, labels, namespace |
| `spec` | **l'état désiré** (le contenu spécifique au type) |

> Les **labels** (`app: mon-app`) sont essentiels : ils servent à **relier** les objets entre eux (un [[Services (réseau)|Service]] cible des pods par label).

## L'approche déclarative : `kubectl apply`

C'est la méthode recommandée. Tu écris tes manifestes (versionnés dans Git), et tu les **appliques** : Kubernetes [[Introduction à Kubernetes|réconcilie]] vers l'état décrit.

```bash
kubectl apply -f mon-app.yaml      # créer/mettre à jour selon le fichier
kubectl apply -f ./manifests/      # tout un dossier
kubectl delete -f mon-app.yaml     # supprimer
```

> [!tip] Déclaratif (`apply`) > impératif (`create`/`run`)
> `kubectl run`/`create` (impératif) lance des choses « à la main » — pratique pour tester. Mais en vrai, on utilise **`apply` sur des manifestes versionnés** : l'état du cluster est décrit dans Git, reproductible et auditable (base du GitOps).

## Les commandes kubectl essentielles

```bash
# Consulter
kubectl get pods                    # lister les pods
kubectl get all                     # tous les objets du namespace
kubectl get pods -o wide            # + node, IP
kubectl get deploy,svc              # plusieurs types
kubectl describe pod mon-app-xxx    # détails + événements (debug n°1)

# Logs & exec (comme Docker)
kubectl logs mon-app-xxx            # logs d'un pod
kubectl logs -f deploy/mon-app      # suivre
kubectl exec -it mon-app-xxx -- bash  # shell dans un pod

# Modifier
kubectl scale deploy/mon-app --replicas=5
kubectl edit deploy/mon-app         # éditer en direct (préférer apply)
kubectl delete pod mon-app-xxx      # (le Deployment en recréera un !)

# Diagnostic
kubectl get events --sort-by=.lastTimestamp
kubectl rollout status deploy/mon-app
```

> [!tip] `kubectl describe` = ton meilleur ami pour déboguer
> Quand un pod ne démarre pas, `kubectl describe pod <nom>` montre les **événements** (image introuvable, ressources insuffisantes, probe échouée…). C'est le premier réflexe de diagnostic.

## Les namespaces

Les <mark style="background: #FF5582A6;">namespaces</mark> cloisonnent les objets dans un cluster (par équipe, par environnement). À ne pas confondre avec les [[Comment fonctionnent les conteneurs|namespaces Linux]].

```bash
kubectl get pods -n kube-system     # pods d'un namespace précis
kubectl get pods -A                 # tous les namespaces
kubectl create namespace dev
```

## Le contexte (quel cluster ?)

```bash
kubectl config get-contexts         # clusters configurés (dans ~/.kube/config)
kubectl config use-context prod     # basculer de cluster
```

> [!warning] Vérifie toujours ton contexte
> Lancer une commande sur le **mauvais cluster** (prod au lieu de dev) est une erreur classique et coûteuse. Vérifie `kubectl config current-context` avant toute action sensible.

## Points clés

- **Manifeste** YAML = `apiVersion` + `kind` + `metadata` + `spec` (l'état désiré) ; **labels** pour relier les objets.
- **`kubectl apply -f`** (déclaratif, versionné) > impératif `run`/`create`.
- Quotidien : `get`, `describe` (debug !), `logs -f`, `exec -it ... -- bash`, `scale`, `rollout`.
- **Namespaces** (`-n`, `-A`) pour cloisonner ; **contexte** pour choisir le cluster (vérifier avant prod !).

## Liens

- [[Introduction à Kubernetes]] · [[Architecture de Kubernetes]] · [[Pods]] · [[Deployments (ReplicaSets & déploiements)]]
- [[Manipuler des données YAML]]
- [[🐳 Conteneurisation (MOC)]]
