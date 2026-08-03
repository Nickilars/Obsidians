---
created: 22.06.2026 | 13:52
tags:
  - python
  - venv
  - outillage
---
# Les environnements virtuels

## Le problème qu'ils résolvent

Chaque projet Python a besoin de bibliothèques (paquets) à des versions précises. Si tu installes tout « globalement », le projet A qui veut `requests 2.25` entre en **conflit** avec le projet B qui veut `requests 2.31`.

Un <mark style="background: #ADCCFFA6;">environnement virtuel</mark> (venv) est un dossier isolé contenant **sa propre copie de Python et ses propres paquets**. Chaque projet a le sien → plus de conflits.

> Règle d'or : **un projet = un environnement virtuel.**

## Avec `venv` (inclus dans Python)

```bash
# 1. Créer l'environnement (dossier .venv dans le projet)
python -m venv .venv

# 2. L'activer
source .venv/bin/activate      # Linux / macOS
.venv\Scripts\activate         # Windows (PowerShell / cmd)

# 3. Installer des paquets (ils vont DANS le venv)
pip install requests

# 4. Le désactiver
deactivate
```

Quand le venv est activé, le terminal affiche son nom : `(.venv) $`. Tout `pip install` s'y fait alors localement.

## Figer et reproduire les dépendances

Pour que quelqu'un d'autre (ou un serveur) recrée le même environnement :

```bash
pip freeze > requirements.txt        # liste les paquets + versions exactes
pip install -r requirements.txt      # réinstalle tout à l'identique
```

> [!tip] Toujours ignorer `.venv` dans Git
> Le dossier `.venv` ne se versionne **pas** (il est lourd et spécifique à ta machine). On l'ajoute au `.gitignore` ; c'est `requirements.txt` (ou `pyproject.toml`) qu'on versionne.

## Les outils modernes (recommandés en 2026)

`venv` + `pip` fonctionnent, mais des outils plus rapides gèrent **tout** (venv + dépendances + version de Python) :

| Outil | Rôle |
|---|---|
| **uv** | ultra-rapide (écrit en Rust), gère venv + paquets + Python → [[uv]] |
| **Poetry** | gestion de dépendances + packaging via `pyproject.toml` |
| **pyenv** | installer/basculer entre plusieurs versions de Python |

Exemple avec `uv` (le plus rapide aujourd'hui) :

```bash
uv venv                 # crée le venv
uv pip install requests # installe (beaucoup plus vite que pip)
```

## Points clés

- Un venv = Python + paquets **isolés** par projet → évite les conflits de versions.
- `python -m venv .venv` puis `activate` / `deactivate`.
- `pip freeze > requirements.txt` pour figer, `-r` pour réinstaller.
- `.venv` va dans le `.gitignore`.
- En 2026, **uv** est l'outil moderne recommandé (rapide, tout-en-un).

## Liens

- [[pip & pipx]] · [[uv]] · [[Modules]]
- [[Créer un dépôt & .gitignore]]
- [[🐍 Python (MOC)]]
