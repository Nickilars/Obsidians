---
created: 22.06.2026 | 13:52
tags:
  - git
  - collaboration
  - workflow
---
# Workflows Git

## Pourquoi un workflow ?

Un <mark style="background: #ADCCFFA6;">workflow Git</mark> est une **convention d'équipe** sur l'usage des branches : où on développe, comment on intègre, comment on publie. Sans convention, l'historique devient vite ingérable. Il existe plusieurs modèles selon la taille de l'équipe et le rythme de livraison.

## 1. GitHub Flow (simple, recommandé pour débuter)

Le plus simple et le plus répandu. Une seule branche durable : `main`, toujours déployable.

```
main ───●───●───●──────●────▶  (toujours stable)
          \         /
 feature   ●───●───●  (branche courte -> PR -> merge -> suppression)
```

1. `main` est toujours stable et déployable.
2. Pour toute tâche, on crée une **branche courte** depuis `main`.
3. On ouvre une **PR**, on fait relire (voir [[Pull requests & code review]]).
4. Après validation + CI verte → merge dans `main` → déploiement.

✅ Idéal pour le **déploiement continu** et les petites/moyennes équipes.

## 2. Git Flow (structuré, pour des releases planifiées)

Modèle plus rigide avec des branches durables et des branches de support :

| Branche | Rôle |
|---|---|
| `main` | code en production (taggé à chaque release) |
| `develop` | intégration du travail en cours |
| `feature/*` | une fonctionnalité (part de `develop`) |
| `release/*` | préparation d'une version (stabilisation) |
| `hotfix/*` | correctif urgent en production (part de `main`) |

✅ Adapté aux logiciels à **versions planifiées** (ex. v1.0, v1.1).
⚠️ Souvent **trop lourd** pour le web moderne en déploiement continu.

## 3. Trunk-Based Development (équipes matures / CI forte)

Tout le monde intègre très souvent sur `main` (le « tronc »), via des branches **très courtes** (quelques heures), parfois derrière des *feature flags*.

✅ Maximise l'intégration continue, minimise les conflits.
⚠️ Exige une **CI solide** et une bonne discipline de tests.

## Comment choisir ?

| Contexte | Workflow conseillé |
|---|---|
| Petite équipe, déploiement fréquent | **GitHub Flow** |
| Versions planifiées, releases formelles | **Git Flow** |
| Équipe mature, CI/CD avancée | **Trunk-Based** |

> [!tip] Commence simple
> Pour la majorité des projets, **GitHub Flow** (main + branches courtes + PR) suffit largement. N'adopte un modèle plus complexe que si un vrai besoin l'exige.

## Conventions transverses (quel que soit le modèle)

- Nommer les branches : `feature/login`, `fix/calcul-ttc`, `hotfix/securite`.
- Messages de commit en [[Conventional Commits]].
- Toujours passer par une **PR relue**, jamais de push direct sur `main`.
- Brancher une **CI** qui bloque le merge si tests/lint échouent.

## Points clés

- Un workflow = convention de branches partagée par l'équipe.
- **GitHub Flow** : main + branches courtes + PR → simple, recommandé par défaut.
- **Git Flow** : main/develop/feature/release/hotfix → pour releases planifiées.
- **Trunk-Based** : intégration ultra-fréquente → exige une CI forte.
- Toujours : branches nommées, Conventional Commits, PR relue, CI.

## Liens

- [[Pull requests & code review]] · [[Remotes (push, pull, fetch)]] · [[Tags & versions]]
- [[Branches & merge]] · [[Conventional Commits]]
- [[🌿 Git (MOC)]]
