---
created: 22.06.2026 | 13:52
tags:
  - claude-code
  - prompting
  - outils
---
# Claude Code — Prompting & workflow réel

## Le principe : être un bon « chef de projet »

Claude Code est puissant, mais c'est **toi qui diriges**. La qualité du résultat dépend surtout de la clarté de tes instructions et de la **boucle de validation** que tu mets en place.

> Règle d'or : un prompt vague donne un résultat vague. Sois **spécifique** sur le quoi, le où et le critère de réussite.

## Anatomie d'un bon prompt

| Faible | Solide |
|---|---|
| « corrige le bug » | « le formulaire de login ne valide pas les emails ; reproduis avec `test_login.py`, corrige, et fais passer le test » |
| « améliore le code » | « refactore `api/users.py` pour extraire la pagination dans une fonction réutilisable, sans changer le comportement » |

Inclure :
- **Le contexte** : quel fichier, quel comportement attendu.
- **Le critère de réussite** : « les tests passent », « la page s'affiche sans erreur ».
- **Les contraintes** : « ne touche pas à la base de données », « garde le style existant ».

## Le workflow recommandé : explorer → planifier → coder → vérifier

1. **Explorer** : demande d'abord à Claude de *comprendre* avant d'agir (« lis `auth/` et explique-moi comment marche la connexion »).
2. **Planifier** : pour une tâche non triviale, demande un **plan** avant le code (voir [[Mode plan, diffs & validations]]). Tu valides la stratégie avant qu'une ligne soit écrite.
3. **Coder** : Claude implémente ; tu relis les **diffs** au fur et à mesure.
4. **Vérifier** : fais-lui lancer les tests / le lint. Ne considère « fini » que sur preuve (tests verts).

> [!tip] Faire planifier d'abord = moins de retours en arrière
> Pour tout ce qui dépasse une petite correction, demande un plan. Corriger un plan coûte quelques phrases ; corriger du code déjà écrit coûte bien plus.

## Donner du contexte efficacement

- **Référencer des fichiers** : mentionne les chemins (`src/auth/login.py`) — Claude les ouvre.
- **Coller des erreurs** : copie le message d'erreur complet, la stack trace.
- **Images** : tu peux fournir une capture (maquette, bug visuel).
- **`CLAUDE.md`** : les conventions durables vont là, pas dans chaque prompt → [[Configurer CLAUDE.md]].

## Itérer plutôt que tout demander d'un coup

Découpe les grosses tâches. Une demande = un objectif clair. Tu gardes le contrôle, et le contexte reste net. Utilise `/clear` entre deux tâches sans rapport pour repartir propre.

## Erreurs courantes & recadrage

| Symptôme | Recadrage |
|---|---|
| Claude part dans la mauvaise direction | l'interrompre (`Échap`) et préciser l'objectif |
| Il modifie trop de choses | « limite-toi à `fichier.py`, ne touche pas au reste » |
| Il invente une API/fonction | « vérifie dans le code que cette fonction existe avant de l'utiliser » |
| Réponses trop longues | « réponds en 3 phrases » / « montre juste le diff » |
| Contexte pollué | `/clear` et reformuler |

## Points clés

- **Toi** diriges : prompts spécifiques (contexte + critère de réussite + contraintes).
- Workflow : **explorer → planifier → coder → vérifier**.
- Faire **planifier** avant de coder pour les tâches non triviales.
- Donner le contexte par chemins de fichiers, erreurs collées, `CLAUDE.md`.
- Itérer par petites tâches ; `/clear` entre sujets ; interrompre et recadrer au besoin.

## Liens

- [[Installation & prise en main]] · [[Mode plan, diffs & validations]] · [[Configurer CLAUDE.md]]
- [[⚡ Claude Code (MOC)]]
