---
created: 24.06.2026 | 09:30
tags:
  - cicd
  - github-actions
---
# GitHub Actions (les bases)

## À quoi ça sert

<mark style="background: #ADCCFFA6;">GitHub Actions</mark> est le système de [[Qu'est-ce que la CI-CD|CI/CD]] intégré à GitHub : à chaque événement sur ton dépôt (push, [[Pull requests & code review|PR]]…), il exécute des **workflows** définis en [[Manipuler des données YAML|YAML]]. Pas d'outil externe à brancher — c'est dans le dépôt.

## Où vivent les workflows

Les fichiers se placent dans `.github/workflows/` à la racine du dépôt. Chaque `.yml` = un workflow, versionné avec le code.

```
mon-projet/
└── .github/
    └── workflows/
        ├── ci.yml
        └── deploy.yml
```

## La structure d'un workflow

On retrouve l'[[Anatomie d'un pipeline|anatomie]] : déclencheur (`on`) → `jobs` → `steps`.

```yaml
name: CI                          # nom affiché

on:                               # DÉCLENCHEURS (events)
  push:
    branches: [main]
  pull_request:

jobs:
  test:                           # un JOB (s'exécute sur un runner)
    runs-on: ubuntu-latest        # le runner
    steps:                        # les STEPS, séquentiels
      - uses: actions/checkout@v4         # action : récupérer le code
      - uses: actions/setup-python@v5     # action : installer Python
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt   # commande shell
      - run: ruff check .                       # [[Linting & Ruff|lint]]
      - run: pytest                             # [[Tests (unittest)|tests]]
```

## `uses` vs `run` (les deux types de step)

| Step | Rôle |
|---|---|
| `run:` | exécute une **commande shell** (`pip install`, `pytest`…) |
| `uses:` | réutilise une **action** packagée (un bloc réutilisable) |

> Une <mark style="background: #FF5582A6;">action</mark> est un composant réutilisable (publié sur le **Marketplace**). `actions/checkout` (récupérer le code) est dans **quasiment tous** les workflows — sans lui, le runner n'a pas ton code. On épingle la version (`@v4`).

## Les événements déclencheurs (`on`)

| Événement | Déclenche sur |
|---|---|
| `push` | un commit poussé (filtrable par `branches`, `paths`, `tags`) |
| `pull_request` | ouverture/MAJ d'une PR |
| `workflow_dispatch` | déclenchement **manuel** (bouton) |
| `schedule` | planifié (cron) |
| `release` | publication d'une release |

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]            # aussi sur les tags de version
  workflow_dispatch:        # + bouton manuel
```

## Le contexte & les expressions

GitHub fournit des **variables de contexte** via la syntaxe `${{ }}` : infos sur l'événement, le dépôt, etc.

```yaml
- run: echo "Commit ${{ github.sha }} sur ${{ github.ref_name }}"
- run: echo "Auteur : ${{ github.actor }}"
```

| Contexte courant | Donne |
|---|---|
| `github.sha` | le SHA du commit |
| `github.ref_name` | la branche/tag |
| `github.event_name` | l'événement (`push`, `pull_request`…) |
| `secrets.X` | un **secret** du dépôt (cf. sous-thème F) |
| `env.X` | une variable d'environnement |

## Voir les résultats

L'onglet **Actions** du dépôt montre chaque exécution (logs par step, statut ✅/❌). Sur une [[Pull requests & code review|PR]], les *checks* s'affichent et peuvent **bloquer le merge** s'ils échouent (règles de protection de branche).

> [!tip] Le workflow CI minimal qui apporte 80 % de la valeur
> `checkout` → installer les dépendances → **lint** + **tests** sur chaque PR. Couplé à la **protection de branche** (merge interdit si rouge), c'est déjà un filet de sécurité énorme pour quelques lignes de YAML.

## Points clés

- Workflows en YAML dans **`.github/workflows/`**, versionnés.
- Structure : `on` (événements) → `jobs` → `steps` (`runs-on` = le runner).
- Step **`run`** (commande shell) vs **`uses`** (action réutilisable du Marketplace) ; `actions/checkout` quasi obligatoire.
- Événements : `push`, `pull_request`, `workflow_dispatch` (manuel), `schedule` (cron).
- Contexte via `${{ github.* }}`, `${{ secrets.* }}` ; résultats dans l'onglet **Actions**, *checks* bloquants sur PR.

## Liens

- [[Anatomie d'un pipeline]] · [[Runners & matrice]] · [[Outils GitHub Actions (act, actionlint, gh)]]
- [[Pull requests & code review]] · [[Tests (unittest)]] · [[Linting & Ruff]] · [[Manipuler des données YAML]]
- [[🔁 CI-CD (MOC)]]
