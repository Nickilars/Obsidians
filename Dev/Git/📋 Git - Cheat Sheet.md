---
created: 22.06.2026 | 13:52
tags:
  - git
  - cheatsheet
---
# 📋 Git — Cheat Sheet

> Mémo de commandes. Pour comprendre, voir la note liée. Index : [[🌿 Git (MOC)]].

## Configuration → [[Installer & configurer Git]]

```bash
git config --global user.name "Nom"
git config --global user.email "mail@x.ch"
git config --global init.defaultBranch main
git config --list
git config --global alias.lg "log --oneline --graph --all"
```

## Démarrer → [[Créer un dépôt & .gitignore]]

```bash
git init                       # nouveau dépôt local
git clone <url>                # copier un dépôt distant
```

## Cycle quotidien → [[Enregistrer des modifications (add, commit)]]

```bash
git status            git status -s
git add fichier       git add .        git add -p
git diff              git diff --staged
git commit -m "msg"   git commit -am "msg"    git commit --amend
git restore --staged fichier   # désindexer
git rm --cached fichier        # arrêter de suivre
```

## Historique → [[Consulter l'historique (log, diff)]]

```bash
git log --oneline --graph --all
git log -5      git log --author="X"    git log --grep="mot"
git show <commit>      git show HEAD~2
git blame fichier
```

## Annuler → [[Annuler des modifications]]

```bash
git restore fichier            # annuler modifs non indexées
git restore --staged fichier   # désindexer
git commit --amend             # corriger le dernier commit (local)
git reset --soft HEAD~1        # annule commit, garde tout indexé
git reset HEAD~1               # annule commit, garde modifs
git reset --hard HEAD~1        # ⚠️ annule commit ET jette les modifs
git revert <commit>            # annuler via un NOUVEAU commit (partagé)
git reflog                     # retrouver un commit perdu
```

## Branches → [[Branches & merge]]

```bash
git branch                     # lister
git switch -c nom              # créer + basculer
git switch main                # changer
git merge nom                  # fusionner dans la branche courante
git merge --no-ff nom          # forcer un commit de fusion
git branch -d nom              # supprimer (fusionnée)
git branch -D nom              # forcer la suppression
```

## Conflits → [[Résoudre les conflits]]

```bash
# repérer <<<<<<< ======= >>>>>>>, éditer, supprimer les marqueurs, puis :
git add fichier
git commit
git merge --abort              # tout annuler
git checkout --ours/--theirs fichier   # garder une version en bloc
```

## Rebase → [[Rebase]]

```bash
git rebase main                # rejouer sa branche sur main
git rebase --continue / --abort
git rebase -i HEAD~3           # squash/reword/réordonner (local !)
```

## Stash → [[Stash]]

```bash
git stash            git stash -u      git stash push -m "wip"
git stash list       git stash pop     git stash apply
git stash drop       git stash clear
```

## Cherry-pick → [[Cherry-pick]]

```bash
git cherry-pick <commit>
git cherry-pick --continue / --abort
git cherry-pick -x <commit>    # + traçabilité
```

## Remotes → [[Remotes (push, pull, fetch)]]

```bash
git remote -v
git remote add origin <url>
git fetch                      # télécharge sans fusionner
git pull                       # fetch + merge
git pull --rebase              # fetch + rebase (propre)
git push                       # publier
git push -u origin branche     # 1er push (lie les branches)
# push rejeté -> git pull --rebase puis git push
```

## Tags → [[Tags & versions]]

```bash
git tag -a v1.0.0 -m "Release"     # tag annoté
git tag                            # lister
git push origin --tags             # ⚠️ pousser les tags (pas automatique)
git tag -d v1.0.0                  # supprimer
# SemVer : MAJEUR.MINEUR.CORRECTIF
```

## Raccourci mental

```
Working Dir  --add-->  Staging  --commit-->  Repo  --push-->  Remote
     ▲                                                          │
     └──────────────────  pull / fetch  ◀──────────────────────┘
```
