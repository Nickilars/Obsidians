---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - probes
  - ressources
---
# Santé, ressources & namespaces

Trois mécanismes essentiels pour que les applications tournent de façon **fiable et équitable** dans un cluster.

## Les probes (sondes de santé)

Kubernetes surveille chaque conteneur avec des <mark style="background: #ADCCFFA6;">probes</mark> pour savoir s'il va bien et s'il peut recevoir du trafic. Sans elles, K8s ne sait pas distinguer « démarre » de « planté ».

| Probe | Question | Si elle échoue |
|---|---|---|
| **liveness** | le conteneur est-il **vivant** ? | il est **redémarré** |
| **readiness** | est-il **prêt** à recevoir du trafic ? | il est **retiré** du [[Services (réseau)|Service]] (pas de trafic) |
| **startup** | a-t-il **fini de démarrer** ? | laisse plus de temps au boot (apps lentes) |

```yaml
spec:
  containers:
    - name: app
      image: mon-app
      livenessProbe:
        httpGet: { path: /healthz, port: 8000 }
        initialDelaySeconds: 10
        periodSeconds: 10
      readinessProbe:
        httpGet: { path: /ready, port: 8000 }
```

> [!tip] liveness ≠ readiness
> **liveness** : « faut-il me redémarrer ? ». **readiness** : « puis-je servir des requêtes **maintenant** ? ». Une base qui démarre est *vivante* mais pas encore *prête*. C'est la readiness qui résout le problème du [[Docker Compose|`depends_on` qui n'attend pas]] : K8s n'envoie du trafic qu'aux pods **prêts** et n'inclut un nouveau pod dans un [[Deployments (ReplicaSets & déploiements)|rolling update]] qu'une fois prêt.

## Requests & limits (ressources)

Pour que les pods se partagent équitablement CPU et mémoire (via les [[Comment fonctionnent les conteneurs|cgroups]]), on déclare :

| Champ | Signifie |
|---|---|
| **requests** | le **minimum garanti** — sert au [[Architecture de Kubernetes|Scheduler]] pour placer le pod |
| **limits** | le **maximum autorisé** — au-delà : CPU bridé, **mémoire dépassée → pod tué** (OOMKilled) |

```yaml
      resources:
        requests:
          cpu: "250m"        # 0,25 cœur garanti
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"
```

> [!warning] Toujours définir requests/limits
> Sans **requests**, le Scheduler place mal les pods (un node peut être surchargé). Sans **limits**, un pod gourmand peut affamer les autres. Les requests sont aussi requises pour l'[[Deployments (ReplicaSets & déploiements)|autoscaling HPA]]. `mem dépassée = OOMKilled`, `CPU dépassé = throttling`.

## Namespaces (cloisonnement)

Les **namespaces** Kubernetes (≠ [[Comment fonctionnent les conteneurs|namespaces Linux]]) partitionnent un cluster en espaces logiques : par équipe, par environnement (dev/staging/prod), par projet.

```bash
kubectl create namespace dev
kubectl apply -f app.yaml -n dev
kubectl get pods -n dev
```

On y attache souvent :
- des **ResourceQuotas** (plafond CPU/mémoire total par namespace),
- des **LimitRanges** (valeurs par défaut de requests/limits),
- du **RBAC** (qui a le droit de faire quoi dans ce namespace).

> Cloisonner par namespace évite qu'une équipe/un environnement n'impacte les autres, et permet d'appliquer des quotas et des droits différenciés.

## Points clés

- **Probes** : *liveness* (redémarrer si planté), *readiness* (trafic seulement si prêt), *startup* (boot lent).
- **readiness** garantit des déploiements et un routage sûrs (résout le « pas encore prêt »).
- **requests** (minimum garanti, placement) et **limits** (maximum ; mémoire dépassée → **OOMKilled**) — toujours les définir.
- **Namespaces** cloisonnent le cluster ; combinés à **ResourceQuota**, **LimitRange**, **RBAC**.

## Liens

- [[Pods]] · [[Deployments (ReplicaSets & déploiements)]] · [[Services (réseau)]] · [[Comment fonctionnent les conteneurs]]
- [[kubectl & les manifestes]]
- [[🐳 Conteneurisation (MOC)]]
