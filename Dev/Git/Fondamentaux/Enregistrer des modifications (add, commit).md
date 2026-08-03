---
created: 22.06.2026 | 13:52
tags:
  - git
  - fondamentaux
  - commit
---
# Enregistrer des modifications : add, commit, status

## À quoi ça sert

C'est le **cycle quotidien** de tout utilisateur Git : voir ce qui a changé (`status`), choisir ce qu'on enregistre (`add`), vérifier (`diff`), puis figer un instantané dans l'historique (`commit`).

## Les 3 zones de Git

Comprendre ce schéma est la clé de tout le reste — voir [[Comprendre Git (snapshots)]].

```
Working Directory  --git add-->  Staging Area  --git commit-->  Repository
(vos fichiers)                   (le "panier")                  (l'historique)
```

> [!example] L'analogie du supermarché
> `git add` = remplir votre **panier** (vous choisissez quoi mettre). `git commit` = passer en **caisse** (l'achat est enregistré définitivement).

## Le cycle de vie d'un fichier

Un fichier passe par 4 états :

`non suivi (untracked)` → `non modifié` → `modifié` → `indexé (staged)`

- **non suivi** : Git ne le connaît pas encore.
- `git add` le fait passer à **indexé**.
- `git commit` l'enregistre, il redevient **non modifié** jusqu'à la prochaine édition.

## `git status` — voir l'état des fichiers

La commande à utiliser **avant chaque add et chaque commit**.

```bash
git status        # vue détaillée
git status -s     # vue compacte (short)
```

En version courte `-s`, la lecture des colonnes :

```
A  index.html     # A = ajouté (staged)
 M style.css      # M (colonne droite) = modifié, pas encore indexé
?? script.js      # ?? = non suivi
```

> Colonne **gauche** = Staging Area · colonne **droite** = Working Directory.

## `git add` — préparer (indexer) les modifications

```bash
git add index.html              # un fichier
git add index.html style.css    # plusieurs fichiers
git add .                       # TOUT le dossier courant
git add -p style.css            # mode interactif : choisir bloc par bloc
```

> [!warning] Attention à `git add .`
> Il ajoute tout (modifs, nouveaux fichiers, suppressions). Toujours vérifier avec `git status` d'abord, et avoir un [[Créer un dépôt & .gitignore|.gitignore]] propre — sinon risque de committer des secrets ou des fichiers temporaires.

Le mode patch `git add -p` propose chaque bloc (*hunk*) : `y` (oui), `n` (non), `q` (quitter), `s` (découper). Idéal pour des commits propres et ciblés.

## `git diff` — inspecter ce qui a changé

| Commande | Compare | Montre |
|---|---|---|
| `git diff` | Working Dir ↔ Staging | Modifs **non indexées** |
| `git diff --staged` | Staging ↔ dernier commit | Ce qui **sera** committé |
| `git diff HEAD` | Working Dir ↔ dernier commit | **Toutes** les modifs |

Dans la sortie : lignes `+` = ajouts, lignes `-` = suppressions.

## `git commit` — enregistrer l'instantané

Chaque commit a un **SHA** unique (identifiant) et un message.

```bash
git commit -m "Ajout de la page d'accueil"     # message en une ligne
git commit                                       # ouvre l'éditeur (message détaillé)
git commit -am "Correction couleur"              # add + commit des fichiers DÉJÀ suivis
```

> [!warning] `-am` n'inclut PAS les nouveaux fichiers
> L'option `-a` indexe seulement les fichiers **déjà suivis**. Un nouveau fichier (untracked) doit passer par `git add` d'abord.

Modifier le **dernier** commit (oubli de fichier ou faute dans le message) :

```bash
git add fichier-oublie.css
git commit --amend
```

> [!danger] `--amend` uniquement en local
> Ne jamais modifier un commit **déjà poussé** : ça réécrit l'historique et casse celui des collègues.

## Écrire de bons messages

| Règle | Exemple |
|---|---|
| Titre court (≤ 50 car.) | `Ajout de la page de contact` |
| Verbe à l'impératif | `Ajoute` (pas « Ajouté ») |
| Ligne vide après le titre | sépare titre / corps |
| Le corps explique le **pourquoi** | pas le « quoi » |

En équipe, adopter le format **Conventional Commits** (`feat:`, `fix:`, `docs:`…) → voir [[Conventional Commits]].

## Annuler / retirer

```bash
git restore --staged style.css   # désindexer (garde les modifs) — ancien : git reset HEAD
git rm ancien.txt                # supprimer le fichier ET le sortir du suivi
git rm --cached secret.env       # arrêter de suivre SANS supprimer du disque
```

Pour aller plus loin : [[Annuler des modifications]].

## Points clés (À retenir)

- `git status` est votre **meilleur ami** : avant chaque add et chaque commit.
- `git add` remplit le panier ; `git add -p` pour un contrôle fin.
- `git diff` = non indexé · `git diff --staged` = ce qui sera committé.
- `git commit -m "..."` fige l'instantané dans l'historique.
- Créez un **.gitignore avant le premier commit**. Jamais de secrets (`.env`, clés, tokens) dans Git.

## Liens

- [[Comprendre Git (snapshots)]]
- [[Créer un dépôt & .gitignore]]
- [[Consulter l'historique (log, diff)]] · [[Annuler des modifications]]
- [[Conventional Commits]]
- [[🌿 Git (MOC)]]
