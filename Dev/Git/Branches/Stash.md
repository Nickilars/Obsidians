---
created: 22.06.2026 | 13:52
tags:
  - git
  - branches
  - stash
---
# Stash — mettre son travail de côté

## Le problème qu'il résout

Tu es en plein milieu d'une modification (non committée) et tu dois **changer de branche** ou récupérer du travail urgent. Git refuse de basculer si ça écrase tes modifs. Tu ne veux pas committer un travail inachevé.

`git stash` **range temporairement** tes modifications en cours dans un tiroir, te rendant un répertoire propre. Tu les ressors quand tu veux.

> Image : un **tiroir** où tu mets ton brouillon le temps de faire autre chose, puis tu le ressors pour reprendre.

## Le cycle de base

```bash
git stash               # range les modifs en cours (working dir redevient propre)
git switch autre-branche  # tu peux maintenant changer de branche, etc.
# ... plus tard ...
git switch ma-branche
git stash pop           # ressort les modifs ET vide le tiroir
```

## Les commandes

```bash
git stash                       # remiser (modifs suivies)
git stash -u                    # inclure aussi les fichiers NON suivis (untracked)
git stash push -m "wip login"   # remiser avec un nom descriptif

git stash list                  # lister les remises (stash@{0}, stash@{1}, ...)
git stash show -p stash@{0}     # voir le contenu d'une remise

git stash pop                   # appliquer la dernière ET la retirer du tiroir
git stash apply                 # appliquer SANS la retirer (reste dans la liste)
git stash apply stash@{1}       # appliquer une remise précise

git stash drop stash@{0}        # supprimer une remise
git stash clear                 # tout vider
```

> [!tip] `pop` vs `apply`
> `pop` = applique **et supprime** du tiroir. `apply` = applique **et garde** dans le tiroir (utile pour appliquer les mêmes modifs sur plusieurs branches).

## Astuce : créer une branche depuis un stash

Si tes modifs remisées entrent en conflit avec l'état actuel :

```bash
git stash branch nouvelle-branche stash@{0}
# crée une branche à partir du point où le stash a été créé, et l'applique
```

## Points clés

- `git stash` range les modifs en cours → working dir propre, sans committer.
- `git stash pop` les ressort (et vide le tiroir) ; `apply` les garde.
- `git stash -u` pour inclure les fichiers non suivis.
- `git stash list` pour voir toutes les remises.
- Idéal pour basculer de branche en urgence sans committer un travail inachevé.

## Liens

- [[Branches & merge]] · [[Cherry-pick]]
- [[Annuler des modifications]]
- [[🌿 Git (MOC)]]
