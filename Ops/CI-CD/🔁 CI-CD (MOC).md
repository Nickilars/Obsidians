---
created: 23.06.2026 | 19:15
tags:
  - cicd
  - moc
  - index
---
# 🔁 CI/CD — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [Pipeline CI/CD — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/pipeline-cicd/).
> Section construite par **sous-thèmes** successifs (A → F). On part des concepts jusqu'au déploiement et à la sécurité du pipeline.

## 🚧 A. Fondamentaux — *comprendre l'automatisation du build au déploiement*

1. [[Qu'est-ce que la CI-CD]] — intégration, livraison & déploiement continus
2. [[Anatomie d'un pipeline]] — stages, jobs, runners, artefacts, déclencheurs

## ✅ B. GitHub Actions — *la CI/CD intégrée à GitHub*

3. [[GitHub Actions (les bases)]] — workflows YAML, events, jobs, steps, actions
4. [[Runners & matrice]] — runners, matrix, needs, cache, artefacts
5. [[Outils GitHub Actions (act, actionlint, gh)]] — tester/linter/piloter en local

## ✅ C. GitLab CI

6. [[GitLab CI (.gitlab-ci.yml)]] — stages, jobs, runners, rules, environnements

## ✅ D. La CI en pratique

7. [[Construire, tester & linter dans le pipeline]] — build, tests, lint, couverture
8. [[Scanner la sécurité dans le pipeline]] — SAST, SCA, image, secrets (shift-left)

## ✅ E. La CD en pratique

9. [[Déployer en continu (environnements & stratégies)]] — staging/prod, rolling/blue-green/canary, rollback
10. [[GitOps (ArgoCD & Flux)]] — Git source de vérité, réconciliation (pull)

## ✅ F. Sécurité du pipeline

11. [[Sécuriser un pipeline (principes)]] — secrets, OIDC, moindre privilège, supply chain
12. [[Pièges de sécurité GitHub Actions]] — `pull_request_target`, injection, épinglage SHA

## 📋 Mémo

- [[📋 CI-CD - Cheat Sheet]] — concepts, GitHub Actions, GitLab CI, pratiques, sécurité

## 🔗 Déjà dans le vault (la CI/CD orchestre ce que tu connais)

- [[Pull requests & code review]] · [[Conventional Commits]] · [[🌿 Git (MOC)|Git]] — le déclencheur
- [[Tests (unittest)]] · [[Linting & Ruff]] — les étapes de qualité
- [[Scanner les images (Trivy) & supply chain]] — le scan de sécurité
- [[Écrire un Dockerfile|Docker]] (build d'images) · [[Deployments (ReplicaSets & déploiements)|Kubernetes]] (déploiement)

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] · [[🗺️ Carte du savoir]]
