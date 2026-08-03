---
created: 22.06.2026 | 13:52
tags:
  - git
  - fondamentaux
  - annuler
---
# Annuler des modifications

> [!warning] La question à se poser AVANT tout
> « Le commit que je veux annuler a-t-il déjà été **poussé** (`git push`) sur un dépôt partagé ? »
> - **Non (local)** → tu peux réécrire l'historique (`reset`, `--amend`).
> - **Oui (partagé)** → utilise `revert`, qui ne réécrit pas l'historique.

## Cas 1 — Annuler des modifications dans le Working Directory

Tu as modifié un fichier mais **pas encore** `git add`, et tu veux revenir à la dernière version committée :

```bash
git restore fichier.py        # annule les modifs non indexées (⚠️ irréversible)
git restore .                 # tout le répertoire
```

## Cas 2 — Désindexer (retirer du Staging)

Tu as fait `git add` mais tu veux retirer le fichier du « panier » (sans perdre tes modifs) :

```bash
git restore --staged fichier.py    # revient à l'état "modifié, non indexé"
```

> `restore --staged` puis `restore` = annuler add **puis** annuler les modifs.

## Cas 3 — Modifier le dernier commit (`--amend`)

Oubli d'un fichier ou faute dans le message du **dernier** commit :

```bash
git add fichier-oublie.py
git commit --amend                       # ouvre l'éditeur pour le message
git commit --amend -m "Nouveau message"  # change juste le message
```

> [!danger] `--amend` réécrit le commit (nouveau SHA)
> À n'utiliser que sur un commit **non encore poussé**. Sinon tu désynchronises l'historique des autres.

## Cas 4 — Revenir en arrière de plusieurs commits (`reset`)

`reset` déplace la branche sur un commit antérieur. Trois modes selon ce qu'on garde :

| Commande | Historique | Staging | Working Dir |
|---|---|---|---|
| `git reset --soft HEAD~1` | reculé | **gardé** | gardé |
| `git reset --mixed HEAD~1` *(défaut)* | reculé | vidé | **gardé** |
| `git reset --hard HEAD~1` | reculé | vidé | **supprimé ⚠️** |

```bash
git reset --soft HEAD~1     # annule le commit, garde tout prêt à re-committer
git reset HEAD~1            # annule le commit, garde les modifs (non indexées)
git reset --hard HEAD~1     # ⚠️ annule le commit ET jette les modifs
```

> [!danger] `--hard` détruit le travail non committé
> `git reset --hard` est **irréversible** pour les modifications non sauvegardées. À manier avec précaution.

## Cas 5 — Annuler un commit déjà poussé (`revert`)

`revert` ne supprime rien : il crée un **nouveau commit** qui défait les changements. C'est la méthode **sûre** pour un historique partagé.

```bash
git revert HEAD             # annule le dernier commit via un nouveau commit
git revert 3f7a2b1          # annule un commit précis
```

## reset vs revert — le bon réflexe

| | `reset` | `revert` |
|---|---|---|
| Effet | **réécrit** l'historique | **ajoute** un commit inverse |
| Historique partagé (poussé) ? | ❌ non | ✅ oui |
| Usage | nettoyer en local | annuler proprement en équipe |

## Récupérer un commit « perdu » (`reflog`)

Filet de sécurité : Git garde une trace de tous tes déplacements de HEAD, même après un reset.

```bash
git reflog                 # liste tous les états récents de HEAD
git reset --hard abc123    # revenir à l'état retrouvé
```

## Points clés

- `restore` = annuler des **modifs** ; `restore --staged` = **désindexer**.
- `--amend` = corriger le **dernier** commit (local uniquement).
- `reset` réécrit l'historique : `--soft`/`--mixed` gardent le travail, `--hard` le **détruit**.
- `revert` = seule méthode sûre pour annuler un commit **déjà poussé**.
- `git reflog` rattrape un commit cru perdu.

## Liens

- [[Enregistrer des modifications (add, commit)]] · [[Consulter l'historique (log, diff)]]
- [[Rebase]]
- [[🌿 Git (MOC)]]
