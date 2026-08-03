---
created: 22.06.2026 | 13:52
tags:
  - git
  - branches
  - conflits
  - merge
---
# Résoudre les conflits de merge

## D'où vient un conflit ?

Un <mark style="background: #FF5582A6;">conflit</mark> survient quand deux branches ont modifié **la même portion du même fichier** de manière différente. Git ne peut pas décider à ta place quelle version garder : il te demande de **trancher manuellement**.

> Les conflits sont **normaux**, pas un bug. Ils n'arrivent que sur les lignes réellement en concurrence — le reste fusionne tout seul.

## Ce qui se passe

```bash
git merge feature/login
# Auto-merging app.py
# CONFLICT (content): Merge conflict in app.py
# Automatic merge failed; fix conflicts and then commit the result.
```

`git status` te montre alors les fichiers « Unmerged ».

## Lire les marqueurs de conflit

Git insère des marqueurs dans le fichier concerné :

```python
<<<<<<< HEAD
message = "Bonjour"          # ta version (branche courante)
=======
message = "Salut"            # la version entrante (branche fusionnée)
>>>>>>> feature/login
```

| Marqueur | Signifie |
|---|---|
| `<<<<<<< HEAD` | début de **ta** version (branche actuelle) |
| `=======` | séparateur |
| `>>>>>>> feature/login` | fin de la version **entrante** |

## Résoudre, étape par étape

1. **Ouvre** chaque fichier en conflit.
2. **Choisis** : garder l'une, l'autre, ou combiner les deux.
3. **Supprime les marqueurs** `<<<<<<<`, `=======`, `>>>>>>>`.
4. Le fichier doit refléter le résultat final voulu :

```python
message = "Salut"     # version retenue, marqueurs retirés
```

5. **Indexe** le fichier résolu et **finalise** le merge :

```bash
git add app.py
git commit              # message de merge pré-rempli, valide-le
```

## Outils pour aller plus vite

```bash
git status                 # quels fichiers sont en conflit
git mergetool              # ouvre un outil visuel de résolution
git merge --abort          # ⭐ tout annuler et revenir AVANT le merge
```

> [!tip] En cas de doute : `git merge --abort`
> Si tu es perdu, `--abort` annule complètement le merge et te ramène à l'état d'avant. Tu peux recommencer tranquillement.

L'éditeur (VS Code) affiche des boutons « Accept Current / Incoming / Both » au-dessus de chaque conflit — bien plus confortable que l'édition manuelle.

## Choisir une version en bloc

```bash
git checkout --ours app.py     # garder TA version pour ce fichier
git checkout --theirs app.py   # garder la version entrante
git add app.py
```

## Réduire les conflits à l'avenir

- Committer **souvent** et par petits morceaux.
- Garder ses branches **courtes** et les fusionner régulièrement.
- Synchroniser souvent avec `main` (`git pull` / `git rebase main`).
- Se mettre d'accord sur le **formatage** (un formateur comme [[Linting & Ruff|Ruff]] évite les conflits de style).

## Points clés

- Conflit = mêmes lignes modifiées des deux côtés → décision manuelle.
- Repérer `<<<<<<<` / `=======` / `>>>>>>>`, choisir, **supprimer les marqueurs**.
- `git add` + `git commit` pour finaliser.
- `git merge --abort` pour tout annuler en cas de doute.
- Commits petits et fréquents = moins de conflits.

## Liens

- [[Branches & merge]] · [[Rebase]]
- [[Remotes (push, pull, fetch)]]
- [[🌿 Git (MOC)]]
