---
created: 22.06.2026 | 13:52
tags:
  - megalinter
  - linting
  - ci
  - outils
---
# MegaLinter

## À quoi ça sert

<mark style="background: #ADCCFFA6;">MegaLinter</mark> est un **agrégateur de linters** : un seul outil qui lance **des dizaines de linters** pour tous les langages et formats d'un dépôt (Python, JS, YAML, Dockerfile, Markdown, secrets, orthographe…).

Plutôt que de configurer Ruff, ESLint, yamllint, hadolint… séparément, MegaLinter détecte les fichiers présents et applique le bon linter à chacun. Idéal pour un dépôt **polyglotte**.

> Différence avec [[Linting & Ruff|Ruff]] : Ruff est un linter **Python** ultra-rapide. MegaLinter **orchestre** Ruff *et* tous les autres linters du projet, quel que soit le langage.

## Comment ça marche

MegaLinter tourne dans un **conteneur Docker** (toutes les dépendances incluses) et s'intègre surtout à la **CI** (GitHub Actions, GitLab CI…). À chaque push / PR, il analyse tout le dépôt et signale les problèmes.

## En CI (usage principal)

```yaml
# .github/workflows/megalinter.yml
name: MegaLinter
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oxsecurity/megalinter@v8
```

## En local (avant de pousser)

```bash
npx mega-linter-runner       # lance MegaLinter via Docker en local
```

## Configuration : `.mega-linter.yml`

```yaml
# .mega-linter.yml
ENABLE:
  - PYTHON
  - YAML
  - MARKDOWN
DISABLE_LINTERS:
  - SPELL_CSPELL          # désactiver un linter précis
APPLY_FIXES: all          # corriger automatiquement quand possible
```

> [!tip] Quand l'utiliser
> - **Dépôt mono-langage** (juste Python) → [[Linting & Ruff|Ruff]] suffit, plus rapide.
> - **Dépôt polyglotte** (code + IaC + docs + config) → MegaLinter centralise tout dans la CI.

## Ce qu'il couvre (extrait)

- **Code** : Python (Ruff/pylint), JS/TS, Go, Bash…
- **Config / IaC** : YAML, JSON, Dockerfile, Terraform, Kubernetes…
- **Docs** : Markdown, orthographe.
- **Sécurité** : détection de **secrets** committés, vulnérabilités.

## Points clés

- MegaLinter = **agrégateur** de dizaines de linters, multi-langages.
- Tourne dans Docker, s'intègre surtout à la **CI** (analyse à chaque PR).
- Config dans `.mega-linter.yml` (activer/désactiver, auto-fix).
- Pour du Python seul, Ruff suffit ; MegaLinter brille sur les dépôts **polyglottes**.

## Liens

- [[Linting & Ruff]] · [[Makefile & Task]] · [[Pull requests & code review]]
- [[⚙️ Outils (MOC)]]
