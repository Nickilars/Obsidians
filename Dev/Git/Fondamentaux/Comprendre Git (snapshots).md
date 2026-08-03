---
created: 22.06.2026 | 13:52
tags:
  - git
  - fondamentaux
  - concept
---
# Comprendre Git : snapshots et 3 états

## Qu'est-ce que Git ?

<mark style="background: #ADCCFFA6;">Git</mark> est un **système de contrôle de version** : il enregistre l'historique de ton projet, te permet de revenir en arrière, de travailler à plusieurs et de gérer plusieurs versions en parallèle. C'est l'outil standard du développement moderne.

> Git est **distribué** : chaque développeur possède une **copie complète** de l'historique sur sa machine. Pas besoin d'être connecté au serveur pour committer ou consulter l'historique.

## L'idée clé : des snapshots, pas des différences

Beaucoup d'outils de versionnage enregistrent une **liste de modifications** (« telle ligne a changé »). Git, lui, prend à chaque commit une **photo complète (snapshot)** de l'état de tous tes fichiers.

> Pense à un film : chaque commit est une **image (photo)** du projet à un instant. L'historique, c'est la pellicule entière. Tu peux revenir sur n'importe quelle image.

Pour économiser de la place, si un fichier n'a pas changé entre deux commits, Git ne le re-stocke pas : il pointe vers la version précédente.

## Les 3 états d'un fichier (le concept central)

C'est LE schéma à comprendre. Un fichier suivi par Git vit dans **trois zones** :

```
┌──────────────────┐   git add    ┌───────────────┐   git commit   ┌──────────────┐
│ Working Directory │ ───────────▶ │  Staging Area  │ ─────────────▶ │  Repository   │
│  (Répertoire de   │              │    (Index)     │                │ (.git, histo) │
│     travail)      │ ◀─────────── │                │                │              │
└──────────────────┘   restore     └───────────────┘                └──────────────┘
```

| Zone | C'est quoi | État du fichier |
|---|---|---|
| **Working Directory** | tes fichiers réels sur le disque, où tu édites | *modifié* |
| **Staging Area (Index)** | la zone de préparation du prochain commit | *indexé (staged)* |
| **Repository (.git)** | l'historique des commits | *validé (committed)* |

Le cycle quotidien : tu **modifies** (Working Directory) → tu **sélectionnes** avec `git add` (Staging) → tu **figes** avec `git commit` (Repository). Détaillé dans [[Enregistrer des modifications (add, commit)]].

## Le dossier `.git`

Quand tu fais `git init`, Git crée un dossier caché `.git` à la racine du projet. **Tout** l'historique y est stocké. Supprimer `.git`, c'est supprimer le versionnage (mais pas tes fichiers).

## Vocabulaire de base

| Terme | Signification |
|---|---|
| **commit** | une photo (snapshot) enregistrée dans l'historique, avec un identifiant **SHA** unique |
| **HEAD** | un pointeur vers le commit/la branche **où tu es** actuellement |
| **branche** | une ligne de développement (un déplacement de pointeur) → [[Branches & merge]] |
| **remote** | un dépôt distant (ex. sur GitHub) → [[Remotes (push, pull, fetch)]] |
| **clone** | copier un dépôt distant en local |

## Points clés

- Git enregistre des **snapshots** (photos complètes), pas des diffs.
- 3 zones : **Working Directory** → (add) → **Staging Area** → (commit) → **Repository**.
- Tout l'historique vit dans le dossier `.git`.
- Git est **distribué** : chacun a l'historique complet en local.

## Liens

- [[Installer & configurer Git]]
- [[Créer un dépôt & .gitignore]] · [[Enregistrer des modifications (add, commit)]]
- [[🌿 Git (MOC)]]
