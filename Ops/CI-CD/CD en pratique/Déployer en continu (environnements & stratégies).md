---
created: 24.06.2026 | 10:00
tags:
  - cicd
  - cd
  - deploiement
---
# Déployer en continu (environnements & stratégies)

Une fois la [[Construire, tester & linter dans le pipeline|CI]] verte et l'[[Les registres d'images|image]] construite, la **CD** la met en service. Le but : déployer **souvent**, **sans coupure**, et pouvoir **revenir en arrière** vite.

## Les environnements

On ne déploie pas directement en prod : on **promeut** une version à travers des environnements successifs.

```
build/CI → [ dev ] → [ staging/préprod ] → [ production ]
            tests      tests d'intégration   utilisateurs réels
                       (≈ identique à la prod)
```

| Environnement | Rôle |
|---|---|
| **dev** | intégration rapide, instable |
| **staging / préprod** | miroir de la prod pour valider avant mise en ligne |
| **production** | les vrais utilisateurs |

> [[GitLab CI (.gitlab-ci.yml)|GitLab]] et [[GitHub Actions (les bases)|GitHub]] gèrent les environnements nativement (avec historique et **approbations**). Une **approbation manuelle** avant la prod = [[Qu'est-ce que la CI-CD|livraison continue]] ; pas d'approbation = **déploiement continu**.

## Les stratégies de déploiement

Comment basculer de l'ancienne à la nouvelle version ? Plusieurs stratégies, du risque le plus élevé au plus maîtrisé :

| Stratégie | Principe | Risque / coût |
|---|---|---|
| **Recreate** | arrêter l'ancienne, démarrer la nouvelle | **coupure** de service |
| **Rolling** | remplacer progressivement les instances | sans coupure (défaut [[Deployments (ReplicaSets & déploiements)|Kubernetes]]) |
| **Blue-Green** | 2 environnements complets ; on bascule le trafic d'un coup | rollback instantané, mais **2× les ressources** |
| **Canary** | envoyer la nouvelle version à **un petit %** d'utilisateurs, puis augmenter | risque minimal, plus complexe |

### Rolling update (le défaut)

Remplacement progressif des instances — déjà vu côté [[Deployments (ReplicaSets & déploiements)|Kubernetes]] : nouveaux pods créés, attendre qu'ils soient [[Santé, ressources & namespaces|prêts]], puis supprimer les anciens. Sans interruption.

### Blue-Green

```
[Blue v1] ← 100% trafic        Déploiement :  [Blue v1] ← 0%
[Green v2] (en attente)   ──►   [Green v2] ← 100% (bascule instantanée)
```
> Rollback = re-basculer sur Blue. Très sûr, mais il faut **deux** environnements complets en parallèle.

### Canary

```
v2 reçoit 5% → on surveille (erreurs, latence) → 25% → 50% → 100%
                  ↑ si problème : on coupe v2, retour à v1
```
> Idéal pour limiter l'impact d'un bug : seuls quelques utilisateurs sont exposés avant la généralisation.

## Le rollback : revenir en arrière

> [!tip] Déployer souvent suppose de pouvoir annuler vite
> La confiance pour déployer en continu vient de la facilité du **rollback**. Avec [[Deployments (ReplicaSets & déploiements)|Kubernetes]] : `kubectl rollout undo`. Avec [[Les registres d'images|une image taguée au SHA]] : redéployer le tag précédent. Tag immuable + rollback = déploiement peu risqué.

## Les feature flags (découpler déploiement et activation)

Un **feature flag** active/désactive une fonctionnalité **sans redéployer**. Cela permet de **déployer** du code en prod tout en **n'activant** la fonctionnalité que plus tard (ou pour un sous-ensemble d'utilisateurs). Déploiement ≠ mise à disposition.

## Points clés

- Promotion par **environnements** : dev → **staging** (miroir prod) → production ; approbation manuelle = livraison continue.
- Stratégies : **Recreate** (coupure), **Rolling** (progressif, défaut K8s), **Blue-Green** (bascule + rollback instantané, 2× ressources), **Canary** (% croissant, risque minimal).
- **Rollback** facile = condition du déploiement fréquent (`rollout undo`, redéployer le tag précédent).
- **Feature flags** : découpler le déploiement du code de son **activation**.

## Liens

- [[Construire, tester & linter dans le pipeline]] · [[GitOps (ArgoCD & Flux)]]
- [[Deployments (ReplicaSets & déploiements)]] · [[Santé, ressources & namespaces]] · [[Les registres d'images]]
- [[🔁 CI-CD (MOC)]]
