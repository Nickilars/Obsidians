---
created: 22.06.2026 | 13:52
tags:
  - vscode
  - ide
  - outils
---
# VS Code (extensions, remote, devcontainers)

## Qu'est-ce que VS Code ?

<mark style="background: #ADCCFFA6;">Visual Studio Code</mark> est l'éditeur de code le plus utilisé : gratuit, léger, extensible. Son intérêt vient surtout de son **écosystème d'extensions** et de ses modes de développement à distance.

## Les fichiers de config du projet

VS Code lit un dossier `.vscode/` à la racine du projet (versionnable dans Git) :

| Fichier | Rôle |
|---|---|
| `settings.json` | réglages de l'éditeur pour ce projet |
| `extensions.json` | extensions **recommandées** à l'équipe |
| `launch.json` | configurations de débogage |
| `tasks.json` | tâches (build, test…) lançables depuis l'éditeur |

```json
// .vscode/settings.json — exemple Python
{
  "editor.formatOnSave": true,
  "python.defaultInterpreterPath": ".venv/bin/python",
  "[python]": { "editor.defaultFormatter": "charliermarsh.ruff" }
}
```

## Extensions essentielles (dev Python)

| Extension | Pour |
|---|---|
| **Python** (Microsoft) | langage, débogage, venv |
| **Pylance** | autocomplétion, types |
| **Ruff** | lint + format à la sauvegarde → [[Linting & Ruff]] |
| **GitLens** | historique Git enrichi dans l'éditeur |
| **Claude Code** | l'agent directement dans VS Code → [[Installation & prise en main]] |

## Remote - SSH

L'extension **Remote - SSH** permet d'éditer du code **sur une machine distante** (serveur, VM) comme s'il était en local. VS Code tourne chez toi, mais le code, le terminal et les extensions s'exécutent **sur le serveur**.

> Usage : développer directement sur un serveur de dev, sans synchroniser des fichiers à la main.

## Dev Containers

Un <mark style="background: #ADCCFFA6;">Dev Container</mark> définit ton environnement de développement dans un **conteneur Docker** décrit par un fichier `.devcontainer/devcontainer.json`. VS Code ouvre alors le projet **à l'intérieur** du conteneur.

```json
// .devcontainer/devcontainer.json
{
  "image": "mcr.microsoft.com/devcontainers/python:3.12",
  "customizations": {
    "vscode": { "extensions": ["charliermarsh.ruff", "ms-python.python"] }
  }
}
```

> [!tip] L'intérêt : « ça marche chez moi » devient « ça marche partout »
> Tout le monde dans l'équipe (et la CI) utilise **exactement** le même environnement : même version de Python, mêmes outils, mêmes extensions. Fini les écarts de configuration entre machines.

## GitHub Copilot

VS Code intègre aussi des assistants IA comme **GitHub Copilot** (autocomplétion suggestive) et l'extension **Claude Code** (agent complet). Complémentaires : Copilot complète au fil de la frappe, Claude Code mène des tâches entières.

## Points clés

- Config projet dans `.vscode/` (réglages, extensions recommandées, debug, tâches).
- Extensions clés Python : Python, Pylance, **Ruff**, GitLens, Claude Code.
- **Remote - SSH** : éditer sur une machine distante depuis ton VS Code local.
- **Dev Containers** : environnement reproductible dans Docker → même setup pour tous.

## Liens

- [[Linting & Ruff]] · [[Installation & prise en main]] · [[Makefile & Task]]
- [[⚙️ Outils (MOC)]]
