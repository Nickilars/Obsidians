---
created: 23.06.2026 | 09:30
tags:
  - python
  - poetry
  - dependances
  - pratique
---
# Poetry : gestion de projet

## À quoi ça sert

<mark style="background: #ADCCFFA6;">Poetry</mark> gère un projet Python de bout en bout : **dépendances**, **environnement virtuel** et **packaging** (publication sur PyPI), le tout via un seul fichier `pyproject.toml`. Il remplace le combo `pip` + `venv` + `setup.py` par un outil cohérent.

> C'est l'ancêtre direct de [[uv]] (qui fait la même chose en beaucoup plus rapide). Poetry reste très répandu ; tu le croiseras sur de nombreux projets existants.

Installation (en outil global, via [[pip & pipx|pipx]]) :

```bash
pipx install poetry
poetry --version
```

## Démarrer un projet

```bash
poetry new mon-projet      # crée une arborescence complète
# ou, dans un projet existant :
poetry init                # crée juste le pyproject.toml (assistant interactif)
```

## Gérer les dépendances

```bash
poetry add requests              # ajoute une dépendance (+ maj du lock)
poetry add --group dev pytest    # dépendance de développement
poetry remove requests           # retire
poetry install                   # installe tout selon pyproject.toml / lock
poetry update                    # met à jour selon les contraintes
poetry show --tree               # arbre des dépendances
```

## Exécuter dans l'environnement

Poetry crée et gère le venv **automatiquement** :

```bash
poetry run python main.py        # exécute dans l'environnement du projet
poetry run pytest
poetry shell                     # ouvre un shell avec le venv activé
```

## Le `pyproject.toml`

Le fichier central, **versionné dans Git** :

```toml
[tool.poetry]
name = "mon-projet"
version = "0.1.0"
description = "Un exemple"

[tool.poetry.dependencies]
python = "^3.12"
requests = "^2.31"

[tool.poetry.group.dev.dependencies]
pytest = "^8.0"
ruff = "^0.6"
```

À côté, `poetry.lock` fige les versions **exactes** (reproductibilité) → lui aussi dans Git.

> [!info] La notation `^` (caret)
> `^2.31` = « compatible avec 2.31 » → autorise les mises à jour mineures/correctifs (2.31 → 2.45) mais **pas** la majeure suivante (3.0). Suit le [[Tags & versions|versionnage sémantique]].

## Poetry vs uv vs pip

| | pip + venv | Poetry | uv |
|---|---|---|---|
| Dépendances | manuel (`requirements.txt`) | ✅ `pyproject.toml` + lock | ✅ `pyproject.toml` + lock |
| Venv géré | non | ✅ | ✅ |
| Vitesse | moyenne | moyenne | ⚡ très rapide |
| Packaging | non | ✅ | ✅ |

> [!tip] Lequel choisir en 2026 ?
> Pour un **nouveau** projet, privilégie [[uv]] (même approche, bien plus rapide). Apprends Poetry car tu le **rencontreras** sur l'existant, et les concepts (`pyproject.toml`, lockfile, groupes) sont identiques.

## Points clés

- Poetry = dépendances + venv + packaging via `pyproject.toml`.
- `poetry add/remove/install/update`, `poetry run`, `poetry shell`.
- `pyproject.toml` (déclaré) + `poetry.lock` (figé) → tous deux dans Git.
- `^2.31` = compatible jusqu'à la prochaine majeure (SemVer).
- Mêmes concepts que [[uv]], qui est plus rapide pour les nouveaux projets.

## Liens

- [[uv]] · [[pip & pipx]] · [[Environnements virtuels]] · [[Tags & versions]]
- [[🐍 Python (MOC)]]
