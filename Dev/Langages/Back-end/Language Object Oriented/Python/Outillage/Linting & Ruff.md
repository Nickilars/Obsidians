---
created: 22.06.2026 | 13:52
tags:
  - python
  - linting
  - ruff
  - qualite
---
# Linting & formatage (Ruff)

## Deux notions à distinguer

- <mark style="background: #ADCCFFA6;">Linter</mark> : analyse ton code **sans l'exécuter** pour repérer les erreurs, mauvaises pratiques, variables inutilisées, imports manquants… (ex. avertissement « variable jamais utilisée »).
- <mark style="background: #ADCCFFA6;">Formateur</mark> : **reformate** automatiquement le code selon un style cohérent (espaces, sauts de ligne, guillemets). Tu ne discutes plus du style en équipe : l'outil tranche.

Le standard de style Python s'appelle **PEP 8**.

## Ruff : l'outil tout-en-un (2026)

<mark style="background: #FF5582A6;">Ruff</mark> (écrit en Rust, donc ultra-rapide) fait **les deux** : linter ET formateur. Il remplace à lui seul les anciens outils (`flake8`, `black`, `isort`, `pylint`).

### Installation

```bash
pipx install ruff        # en outil global (voir [[pip & pipx]])
# ou
pip install ruff         # dans le venv du projet
```

### Les commandes essentielles

```bash
ruff check .             # analyse (lint) tout le projet
ruff check . --fix       # corrige automatiquement ce qui peut l'être
ruff format .            # reformate le code (comme black)
ruff check . --watch     # surveille et relance à chaque sauvegarde
```

## Configuration dans `pyproject.toml`

On centralise les règles à la racine du projet :

```toml
[tool.ruff]
line-length = 88            # longueur de ligne max
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I"]    # E=style, F=erreurs, I=tri des imports
ignore = ["E501"]           # règles à ignorer
```

> Les **codes de règles** : `E`/`W` = style (PEP 8), `F` = erreurs (Pyflakes), `I` = imports (isort), `B` = bugs probables (bugbear)…

## L'intégrer à ton workflow

- **Éditeur** : l'extension Ruff (VS Code) lint et formate à chaque sauvegarde → voir [[VS Code (extensions, remote, devcontainers)]].
- **Pre-commit** : lancer Ruff automatiquement avant chaque commit Git.
- **CI/CD** : `ruff check .` dans le pipeline bloque le merge si le code n'est pas propre.

> [!tip] Le combo gagnant
> `ruff check . --fix && ruff format .` : corrige les erreurs détectables **puis** reformate. À mettre dans un [[Makefile & Task|Makefile]] (`make lint`) pour le lancer d'une seule commande.

## Points clés

- **Linter** = détecte les problèmes ; **formateur** = impose un style.
- **Ruff** fait les deux, très vite, et remplace flake8/black/isort/pylint.
- `ruff check . --fix` (corrige) + `ruff format .` (reformate).
- Configuration dans `pyproject.toml`.
- À brancher sur l'éditeur, pre-commit et la CI.

## Liens

- [[Tests (unittest)]] · [[pip & pipx]]
- [[VS Code (extensions, remote, devcontainers)]] · [[MegaLinter]] · [[Makefile & Task]]
- [[🐍 Python (MOC)]]
