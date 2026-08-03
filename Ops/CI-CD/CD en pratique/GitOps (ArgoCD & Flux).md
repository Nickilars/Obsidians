---
created: 24.06.2026 | 10:00
tags:
  - cicd
  - cd
  - gitops
  - kubernetes
---
# GitOps (ArgoCD & Flux)

## L'idée : Git comme unique source de vérité

Le <mark style="background: #ADCCFFA6;">GitOps</mark> est une approche du [[Déployer en continu (environnements & stratégies)|déploiement]] où **l'état désiré de l'infrastructure est décrit dans Git**, et un agent dans le cluster fait **continuellement converger** le réel vers ce qui est décrit. On ne déploie plus « en poussant » : on **modifie Git**, et le cluster se met à jour tout seul.

> C'est le modèle déclaratif de [[Introduction à Kubernetes|Kubernetes]] (état désiré + réconciliation) étendu au **déploiement** : Git devient la télécommande de la prod.

## Push vs Pull (la différence clé)

| Modèle | Comment | Qui agit |
|---|---|---|
| **Push** (CI/CD classique) | le pipeline a les accès et **pousse** vers le cluster (`kubectl apply`, `helm upgrade`) | la CI tient les **identifiants** du cluster |
| **Pull** (GitOps) | un agent **dans** le cluster surveille Git et **tire** les changements | le cluster va chercher lui-même |

> [!tip] Pourquoi le pull est plus sûr
> En GitOps, le cluster **n'expose pas** ses accès à la CI : c'est l'agent interne qui lit Git. Moins de [[Sécuriser un pipeline (principes)|secrets]] à donner au pipeline, surface d'attaque réduite. Et toute modif passe par une [[Pull requests & code review|PR]] Git → relue, tracée, réversible (`git revert` = rollback).

## Le flux GitOps

```
Dev → PR sur le dépôt "manifestes" (k8s/helm) → merge sur main
                                                    │
                          ArgoCD/Flux (dans le cluster) DÉTECTE le changement
                                                    ▼
                          applique au cluster → état réel = état Git
                          (et corrige toute dérive : drift detection)
```

## Les deux outils de référence

| Outil | Particularité |
|---|---|
| **Argo CD** | interface web riche, visualisation de l'état/diff, multi-clusters ; très populaire |
| **Flux** | léger, « GitOps natif », piloté par CRD, intégration toolkit |

Les deux : surveillent un dépôt Git, appliquent des manifestes [[kubectl & les manifestes|Kubernetes]]/[[Helm (gestionnaire de paquets)|Helm]], détectent et corrigent la **dérive** (*drift*) — si quelqu'un modifie le cluster à la main, ils le **ramènent** à l'état Git.

## Comment ça s'articule avec la CI

GitOps ne remplace pas la CI, il la **complète** :

```
[ CI ] build + test + scan → push IMAGE taguée au SHA → met à jour le tag dans le dépôt MANIFESTES (PR)
                                                              │
[ CD = GitOps ] ArgoCD/Flux voit le nouveau tag → déploie    ▼
```

> Bonne pratique : **séparer** le dépôt du **code** et le dépôt des **manifestes** de déploiement. La CI construit l'image ; un commit/PR sur le dépôt manifestes (nouveau tag d'image) déclenche le déploiement via GitOps.

## Avantages

| Avantage | Détail |
|---|---|
| **Traçabilité** | tout déploiement = un commit Git (qui, quoi, quand) |
| **Rollback** | `git revert` → l'agent ramène l'état précédent |
| **Cohérence** | l'état réel **ne peut pas dériver** de Git (corrigé en continu) |
| **Sécurité** | le cluster n'expose pas ses accès à la CI (modèle pull) |
| **Reproductibilité** | recréer un cluster = le pointer sur le dépôt Git |

## Points clés

- **GitOps** = l'état désiré dans **Git**, un agent dans le cluster **réconcilie** en continu.
- **Pull** (l'agent tire depuis Git) > **push** (la CI pousse) : plus sûr, moins de secrets exposés.
- **Argo CD** (UI riche) / **Flux** (léger) : appliquent des manifestes K8s/Helm, corrigent la **dérive**.
- Se combine à la CI : CI construit l'image → MAJ du tag dans le dépôt **manifestes** (PR) → GitOps déploie.
- Bénéfices : traçabilité, **rollback par `git revert`**, cohérence, sécurité.

## Liens

- [[Déployer en continu (environnements & stratégies)]] · [[Introduction à Kubernetes]] · [[kubectl & les manifestes]] · [[Helm (gestionnaire de paquets)]]
- [[Pull requests & code review]] · [[Les registres d'images]]
- [[🔁 CI-CD (MOC)]]
