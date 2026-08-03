---
created: 22.06.2026 | 13:52
tags:
  - git
  - collaboration
  - tags
  - versions
---
# Tags & versions

## À quoi sert un tag

Un <mark style="background: #ADCCFFA6;">tag</mark> est une **étiquette permanente** posée sur un commit précis. On s'en sert pour marquer les **versions** publiées : `v1.0.0`, `v2.3.1`…

Différence avec une branche : une branche **avance** au fil des commits ; un tag **reste fixé** sur son commit pour toujours. C'est un repère stable.

## Deux types de tags

| Type | Commande | Contenu |
|---|---|---|
| **léger** (lightweight) | `git tag v1.0.0` | juste un pointeur sur le commit |
| **annoté** (annotated) ⭐ | `git tag -a v1.0.0 -m "..."` | + auteur, date, message (recommandé pour les releases) |

```bash
git tag v1.0.0                                  # tag léger
git tag -a v1.0.0 -m "Première version stable"  # tag annoté (préféré)
git tag -a v1.0.0 3f7a2b1 -m "..."              # taguer un commit ANCIEN
```

## Lister, voir, supprimer

```bash
git tag                       # lister tous les tags
git tag -l "v1.*"             # filtrer par motif
git show v1.0.0               # détails du tag et du commit
git tag -d v1.0.0             # supprimer un tag local
```

## Pousser les tags (important !)

> [!warning] Les tags ne sont PAS poussés automatiquement
> `git push` n'envoie **pas** les tags. Il faut le faire explicitement :

```bash
git push origin v1.0.0        # pousser un tag précis
git push origin --tags        # pousser tous les tags
git push origin --delete v1.0.0   # supprimer un tag distant
```

## Le versionnage sémantique (SemVer)

La convention de nommage des versions la plus répandue : `MAJEUR.MINEUR.CORRECTIF`

| Partie | On l'incrémente quand… | Exemple |
|---|---|---|
| **MAJEUR** | changement **incompatible** (casse l'existant) | `1.x.x → 2.0.0` |
| **MINEUR** | nouvelle fonctionnalité **compatible** | `1.2.x → 1.3.0` |
| **CORRECTIF** | correction de bug compatible | `1.2.3 → 1.2.4` |

Exemple : passer de `1.4.2` à `1.5.0` = on a ajouté une fonctionnalité sans rien casser.

> [!tip] Lien avec Conventional Commits
> Les [[Conventional Commits]] permettent de **calculer automatiquement** la prochaine version : `fix:` → +CORRECTIF, `feat:` → +MINEUR, `BREAKING CHANGE` → +MAJEUR. Des outils génèrent alors tag + changelog tout seuls.

## Créer une release sur GitHub

Sur GitHub/GitLab, on associe un tag à une **release** : notes de version, binaires téléchargeables, changelog. Souvent automatisé par la CI au push d'un tag `v*`.

## Points clés

- Tag = étiquette **fixe** sur un commit ; sert à marquer les versions.
- Préférer les tags **annotés** (`-a -m`) pour les releases.
- `git push` n'envoie pas les tags → `git push origin --tags`.
- **SemVer** : `MAJEUR.MINEUR.CORRECTIF` (incompatible / fonctionnalité / bugfix).
- Conventional Commits → versionnage et changelog automatiques.

## Liens

- [[Workflows Git (Git Flow…)]] · [[Conventional Commits]]
- [[Consulter l'historique (log, diff)]]
- [[🌿 Git (MOC)]]
