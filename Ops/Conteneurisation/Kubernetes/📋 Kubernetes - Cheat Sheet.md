---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - cheatsheet
---
# 📋 Kubernetes — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🐳 Conteneurisation (MOC)]].

## Concepts → [[Introduction à Kubernetes]] · [[Architecture de Kubernetes]]

```
DÉCLARATIF : tu décris l'état désiré, K8s réconcilie en continu (auto-réparation)
Control plane : API Server (entrée) · etcd (état) · Scheduler (placement) · Controllers (réconciliation)
Node : kubelet (agent) · kube-proxy (réseau) · runtime (containerd via CRI)
Objets : Pod < ReplicaSet < Deployment · Service · Ingress · ConfigMap/Secret · PV/PVC
local : k3s / kind / minikube
```

## kubectl → [[kubectl & les manifestes]]

```bash
kubectl apply -f f.yaml          kubectl delete -f f.yaml
kubectl get pods|deploy|svc|all  kubectl get pods -A   -n ns   -o wide
kubectl describe pod <p>         # DEBUG n°1 (événements)
kubectl logs -f <p>              kubectl exec -it <p> -- bash
kubectl scale deploy/web --replicas=5
kubectl rollout status|undo|history deploy/web
kubectl config current-context   # ⚠️ vérifier le cluster avant prod
```

## Manifeste type (Deployment + Service)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web }
spec:
  replicas: 3
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports: [{ containerPort: 80 }]
          resources:
            requests: { cpu: 250m, memory: 256Mi }   # garanti
            limits:   { cpu: 500m, memory: 512Mi }    # max (mém -> OOMKilled)
          readinessProbe: { httpGet: { path: /ready, port: 80 } }
          livenessProbe:  { httpGet: { path: /healthz, port: 80 } }
---
apiVersion: v1
kind: Service
metadata: { name: web }
spec:
  selector: { app: web }          # cible les pods par LABEL
  ports: [{ port: 80, targetPort: 80 }]
  # type: ClusterIP (défaut, interne) | NodePort | LoadBalancer
```

## Objets clés

```
Pod        → 1+ conteneurs (réseau/volumes partagés), ÉPHÉMÈRE → via Deployment  [[Pods]]
Deployment → N répliques, scaling, rolling update, rollback        [[Deployments (ReplicaSets & déploiements)]]
Service    → IP/DNS stable, load balancing, par LABEL              [[Services (réseau)]]
Ingress    → routage HTTP (domaine/chemin) + TLS (+ controller!)   [[Ingress (exposer ses services)]]
ConfigMap  → config ; Secret → sensible (base64, PAS chiffré)      [[ConfigMaps & Secrets]]
PVC        → demande de stockage (RWO/RWX) ; StatefulSet pour bases [[Stockage (PV, PVC, StorageClass)]]
probes     → liveness (redémarre) / readiness (trafic si prêt)     [[Santé, ressources & namespaces]]
```

## Helm → [[Helm (gestionnaire de paquets)]]

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami ; helm repo update
helm install ma-db bitnami/postgresql -f values.yaml
helm list        helm upgrade ...   helm rollback ma-db 1   helm uninstall ma-db
helm create mon-app      helm template ./mon-app   # debug rendu
# Chart (paquet templatisé) + Values (params) + Release (installation)
```
