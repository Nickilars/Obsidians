---
created: 22.06.2026 | 13:52
tags:
  - git
  - collaboration
  - remote
---
# Remotes : push, pull, fetch

## Qu'est-ce qu'un remote ?

Un <mark style="background: #ADCCFFA6;">remote</mark> (dépôt distant) est une copie de ton dépôt hébergée ailleurs : GitHub, GitLab, Bitbucket, un serveur d'entreprise… C'est le point de synchronisation entre les membres d'une équipe.

Par convention, le remote principal s'appelle <mark style="background: #FF5582A6;">origin</mark>.

> Rappel : Git est **distribué**. Tu travailles en local, puis tu **synchronises** avec le remote quand tu veux.

## Gérer les remotes

```bash
git remote -v                                   # lister les remotes (url fetch/push)
git remote add origin https://github.com/u/p.git  # ajouter un remote
git remote remove origin                        # supprimer
git remote rename origin upstream               # renommer
```

## Les 3 commandes de synchronisation

```bash
git fetch        # RÉCUPÈRE les changements distants SANS les fusionner
git pull         # = fetch + merge : récupère ET intègre dans ta branche
git push         # ENVOIE tes commits locaux vers le remote
```

| Commande | Sens | Effet |
|---|---|---|
| `git fetch` | distant → local | télécharge, **ne touche pas** à ton travail |
| `git pull` | distant → local | télécharge **et fusionne** (`fetch` + `merge`) |
| `git push` | local → distant | publie tes commits |

> [!tip] `fetch` puis regarder, ou `pull` directement ?
> `fetch` est plus sûr : tu télécharges, tu inspectes (`git log origin/main`), puis tu décides de fusionner. `pull` fait tout d'un coup — pratique mais peut surprendre avec un merge inattendu.

## Le premier push d'une branche

```bash
git push -u origin ma-branche
# -u (--set-upstream) lie ta branche locale à la distante.
# Ensuite, un simple `git push` / `git pull` suffit.
```

## Récupérer le travail des autres

```bash
git switch main
git pull              # récupère les derniers changements de origin/main
```

## pull avec rebase (historique propre)

```bash
git pull --rebase     # rejoue tes commits locaux par-dessus les distants (pas de merge commit)
git config --global pull.rebase true   # pour en faire le comportement par défaut
```

→ voir [[Rebase]].

## Push rejeté ? (cas très fréquent)

```
! [rejected] main -> main (fetch first)
```

Cela signifie que le remote a des commits que tu n'as pas. La marche à suivre :

```bash
git pull --rebase     # récupère et réintègre le travail distant
# (résous d'éventuels conflits -> voir [[Résoudre les conflits]])
git push              # repousse
```

> [!danger] Jamais de `git push --force` sur une branche partagée
> `--force` écrase l'historique distant et peut **détruire le travail des autres**. Si vraiment nécessaire (sur ta propre branche), utilise `--force-with-lease`, plus sûr : il refuse si quelqu'un a poussé entre-temps.

## Points clés

- `origin` = nom du remote principal par convention.
- `fetch` (télécharge), `pull` (télécharge + fusionne), `push` (publie).
- 1ᵉʳ push : `git push -u origin branche` pour lier les branches.
- Push rejeté → `git pull --rebase` puis `git push`.
- **Jamais** `--force` sur une branche partagée (au pire `--force-with-lease`).

## Liens

- [[Pull requests & code review]] · [[Workflows Git (Git Flow…)]]
- [[Résoudre les conflits]] · [[Rebase]]
- [[🌿 Git (MOC)]]
