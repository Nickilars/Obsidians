---
created: 22.06.2026 | 13:52
tags:
  - git
  - collaboration
  - pull-request
  - code-review
---
# Pull requests & code review

## Qu'est-ce qu'une Pull Request ?

Une <mark style="background: #ADCCFFA6;">Pull Request</mark> (PR sur GitHub) — appelée *Merge Request* (MR) sur GitLab — est une **demande d'intégration** : « voici les commits de ma branche, merci de les relire et de les fusionner dans `main` ».

Ce n'est pas une commande Git mais une fonctionnalité des plateformes (GitHub, GitLab…). C'est le **cœur de la collaboration** moderne : on ne pousse jamais directement sur `main`, on passe par une PR relue.

## Le cycle complet

```bash
# 1. Créer une branche dédiée
git switch -c feature/contact

# 2. Travailler et committer
git add . && git commit -m "feat: ajout du formulaire de contact"

# 3. Publier la branche
git push -u origin feature/contact
```

4. Sur GitHub/GitLab : **ouvrir la PR** (la plateforme propose un bouton après le push).
5. Les collègues **relisent** (code review), commentent, demandent des changements.
6. On corrige en poussant de **nouveaux commits** sur la même branche (la PR se met à jour).
7. Une fois approuvée et la CI verte → **merge**, puis suppression de la branche.

## Écrire une bonne PR

- **Titre clair** au format [[Conventional Commits]] (`feat: ...`, `fix: ...`).
- **Description** : le *pourquoi*, comment tester, captures d'écran si UI.
- PR **petite et ciblée** : plus facile et plus rapide à relire qu'un énorme diff.
- Lier l'issue concernée (`Closes #42`) pour fermeture automatique au merge.

> [!tip] La taille compte
> Une PR de 50 lignes est relue en profondeur ; une PR de 2000 lignes reçoit un « LGTM » sans vraie relecture. Découpe ton travail.

## La code review : bonnes pratiques

**Côté relecteur :**
- Vérifier la **logique**, la lisibilité, les tests, la sécurité — pas seulement le style (le [[Linting & Ruff|linter]] s'en charge).
- Commentaires **bienveillants et concrets** : proposer, expliquer le pourquoi.
- Distinguer le **bloquant** (« il faut changer ça ») du **suggestif** (« nit: tu pourrais… »).

**Côté auteur :**
- Ne pas le prendre personnellement : on relit le **code**, pas la personne.
- Répondre à chaque commentaire ; pousser les corrections sur la même branche.

## Fusionner : 3 stratégies

| Stratégie | Effet sur l'historique |
|---|---|
| **Merge commit** | garde tous les commits + un commit de fusion |
| **Squash and merge** ⭐ | regroupe tous les commits de la PR en **un seul** (historique propre) |
| **Rebase and merge** | rejoue les commits sur main, sans commit de fusion (linéaire) |

`Squash and merge` est souvent préféré : une PR = un commit propre dans `main`.

## La CI (intégration continue)

La plupart des équipes branchent une **CI** sur les PR : à chaque push, un pipeline lance automatiquement les [[Tests (unittest)|tests]], le [[Linting & Ruff|lint]] et la sécurité. Le merge est **bloqué** tant que tout n'est pas vert.

## Points clés

- PR = demande de relecture + intégration ; on ne pousse pas directement sur `main`.
- Cycle : branche → push → PR → review → corrections → merge.
- PR **petite et ciblée**, titre en Conventional Commits, description du *pourquoi*.
- `Squash and merge` pour un historique propre (1 PR = 1 commit).
- La CI valide tests/lint/sécurité avant le merge.

## Liens

- [[Remotes (push, pull, fetch)]] · [[Workflows Git (Git Flow…)]]
- [[Conventional Commits]] · [[Tests (unittest)]] · [[Linting & Ruff]]
- [[🌿 Git (MOC)]]
