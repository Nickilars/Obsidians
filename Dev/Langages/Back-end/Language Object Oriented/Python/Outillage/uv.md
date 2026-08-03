---
created: 22.06.2026 | 13:52
tags:
  - python
  - uv
  - outillage
---
# uv — le gestionnaire Python ultra-rapide

## À quoi ça sert

<mark style="background: #ADCCFFA6;">uv</mark> (écrit en Rust par Astral, les créateurs de [[Linting & Ruff|Ruff]]) est un outil **tout-en-un** qui remplace `pip`, `venv`, `virtualenv`, `pipx`, `poetry` et `pyenv`. Son argument massue : il est **10 à 100× plus rapide** que pip.

En 2026, c'est l'outil recommandé pour démarrer un projet Python.

## Installation

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
# Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## Démarrer un projet

```bash
uv init mon-projet        # crée la structure + pyproject.toml
cd mon-projet
uv add requests           # ajoute une dépendance (crée le venv au besoin)
uv add --dev pytest ruff  # dépendance de développement
uv remove requests        # retire une dépendance
uv run python main.py     # exécute DANS l'environnement du projet
uv run pytest             # lance un outil du projet
```

> `uv` gère le venv **automatiquement** : pas besoin de l'activer à la main, `uv run` s'en charge.

## Gérer les dépendances

uv s'appuie sur deux fichiers, tous deux versionnés dans Git :
- `pyproject.toml` : les dépendances que **tu** déclares.
- `uv.lock` : les versions **exactes** verrouillées (reproductibilité parfaite).

```bash
uv sync          # installe tout selon le lock (reproduit l'environnement)
uv lock          # met à jour le fichier de verrouillage
```

## Gérer les versions de Python (remplace pyenv)

```bash
uv python install 3.12     # installe une version de Python
uv python list             # versions disponibles
uv venv --python 3.12      # crée un venv avec cette version
```

## Remplacer pipx (outils CLI globaux)

```bash
uv tool install ruff       # comme pipx install
uvx ruff check .           # exécute un outil sans l'installer (= pipx run)
```

## Correspondance avec les anciens outils

| Ancien | Équivalent uv |
|---|---|
| `python -m venv .venv` | `uv venv` |
| `pip install X` | `uv add X` |
| `pip install -r requirements.txt` | `uv sync` |
| `pipx install X` | `uv tool install X` |
| `pyenv install 3.12` | `uv python install 3.12` |

## Points clés

- Outil **unique** : venv + paquets + Python + outils CLI, en très rapide.
- `uv add` / `uv remove` / `uv run` au quotidien.
- `pyproject.toml` (déclaré) + `uv.lock` (verrouillé) → tous deux dans Git.
- `uv sync` reproduit l'environnement à l'identique.

## Liens

- [[Environnements virtuels]] · [[pip & pipx]] · [[Linting & Ruff]]
- [[🐍 Python (MOC)]]
