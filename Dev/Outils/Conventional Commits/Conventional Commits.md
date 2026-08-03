---
created: 22.06.2026 | 13:52
tags:
  - git
  - conventional-commits
  - outils
---
# Conventional Commits

## À quoi ça sert

Les <mark style="background: #ADCCFFA6;">Conventional Commits</mark> sont une **convention de rédaction** des messages de commit. Au lieu de messages libres (« modif », « fix bug »), on suit un format normalisé qui rend l'historique lisible **et** exploitable par des outils (génération de changelog, calcul automatique de version).

## Le format

```
<type>(<portée optionnelle>): <description>

[corps optionnel]

[pied optionnel]
```

Exemples :

```
feat: ajout du formulaire de contact
fix(auth): corrige la validation du mot de passe
docs: met à jour le README
refactor(api): extrait la logique de pagination
```

- <mark style="background: #FF5582A6;">type</mark> : la **nature** du changement (voir tableau).
- <mark style="background: #ADCCFFA6;">portée</mark> (optionnelle) : la **zone** touchée, entre parenthèses (`auth`, `api`, `ui`).
- <mark style="background: #BBFABBA6;">description</mark> : courte, à l'**impératif présent** (« ajoute », pas « ajouté »).

## Les types principaux

| Type | Pour | Impact version (SemVer) |
|---|---|---|
| `feat` | nouvelle fonctionnalité | +MINEUR (`1.2.0` → `1.3.0`) |
| `fix` | correction de bug | +CORRECTIF (`1.2.3` → `1.2.4`) |
| `docs` | documentation seule | — |
| `style` | formatage (pas de logique) | — |
| `refactor` | refonte sans changer le comportement | — |
| `perf` | amélioration de performance | — |
| `test` | ajout/correction de tests | — |
| `build` | système de build, dépendances | — |
| `ci` | configuration de CI/CD | — |
| `chore` | tâches diverses (maintenance) | — |

## Les changements cassants (BREAKING CHANGE)

Un changement **incompatible** avec l'existant se signale de deux façons (cumulables) :

```
feat!: passe l'API d'authentification en OAuth2

BREAKING CHANGE: l'ancien endpoint /login est supprimé.
```

- Un `!` après le type/la portée.
- Une mention `BREAKING CHANGE:` dans le pied.

→ déclenche un incrément **MAJEUR** (`1.x.x` → `2.0.0`). Voir [[Tags & versions]].

## Pourquoi l'adopter

- **Historique lisible** : on comprend chaque commit d'un coup d'œil.
- **Changelog automatique** : des outils (`semantic-release`, `git-cliff`, `commitizen`) génèrent les notes de version.
- **Versionnage automatique** : la prochaine version SemVer se calcule à partir des types.
- **Filtrage facile** : retrouver tous les `feat:` ou `fix:` d'une release.

> [!tip] Outils pour t'aider
> - **commitizen** (`cz commit`) : un assistant interactif qui construit le message.
> - **commitlint** + **husky** : un hook Git qui **refuse** un commit mal formaté.

## Bonnes pratiques

- Description ≤ ~50 caractères, à l'impératif, sans point final.
- Le **corps** explique le *pourquoi*, pas le *comment*.
- Un commit = **un seul** changement logique (pas de « fix + feat » mélangés).
- Référencer l'issue dans le pied : `Closes #42`.

## Points clés

- Format : `type(portée): description`, description à l'impératif.
- Types clés : `feat` (fonctionnalité), `fix` (bug), `docs`, `refactor`, `chore`…
- `feat` → version MINEURE, `fix` → CORRECTIF, `BREAKING CHANGE`/`!` → MAJEURE.
- Permet changelog et versionnage **automatiques**.
- Outils : commitizen (aide), commitlint (vérifie).

## Liens

- [[Enregistrer des modifications (add, commit)]] · [[Tags & versions]] · [[Pull requests & code review]]
- [[⚙️ Outils (MOC)]]
