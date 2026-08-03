---
created: 24.06.2026 | 10:00
tags:
  - cicd
  - cheatsheet
---
# 📋 CI/CD — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🔁 CI-CD (MOC)]].

## Concepts → [[Qu'est-ce que la CI-CD]] · [[Anatomie d'un pipeline]]

```
CI  = build + test + lint à chaque commit/PR
CD  = livraison continue (artefact prêt, mise en prod MANUELLE)
   OU déploiement continu (AUTO jusqu'en prod)
pipeline → stages (séquentiels) → jobs (parallèles) → steps
runner = exécuteur jetable · artefact = livrable · cache = accélération
secrets : JAMAIS en clair dans le YAML (coffre de la plateforme)
```

## GitHub Actions → [[GitHub Actions (les bases)]] · [[Runners & matrice]]

```yaml
# .github/workflows/ci.yml
on: { push: { branches: [main] }, pull_request: {} , workflow_dispatch: {} }
jobs:
  test:
    runs-on: ubuntu-latest
    strategy: { matrix: { python: ["3.11","3.12","3.13"] } }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "${{ matrix.python }}", cache: pip }
      - run: pip install -r requirements.txt
      - run: ruff check . && pytest
  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps: [...]
# secrets: ${{ secrets.X }} · contexte: ${{ github.sha }}
```

### Outils → [[Outils GitHub Actions (act, actionlint, gh)]]
```bash
actionlint                 # linter les workflows (avant push)
act / act -j test          # exécuter en local (Docker)
gh run watch / gh run view --log / gh workflow run ci.yml
```

## GitLab CI → [[GitLab CI (.gitlab-ci.yml)]]

```yaml
# .gitlab-ci.yml
stages: [build, test, deploy]
test-job:
  stage: test
  image: python:3.12
  script: [ruff check ., pytest]
  cache: { paths: [".cache/pip"] }
deploy-job:
  stage: deploy
  environment: { name: production }
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

## CI en pratique → [[Construire, tester & linter dans le pipeline]] · [[Scanner la sécurité dans le pipeline]]

```bash
ruff check . && ruff format --check .      # vérifier (pas corriger) en CI
pytest --cov=. --cov-fail-under=80         # tests + seuil de couverture
docker build -t registry/app:$SHA . && docker push registry/app:$SHA   # tag = SHA

# sécurité (shift-left, --exit-code 1 = bloque)
trivy fs --exit-code 1 --severity CRITICAL,HIGH .
trivy image --exit-code 1 --severity CRITICAL registry/app:$SHA
trivy config .                              # Dockerfile / manifestes K8s
# SAST (code) · SCA (deps) · image · secrets (gitleaks) · IaC
```

## CD en pratique → [[Déployer en continu (environnements & stratégies)]] · [[GitOps (ArgoCD & Flux)]]

```
environnements : dev → staging (miroir prod) → production (approbation = livraison continue)
stratégies : Recreate (coupure) · Rolling (défaut K8s) · Blue-Green (bascule) · Canary (% croissant)
rollback : kubectl rollout undo / redéployer le tag précédent
GitOps : état dans Git, agent (ArgoCD/Flux) RÉCONCILIE (pull > push) ; git revert = rollback
```

## Sécurité du pipeline → [[Sécuriser un pipeline (principes)]] · [[Pièges de sécurité GitHub Actions]]

```
secrets : coffre plateforme, portée minimale, rotation · OIDC = jetons cloud temporaires (keyless)
moindre privilège : permissions: { contents: read } · environnements/branches protégés
supply chain : ÉPINGLER les actions par SHA (pas @v4) · signer (cosign) · SBOM/SLSA

PIÈGES GitHub Actions :
- pull_request_target + exécuter le code de la PR = VOL DE SECRETS  (ne jamais faire)
- ${{ entrée_utilisateur }} dans run: = injection → passer par env:
- GITHUB_TOKEN : permissions minimales
- runners self-hosted : isolés (jamais dépôt public sans précautions)
```
