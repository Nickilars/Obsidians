---
created: 22.06.2026 | 13:52
tags:
  - git
  - fondamentaux
  - gitignore
---
# Créer un dépôt & .gitignore

## Deux façons d'obtenir un dépôt

### 1. Partir d'un projet local : `git init`

```bash
cd mon-projet
git init                  # crée le dossier .git -> le projet est désormais versionné
git status                # vérifier l'état
```

### 2. Copier un dépôt existant : `git clone`

```bash
git clone https://github.com/user/projet.git
git clone git@github.com:user/projet.git   # via SSH
git clone <url> mon-dossier                 # dans un dossier nommé
```

`clone` télécharge **tout l'historique** et configure automatiquement le dépôt distant (`origin`).

## Le premier commit

```bash
git init
git add .                          # indexer tous les fichiers (voir .gitignore d'abord !)
git commit -m "Initial commit"     # premier snapshot
```

→ détaillé dans [[Enregistrer des modifications (add, commit)]].

## Le fichier `.gitignore`

<mark style="background: #ADCCFFA6;">.gitignore</mark> liste les fichiers et dossiers que Git doit **ignorer** : ils n'apparaîtront plus dans `git status` et ne seront jamais committés.

> [!danger] À créer AVANT le premier commit
> Sans `.gitignore`, tu risques de committer des **secrets** (`.env`, clés API), des dépendances lourdes (`node_modules/`, `.venv/`) ou des fichiers temporaires. Un secret committé reste dans l'historique même après suppression.

### Syntaxe

```gitignore
# Commentaire
*.log              # tous les fichiers .log
__pycache__/       # un dossier entier
.env               # un fichier précis (secrets !)
build/             # dossier de build
!important.log     # EXCEPTION : suivre ce fichier malgré *.log
/TODO              # seulement le TODO à la racine (pas dans les sous-dossiers)
doc/**/*.pdf       # tous les .pdf dans doc/ et sous-dossiers
```

| Motif | Correspond à |
|---|---|
| `*.log` | tous les fichiers `.log` |
| `dossier/` | le dossier et tout son contenu |
| `!fichier` | exception : **ne pas** ignorer |
| `/fichier` | seulement à la racine |

### Modèles tout faits

GitHub maintient des modèles par langage : [github.com/github/gitignore](https://github.com/github/gitignore). Exemple Python :

```gitignore
__pycache__/
*.py[cod]
.venv/
*.egg-info/
dist/
.env
```

### Un fichier déjà committé par erreur ?

`.gitignore` n'agit que sur les fichiers **non encore suivis**. Pour un fichier déjà committé :

```bash
git rm --cached secret.env     # arrête de le suivre (le garde sur le disque)
# puis ajoute-le au .gitignore et committe
```

### .gitignore global (préférences perso)

Pour ignorer partout des fichiers liés à **ta** machine/éditeur (`.DS_Store`, `.idea/`) :

```bash
git config --global core.excludesFile ~/.gitignore_global
```

## Points clés

- `git init` (nouveau projet) ou `git clone <url>` (projet existant).
- **Crée le `.gitignore` avant le premier commit.**
- `*.log` (motif), `dossier/`, `!exception`, `/racine`.
- Jamais de secrets dans Git (`.env`, clés, tokens).
- Fichier déjà suivi → `git rm --cached` pour l'exclure.

## Liens

- [[Comprendre Git (snapshots)]] · [[Enregistrer des modifications (add, commit)]]
- [[Installer & configurer Git]]
- [[🌿 Git (MOC)]]
