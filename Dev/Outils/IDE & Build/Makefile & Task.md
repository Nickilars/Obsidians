---
created: 22.06.2026 | 13:52
tags:
  - makefile
  - task
  - build
  - outils
---
# Makefile & Task

## Le problème qu'ils résolvent

Un projet accumule des commandes longues : installer, tester, linter, builder, déployer… Personne ne les retient. Un <mark style="background: #ADCCFFA6;">lanceur de tâches</mark> (task runner) leur donne un **nom court** et documente le projet par la même occasion.

Au lieu de `ruff check . --fix && ruff format . && pytest -v`, on tape `make check`.

## Make / Makefile

`make` est l'outil historique (Unix). Il lit un fichier `Makefile` qui définit des **cibles** (targets).

```makefile
# Makefile
install:
	uv sync

test:
	pytest -v

lint:
	ruff check . --fix
	ruff format .

check: lint test          # une cible peut en appeler d'autres

.PHONY: install test lint check
```

Utilisation :

```bash
make install
make test
make check        # lance lint PUIS test
```

> [!warning] Deux pièges classiques du Makefile
> 1. **Indentation par TABULATION** obligatoire (pas des espaces), sinon erreur.
> 2. `.PHONY` déclare les cibles qui ne produisent pas de fichier du même nom — sans ça, `make test` pourrait ne rien faire si un dossier `test/` existe.

## Task (Taskfile) — l'alternative moderne

[Task](https://taskfile.dev) est un lanceur écrit en Go, configuré en **YAML** (`Taskfile.yml`). Plus lisible que Make, multiplateforme (Windows inclus), sans le piège des tabulations.

```yaml
# Taskfile.yml
version: '3'
tasks:
  install:
    cmds:
      - uv sync
  test:
    cmds:
      - pytest -v
  lint:
    cmds:
      - ruff check . --fix
      - ruff format .
  check:
    deps: [lint, test]      # dépendances
```

```bash
task install
task check
task --list        # lister les tâches disponibles
```

## Make ou Task ?

| | Make | Task |
|---|---|---|
| Disponibilité | partout sur Unix | à installer |
| Syntaxe | Makefile (tabulations) | YAML (lisible) |
| Windows | bancal | natif |
| Idéal pour | projets Unix classiques | projets modernes/multiplateformes |

> [!tip] Le réflexe gagnant
> Quel que soit l'outil, expose **toujours** les mêmes cibles standard : `install`, `test`, `lint`, `check`, `run`. N'importe qui (ou la CI, ou [[Configurer CLAUDE.md|Claude Code]]) sait alors démarrer le projet sans deviner les commandes.

## Points clés

- Un task runner donne un **nom court** aux commandes du projet (et le documente).
- **Make** : universel sur Unix, mais tabulations obligatoires + `.PHONY`.
- **Task** : YAML lisible, multiplateforme, à installer.
- Conventionner les cibles : `install`, `test`, `lint`, `check`, `run`.

## Liens

- [[Linting & Ruff]] · [[MegaLinter]] · [[VS Code (extensions, remote, devcontainers)]]
- [[⚙️ Outils (MOC)]]
