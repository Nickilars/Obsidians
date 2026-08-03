---
created: 22.06.2026 | 13:52
tags:
  - git
  - branches
  - cherry-pick
---
# Cherry-pick

## L'idée

`git cherry-pick` applique **un commit précis** d'une branche sur ta branche courante, **sans** fusionner toute la branche. Tu « cueilles » (cherry-pick) exactement le commit qui t'intéresse.

> Image : au lieu de prendre tout le panier (merge), tu **piques une seule cerise** (un commit) et tu la poses sur ta branche.

## Cas d'usage typiques

- Un **correctif urgent** committé sur `main` doit aussi aller sur une branche de release.
- Un commit a été fait **sur la mauvaise branche** : tu le récupères sur la bonne.
- Tu veux **un seul** commit d'une branche, pas les autres.

## Utilisation

```bash
git switch ma-branche
git cherry-pick 3f7a2b1            # applique le commit 3f7a2b1 ici
git cherry-pick abc123 def456      # plusieurs commits, dans l'ordre
git cherry-pick abc123..def456     # une plage de commits (abc exclu)
```

Cela crée un **nouveau commit** (nouveau SHA) avec les mêmes changements.

## En cas de conflit

Comme pour un merge :

```bash
# résous les conflits, puis :
git add fichier.py
git cherry-pick --continue
git cherry-pick --abort       # annuler
```

## Options utiles

```bash
git cherry-pick -x abc123     # ajoute "(cherry picked from ...)" au message (traçabilité)
git cherry-pick -n abc123     # applique SANS committer (--no-commit), pour ajuster avant
```

> [!warning] Attention aux doublons
> Cherry-pick **duplique** le changement (deux commits, deux SHA différents pour le même contenu). Si plus tard tu merges aussi la branche d'origine, tu peux te retrouver avec le changement deux fois. À réserver aux cas ponctuels ; pour intégrer durablement, préfère [[Branches & merge|merge]] ou [[Rebase|rebase]].

## Points clés

- Cherry-pick = appliquer **un commit ciblé** sur la branche courante.
- Idéal pour un hotfix ou un commit fait au mauvais endroit.
- Crée un **nouveau** commit (SHA différent) → risque de doublon si on merge ensuite.
- Conflit → résoudre + `git cherry-pick --continue`.

## Liens

- [[Branches & merge]] · [[Rebase]] · [[Stash]]
- [[🌿 Git (MOC)]]
