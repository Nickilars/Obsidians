---
created: 22.06.2026 | 13:52
tags:
  - git
  - fondamentaux
  - historique
---
# Consulter l'historique : log & diff

## `git log` — parcourir les commits

Affiche la liste des commits, du plus récent au plus ancien.

```bash
git log                    # historique complet (q pour quitter)
git log --oneline          # une ligne par commit (compact) ⭐
git log --graph --oneline --all   # vue graphique des branches
git log -5                 # les 5 derniers commits
git log -p                 # avec le diff de chaque commit
git log --stat             # résumé des fichiers modifiés
```

Exemple en `--oneline` :

```
3f7a2b1 (HEAD -> main) Ajout de la page de contact
a1b2c3d Correction du calcul TTC
9e8d7c6 Initial commit
```

> Le `3f7a2b1` est le **SHA court** du commit (son identifiant). `HEAD -> main` indique où tu te trouves.

## Filtrer l'historique

```bash
git log --author="Nicolas"          # par auteur
git log --since="2 weeks ago"       # par date
git log --grep="TTC"                # par mot dans le message
git log -- fichier.py               # les commits touchant un fichier
git log main..feature               # commits de feature absents de main
```

## Formater l'affichage

```bash
git log --pretty=format:"%h %an %ar : %s"
# %h = SHA court · %an = auteur · %ar = date relative · %s = message
```

## `git diff` — voir les modifications

Rappel des comparaisons (voir aussi [[Enregistrer des modifications (add, commit)]]) :

| Commande | Compare | Montre |
|---|---|---|
| `git diff` | Working Dir ↔ Staging | modifs **non indexées** |
| `git diff --staged` | Staging ↔ dernier commit | ce qui **sera** committé |
| `git diff HEAD` | Working Dir ↔ dernier commit | **toutes** les modifs |
| `git diff abc123 def456` | entre deux commits | différences entre ces commits |
| `git diff main feature` | entre deux branches | différences entre branches |

Dans la sortie : `+` = ligne ajoutée, `-` = ligne supprimée.

## `git show` — détailler un commit

```bash
git show                   # le dernier commit (message + diff)
git show 3f7a2b1           # un commit précis
git show HEAD~2            # l'avant-avant-dernier commit
```

> `HEAD~1` = commit précédent, `HEAD~2` = deux avant, etc.

## `git blame` — qui a écrit cette ligne ?

```bash
git blame fichier.py       # annote chaque ligne : commit + auteur + date
```

Pratique pour comprendre **pourquoi** une ligne existe et qui interroger.

## Points clés

- `git log --oneline` au quotidien ; `--graph --all` pour visualiser les branches.
- Filtres : `--author`, `--since`, `--grep`, `-- fichier`.
- `git diff` (non indexé) vs `--staged` (indexé) vs `HEAD` (tout).
- `git show <commit>` détaille un commit ; `HEAD~n` = n commits en arrière.
- `git blame` : qui a écrit/modifié chaque ligne.

## Liens

- [[Enregistrer des modifications (add, commit)]] · [[Annuler des modifications]]
- [[🌿 Git (MOC)]]
