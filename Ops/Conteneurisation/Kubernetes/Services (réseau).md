---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - service
  - reseau
---
# Services (réseau)

## Le problème : les pods sont mouvants

Les [[Pods|pods]] sont éphémères : ils sont recréés, changent d'IP, varient en nombre ([[Deployments (ReplicaSets & déploiements)|scaling]]). Impossible de s'y connecter par leur IP. Il faut un **point d'accès stable**.

Un <mark style="background: #ADCCFFA6;">Service</mark> fournit ce point : une **IP et un nom DNS stables** qui **répartissent** le trafic vers l'ensemble des pods correspondants. Les pods peuvent apparaître/disparaître, le Service reste joignable.

> C'est la version Kubernetes du [[Le réseau Docker|« communiquer par nom »]] : on cible un Service par son **nom**, jamais un pod par son IP.

## Comment un Service trouve ses pods : les labels

Un Service sélectionne les pods par **label** (cf. [[kubectl & les manifestes]]) :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web                # cible TOUS les pods portant le label app: web
  ports:
    - port: 80              # port du Service
      targetPort: 80        # port du conteneur dans le pod
```

> Le Service suit dynamiquement les pods qui portent `app: web` : ajoute des répliques, elles sont automatiquement incluses dans la répartition.

## Les types de Service

| Type | Expose le service… | Usage |
|---|---|---|
| **ClusterIP** (défaut) | en **interne** au cluster seulement | communication entre services (api → db) |
| **NodePort** | sur un **port de chaque node** (30000-32767) | accès externe simple/dev |
| **LoadBalancer** | via un **équilibreur externe** (cloud) | exposer un service en prod (cloud) |
| **ExternalName** | alias DNS vers un service externe | pointer vers une ressource hors cluster |

```
ClusterIP   : [extérieur ✗]  pods ↔ pods (interne)
NodePort    : [extérieur ✓ via node:30080]
LoadBalancer: [extérieur ✓ via une IP publique gérée par le cloud]
```

> [!tip] Quel type choisir ?
> - Communication **interne** (le cas le plus fréquent) → **ClusterIP**.
> - Exposer du **HTTP au public** → plutôt un [[Ingress (exposer ses services)|Ingress]] (un seul point d'entrée pour plusieurs services) que des LoadBalancer multiples.
> - **NodePort** surtout pour le dev/test.

## La découverte de service (DNS interne)

Kubernetes fournit un **DNS interne** (CoreDNS) : chaque Service est joignable par son **nom**.

```
http://web                          # depuis le même namespace
http://web.mon-namespace.svc.cluster.local   # nom complet (FQDN)
```

> Concrètement : ton API se connecte à sa base via `postgres://db:5432/...` où `db` est le **nom du Service** — exactement comme avec [[Docker Compose|Compose]], mais à l'échelle du cluster.

## Service vs Ingress (à ne pas confondre)

- Un **Service** = connectivité **niveau 4** (TCP/UDP), interne ou exposé brut.
- Un **[[Ingress (exposer ses services)|Ingress]]** = routage **HTTP niveau 7** (par domaine/chemin, TLS) **devant** des Services.

## Points clés

- Un **Service** = IP + nom DNS **stables** qui **répartissent** le trafic vers des pods (sélectionnés par **label**).
- Résout l'éphémérité des pods : on cible le **Service par nom**, pas un pod par IP.
- Types : **ClusterIP** (interne, défaut), **NodePort** (port de node), **LoadBalancer** (cloud), ExternalName.
- **DNS interne** : joindre un service par son nom (comme Compose).
- Pour exposer du **HTTP public**, préférer un **Ingress**.

## Liens

- [[Pods]] · [[Deployments (ReplicaSets & déploiements)]] · [[Ingress (exposer ses services)]]
- [[Le réseau Docker]] · [[Docker Compose]]
- [[🐳 Conteneurisation (MOC)]]
