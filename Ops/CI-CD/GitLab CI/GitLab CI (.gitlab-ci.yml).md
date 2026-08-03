---
created: 24.06.2026 | 10:00
tags:
  - cicd
  - gitlab
---
# GitLab CI (.gitlab-ci.yml)

## À quoi ça sert

<mark style="background: #ADCCFFA6;">GitLab CI/CD</mark> est le système de [[Qu'est-ce que la CI-CD|CI/CD]] intégré à GitLab, équivalent de [[GitHub Actions (les bases)|GitHub Actions]]. Le pipeline est décrit dans **un seul fichier** à la racine : `.gitlab-ci.yml`. Mêmes [[Anatomie d'un pipeline|concepts]] (stages, jobs, runners), syntaxe différente.

## La structure de base

```yaml
stages:                    # ordre des étapes (séquentielles)
  - build
  - test
  - deploy

variables:
  PIP_CACHE_DIR: ".cache/pip"

build-job:
  stage: build             # à quel stage appartient ce job
  image: python:3.12       # le conteneur dans lequel il s'exécute
  script:                  # les commandes (≈ steps)
    - pip install -r requirements.txt

test-job:
  stage: test
  image: python:3.12
  script:
    - ruff check .         # [[Linting & Ruff|lint]]
    - pytest               # [[Tests (unittest)|tests]]

deploy-job:
  stage: deploy
  script:
    - ./deploy.sh
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'   # déployer seulement depuis main
```

> Différence visible avec GitHub Actions : un job GitLab tourne **dans une image Docker** (`image:`), et l'unité de commandes s'appelle `script:` (pas `steps`). Les jobs d'un **même stage** s'exécutent en **parallèle** ; les stages s'enchaînent dans l'ordre.

## GitLab CI ↔ GitHub Actions (correspondance)

| Concept | GitLab CI | GitHub Actions |
|---|---|---|
| Fichier | `.gitlab-ci.yml` (racine) | `.github/workflows/*.yml` |
| Étape | `stages` + `stage:` | `jobs` + ordre via `needs` |
| Commandes | `script:` | `steps` (`run`/`uses`) |
| Environnement | `image:` (conteneur) | `runs-on` (runner) |
| Condition | `rules:` / `only`/`except` | `if:` |
| Dépendance | `needs:` | `needs:` |
| Variable CI | `$CI_COMMIT_BRANCH` | `${{ github.ref_name }}` |

## Les `rules` (quand exécuter un job)

`rules` est la façon moderne de conditionner un job (remplace l'ancien `only`/`except`) :

```yaml
deploy-job:
  rules:
    - if: '$CI_COMMIT_TAG'                      # seulement sur un tag
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual                              # déclenchement MANUEL (bouton)
```

## Runners, artefacts & cache

- **Runners** : hébergés par GitLab, ou **self-hosted** (le *GitLab Runner* installé sur ta machine), avec des *tags* pour cibler.
- **Artefacts** : `artifacts:` conserve des fichiers produits (rapports, binaires) — voir [[Anatomie d'un pipeline|artefacts]].
- **Cache** : `cache:` réutilise les dépendances entre exécutions.

```yaml
test-job:
  cache:
    paths: [".cache/pip"]
  artifacts:
    paths: ["rapport.xml"]
    when: always
```

## Les environnements & le déploiement

GitLab gère nativement les **environnements** (staging, production) et leur historique de déploiements — utile pour la [[Déployer en continu (environnements & stratégies)|livraison/déploiement continu]] :

```yaml
deploy-prod:
  stage: deploy
  environment:
    name: production
    url: https://exemple.com
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual          # validation humaine = livraison continue
```

## Variables prédéfinies utiles

| Variable | Donne |
|---|---|
| `$CI_COMMIT_BRANCH` | la branche |
| `$CI_COMMIT_TAG` | le tag (si présent) |
| `$CI_COMMIT_SHA` | le SHA du commit |
| `$CI_PIPELINE_SOURCE` | l'origine (`push`, `merge_request_event`…) |

> Les **secrets/variables** se définissent dans *Settings → CI/CD → Variables* (jamais en clair dans le fichier) — cf. [[Sécuriser un pipeline (principes)|sécurité du pipeline]].

## Points clés

- GitLab CI = CI/CD intégré, **un fichier `.gitlab-ci.yml`** à la racine.
- `stages` (séquentiels) + jobs (parallèles dans un stage), chaque job dans une **`image:`** Docker, commandes dans **`script:`**.
- Conditionner avec **`rules`** (remplace `only`/`except`) ; `when: manual` = bouton.
- **Runners** (hébergés/self-hosted), `artifacts:` (livrables), `cache:` (accélération), `environment:` (staging/prod).
- Concepts identiques à GitHub Actions, syntaxe différente.

## Liens

- [[GitHub Actions (les bases)]] · [[Anatomie d'un pipeline]] · [[Qu'est-ce que la CI-CD]]
- [[Déployer en continu (environnements & stratégies)]] · [[Sécuriser un pipeline (principes)]]
- [[🔁 CI-CD (MOC)]]
