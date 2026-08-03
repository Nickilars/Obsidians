---
created: 22.06.2026 | 13:52
tags:
  - claude-code
  - workflow
  - outils
---
# Mode plan, diffs & validations

## L'idée : garder le contrôle

Claude Code ne modifie jamais ton code « dans ton dos ». Il te montre ce qu'il veut faire (un **diff**) et, pour les actions sensibles, te **demande validation**. Le **mode plan** pousse cette logique plus loin : réfléchir avant d'agir.

## Le mode plan

Le <mark style="background: #ADCCFFA6;">mode plan</mark> demande à Claude d'**explorer et concevoir** une solution **sans rien modifier**. Il te présente un plan ; tu l'approuves (ou l'ajustes) avant qu'une seule ligne soit écrite.

Activer :
- Raccourci `Shift+Tab` pour basculer en mode plan, ou
- Demander explicitement : « passe en mode plan » / « fais-moi d'abord un plan, ne modifie rien ».

```
[Mode plan]
> Implémente l'authentification par token JWT

Claude explore le code, puis propose :
1. Ajouter `auth/jwt.py` (génération/validation)
2. Modifier `api/login.py` pour émettre un token
3. Ajouter un middleware de vérification
4. Tests dans `tests/test_auth.py`

-> tu valides / corriges AVANT toute écriture
```

> [!tip] Quand l'utiliser
> Pour toute tâche **non triviale** ou **risquée**. Corriger un plan coûte une phrase ; corriger 200 lignes déjà écrites coûte bien plus. Voir aussi [[Prompting & workflow réel]].

## Lire les diffs

Avant chaque modification de fichier, Claude affiche un **diff** (comme [[Consulter l'historique (log, diff)|git diff]]) : lignes `+` ajoutées, `-` supprimées. **Lis-les** : c'est ton point de contrôle qualité.

## Les permissions

Claude demande l'autorisation pour les actions à effet réel :
- modifier / créer des fichiers,
- exécuter des commandes shell,
- opérations Git, appels réseau…

Réponses possibles : **autoriser une fois**, **toujours autoriser** ce type d'action, ou **refuser** (Claude s'adapte).

| Mode de permission | Comportement |
|---|---|
| par défaut | demande pour chaque action sensible |
| accepter les éditions | applique les modifs de fichiers sans redemander |
| plan | lecture seule, aucune modification |

> [!warning] « Toujours autoriser » : à utiliser avec discernement
> Pratique pour des commandes anodines (lancer les tests). À éviter pour des actions destructrices (`rm`, `git push --force`). En cas de doute, valide au cas par cas.

## La boucle de travail saine

```
Demander un PLAN  →  valider/ajuster  →  laisser coder  →  lire les DIFFS
        ▲                                                        │
        └──────────  faire vérifier (tests/lint)  ◀──────────────┘
```

## Points clés

- **Mode plan** (`Shift+Tab`) : concevoir **sans modifier**, valider avant de coder.
- Claude montre un **diff** avant chaque modif → relis-le.
- **Permissions** demandées pour les actions à effet réel ; « toujours autoriser » avec prudence.
- Boucle saine : plan → valider → coder → lire diffs → vérifier.

## Liens

- [[Prompting & workflow réel]] · [[Settings, rules, skills & hooks]]
- [[Consulter l'historique (log, diff)]]
- [[⚡ Claude Code (MOC)]]
