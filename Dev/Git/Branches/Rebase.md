---
created: 22.06.2026 | 13:52
tags:
  - git
  - branches
  - rebase
---
# Rebase

## L'idée

`git rebase` **rejoue** les commits de ta branche **au-dessus** d'une autre, comme si tu venais juste de la créer. Résultat : un historique **linéaire**, sans commit de fusion.

> Image : le merge **assemble** deux routes avec un carrefour (commit de fusion). Le rebase **déplace** le point de départ de ta branche pour qu'elle parte du dernier état de `main` — l'historique reste une ligne droite.

## merge vs rebase (le même travail, deux histoires)

```
Départ :
  main:     A───B───C
                 \
  feature:        D───E

Après git merge main (depuis feature) :     Après git rebase main (depuis feature) :
  A───B───C                                   A───B───C
       \       \                                       \
        D───E───M  (commit de fusion)                   D'──E'  (rejoués, linéaire)
```

| | merge | rebase |
|---|---|---|
| Historique | préservé, avec commit de fusion | **linéaire**, réécrit |
| Lisibilité | montre les vraies branches | plus propre, plus simple |
| SHA des commits | inchangés | **changent** (commits réécrits) |

## Utilisation courante

Mettre à jour ta branche avec les derniers changements de `main`, proprement :

```bash
git switch feature/login
git rebase main            # rejoue tes commits par-dessus le main à jour
```

S'il y a un conflit pendant le rebase :

```bash
# résous le conflit dans le(s) fichier(s), puis :
git add fichier.py
git rebase --continue      # poursuivre
git rebase --abort         # ⭐ tout annuler et revenir à l'état d'avant
```

## Rebase interactif — nettoyer ses commits

`rebase -i` permet de **réécrire** une série de commits avant de les partager : fusionner, renommer, réordonner, supprimer.

```bash
git rebase -i HEAD~3       # éditer les 3 derniers commits
```

Git ouvre une liste où tu remplaces `pick` par une action :

| Action | Effet |
|---|---|
| `pick` | garder le commit tel quel |
| `reword` | changer le message |
| `squash` | fusionner avec le commit précédent (garde les 2 messages) |
| `fixup` | fusionner avec le précédent (jette le message) |
| `drop` | supprimer le commit |

Usage typique : **regrouper** (« squash ») 5 petits commits « wip » en un seul commit propre avant la pull request.

## La règle d'or du rebase

> [!danger] Ne jamais rebaser des commits déjà poussés et partagés
> Le rebase **réécrit** les commits (nouveaux SHA). Si d'autres ont déjà ces commits, tu désynchronises tout le monde et provoques des conflits massifs.
>
> **Règle :** rebase uniquement des commits **locaux**, qui n'ont pas encore été poussés. Pour le travail public, utilise `merge`.

## Points clés

- Rebase = rejouer ses commits ailleurs → historique **linéaire**.
- `git rebase main` pour mettre sa branche à jour proprement.
- Conflit → résoudre + `git rebase --continue` (ou `--abort`).
- `git rebase -i` pour **squash/reword/réordonner** ses commits avant partage.
- **Jamais** sur des commits déjà poussés/partagés.

## Liens

- [[Branches & merge]] · [[Résoudre les conflits]] · [[Cherry-pick]]
- [[Annuler des modifications]]
- [[🌿 Git (MOC)]]
