---
created: 24.06.2026 | 21:00
tags:
  - cloud
  - compute
  - serverless
---
# Le compute (VM, conteneurs, serverless)

## Le « compute » : la puissance de calcul louée

Le <mark style="background: #ADCCFFA6;">compute</mark> désigne les ressources qui **exécutent** ton code dans le cloud. Plusieurs niveaux d'abstraction, du plus brut (tu gères tout) au plus managé (tu donnes juste du code) — c'est la déclinaison [[Qu'est-ce que le cloud|IaaS → PaaS]] appliquée au calcul.

## Les 4 grandes formes de compute

| Forme | Tu fournis | Tu gères | Exemple |
|---|---|---|---|
| **Machine virtuelle (instance)** | l'OS + ton app | OS, runtime, scaling | EC2, Compute Engine |
| **Conteneurs managés** | une [[Qu'est-ce qu'un conteneur|image]] | peu (le service orchestre) | ECS, Cloud Run |
| **Kubernetes managé** | des [[kubectl & les manifestes|manifestes]] | les apps (pas le control plane) | EKS, GKE, AKS |
| **Serverless (FaaS)** | une **fonction** | **rien** (ni serveur, ni scaling) | Lambda, Cloud Functions |

> Plus on descend, moins on gère d'infrastructure, mais moins on a de contrôle (et plus le risque de [[Souveraineté & fournisseurs cloud|verrou fournisseur]] augmente).

## Les instances (VM cloud)

Une **instance** = une [[Qu'est-ce que la virtualisation|VM]] louée. On choisit un **type** (gabarit CPU/RAM optimisé pour un usage) :

| Famille | Optimisé pour |
|---|---|
| **général** | usage équilibré |
| **compute** | CPU intensif |
| **mémoire** | bases de données, caches |
| **GPU** | IA/ML, [[L'inférence d'un LLM|inférence LLM]] |

> Modèles de prix des instances (clé du [[FinOps (maîtriser les coûts)|FinOps]]) : **à la demande** (flexible, cher), **réservé/engagement** (−40 à −70 % sur 1-3 ans), **spot** (capacité bradée mais **interruptible** → batch tolérant aux pannes).

## Conteneurs managés & Kubernetes managé

| Service | Idée |
|---|---|
| **Conteneurs serverless** (Cloud Run, Fargate) | tu pousses une [[Les registres d'images|image]], le cloud la fait tourner et **scale** (jusqu'à 0) |
| **Kubernetes managé** (EKS/GKE/AKS) | le fournisseur gère le **control plane** ([[Architecture de Kubernetes|api-server, etcd]]) ; toi, les [[Deployments (ReplicaSets & déploiements)|workloads]] |

> [[Introduction à Kubernetes|Kubernetes]] managé est le **défaut** pour de la prod conteneurisée à l'échelle : on garde la puissance de K8s sans opérer le control plane (le plus pénible).

## Le serverless (FaaS)

Le <mark style="background: #FF5582A6;">serverless</mark> exécute ta **fonction** en réponse à un **événement** (requête HTTP, fichier déposé, message). Tu ne gères **aucun serveur** ; le cloud scale automatiquement (y compris **à zéro** = tu ne paies rien sans trafic).

| Atout | Limite |
|---|---|
| zéro gestion, scaling auto, payer à l'exécution | **cold start** (latence au démarrage) |
| idéal événementiel/intermittent | mauvais pour du calcul long/continu |
| pas de coût à l'inactivité | fort **lock-in** (API propriétaire) |

> [!tip] Choisir sa forme de compute
> - Charge **continue**, besoin de contrôle → **instance** (VM).
> - App conteneurisée, scale géré → **conteneurs managés / K8s managé**.
> - Événementiel, intermittent, « zéro ops » → **serverless**.
> Critère transverse : plus on monte en abstraction, plus c'est simple… plus le [[Souveraineté & fournisseurs cloud|lock-in]] est fort.

## Le lien avec la responsabilité partagée

Plus le compute est managé, plus le fournisseur gère l'OS/runtime ([[La responsabilité partagée|sa part]]). Mais **tes données, accès et config** restent toujours à toi, quelle que soit la forme.

## Points clés

- **Compute** = ressources qui exécutent ton code ; 4 formes : **VM** (contrôle) → **conteneurs/K8s managés** → **serverless** (zéro ops).
- **Instance** = VM louée (types général/compute/mémoire/GPU) ; prix **à la demande / réservé / spot**.
- **K8s managé** = défaut prod conteneurs (control plane géré).
- **Serverless** = fonction sur événement, scale à zéro, mais **cold start** + **lock-in**.
- Plus c'est managé : moins d'ops, moins de contrôle, plus de lock-in.

## Liens

- [[Qu'est-ce que le cloud]] · [[La responsabilité partagée]] · [[Qu'est-ce que la virtualisation]] · [[Introduction à Kubernetes]]
- [[Le stockage cloud (objet, bloc, fichier)]] · [[FinOps (maîtriser les coûts)]]
- [[☁️ Cloud (MOC)]]
