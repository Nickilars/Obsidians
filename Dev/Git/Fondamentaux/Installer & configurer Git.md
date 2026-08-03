---
created: 22.06.2026 | 13:52
tags:
  - git
  - fondamentaux
  - configuration
---
# Installer & configurer Git

## Installer Git

```bash
# Linux (Debian/Ubuntu)
sudo apt install git
# Linux (Red Hat/Fedora)
sudo dnf install git
# macOS
brew install git
# Windows
choco install git      # ou télécharger sur git-scm.com
```

Vérifier :

```bash
git --version          # ex : git version 2.45.0
```

## La configuration initiale (à faire une fois)

Git a besoin de savoir **qui tu es** : ton nom et ton email apparaîtront dans chaque commit.

```bash
git config --global user.name "Nicolas Rossel"
git config --global user.email "nr@abilene.ch"
```

> [!info] Les 3 niveaux de configuration
> | Niveau | Option | Portée |
> |---|---|---|
> | système | `--system` | tous les utilisateurs de la machine |
> | global | `--global` | **toi**, tous tes projets (le plus courant) |
> | local | `--local` | **ce projet** uniquement (surcharge le global) |
>
> Le niveau le plus précis l'emporte : un réglage `local` écrase le `global`.

## Réglages utiles

```bash
# Branche par défaut nommée "main" (au lieu de "master")
git config --global init.defaultBranch main

# Ton éditeur pour les messages de commit
git config --global core.editor "code --wait"   # VS Code

# Couleurs dans le terminal
git config --global color.ui auto

# Gérer les fins de ligne (important Windows ↔ Linux)
git config --global core.autocrlf true     # Windows
git config --global core.autocrlf input    # macOS / Linux
```

## Consulter la configuration

```bash
git config --list                  # toute la config
git config --list --show-origin    # + d'où vient chaque valeur
git config user.name               # une valeur précise
```

Les réglages globaux sont stockés dans le fichier `~/.gitconfig` (que tu peux éditer à la main).

## Les alias (gagner du temps)

Créer des raccourcis pour les commandes fréquentes :

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all"
```

Désormais `git st` = `git status`, `git lg` = un joli historique graphique.

## Points clés

- Toujours configurer `user.name` et `user.email` en premier (`--global`).
- 3 niveaux : système < global < local (le plus précis gagne).
- `init.defaultBranch main` pour nommer la branche par défaut.
- `git config --list` pour tout voir ; les **alias** font gagner du temps.

## Liens

- [[Comprendre Git (snapshots)]] · [[Créer un dépôt & .gitignore]]
- [[🌿 Git (MOC)]]
