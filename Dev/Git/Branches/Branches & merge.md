---
created: 22.06.2026 | 13:52
tags:
  - git
  - branches
  - merge
---
# Branches & merge

## À quoi sert une branche

Une <mark style="background: #ADCCFFA6;">branche</mark> est une ligne de développement **indépendante**. Elle te permet de travailler sur une nouvelle fonctionnalité ou un correctif **sans toucher** au code stable (la branche `main`).

> Image : `main` est le tronc de l'arbre. Une branche est une… branche : tu développes dessus tranquillement, puis tu la **greffes** (merge) sur le tronc une fois prête.

Techniquement, une branche est juste un **pointeur léger** vers un commit — d'où sa rapidité.

## Créer et changer de branche

```bash
git branch                      # lister les branches (* = courante)
git branch nouvelle-fonction    # créer une branche
git switch nouvelle-fonction    # basculer dessus
git switch -c nouvelle-fonction # créer ET basculer en une commande ⭐
git switch main                 # revenir sur main
```

> `git switch` (moderne) remplace l'ancien `git checkout` pour changer de branche. `checkout` fonctionne encore mais fait trop de choses différentes.

## Le flux de travail typique

```bash
git switch -c feature/login     # 1. créer une branche depuis main
# ... on code, on committe sur la branche ...
git add . && git commit -m "Ajout du login"
git switch main                 # 2. revenir sur main
git merge feature/login         # 3. fusionner la branche dans main
git branch -d feature/login     # 4. supprimer la branche devenue inutile
```

## `git merge` — fusionner

Le merge intègre les commits d'une branche dans une autre. Deux scénarios :

### Fast-forward (avance rapide)

Si `main` n'a pas bougé depuis la création de la branche, Git **avance simplement** le pointeur. Pas de commit de fusion.

```
Avant :   main → A → B          feature → C → D
Après :   main ──────────────────────────▶ D
```

### Merge commit (fusion à trois branches)

Si `main` a aussi évolué de son côté, Git crée un **commit de fusion** qui réunit les deux histoires.

```bash
git merge feature/login         # crée un "Merge commit" si les deux ont divergé
git merge --no-ff feature/login # FORCE un merge commit (garde la trace de la branche)
```

> [!tip] `--no-ff` pour la lisibilité
> `--no-ff` crée toujours un commit de fusion, même en fast-forward possible. Avantage : l'historique montre clairement « ici, une branche a été intégrée ».

## Voir et nettoyer les branches

```bash
git branch                  # branches locales
git branch -a               # + branches distantes
git branch --merged         # branches déjà fusionnées (sûres à supprimer)
git branch -d ma-branche    # supprimer (refuse si non fusionnée)
git branch -D ma-branche    # forcer la suppression (⚠️ perd les commits)
git branch -m ancien nouveau  # renommer
```

## merge vs rebase (aperçu)

Deux façons d'intégrer du travail :
- **merge** : préserve l'histoire telle quelle, crée un commit de fusion. → cette note.
- **rebase** : réécrit l'histoire pour la rendre linéaire. → [[Rebase]].

Si la fusion provoque un **conflit**, voir [[Résoudre les conflits]].

## Points clés

- Une branche = pointeur léger vers un commit ; sert à isoler le travail.
- `git switch -c nom` pour créer + basculer.
- `git merge branche` intègre la branche dans la branche courante.
- **Fast-forward** (simple avance) vs **merge commit** (histoires divergentes).
- `git branch -d` supprime une branche fusionnée.

## Liens

- [[Résoudre les conflits]] · [[Rebase]] · [[Cherry-pick]]
- [[Workflows Git (Git Flow…)]]
- [[🌿 Git (MOC)]]
