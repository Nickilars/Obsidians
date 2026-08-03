---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - parametres
  - fondamentaux
---
# Paramètres de génération (température, top-p…)

## Le rôle de ces paramètres

Au moment de [[Anatomie d'un LLM|choisir le token suivant]], le modèle a calculé une probabilité pour chaque candidat. Les <mark style="background: #ADCCFFA6;">paramètres de génération</mark> contrôlent **comment** ce choix se fait : plutôt sûr et répétitif, ou plutôt varié et créatif. Ce sont les boutons que tu règles à chaque appel.

## Température — le bouton « créativité »

La <mark style="background: #FF5582A6;">température</mark> ajuste à quel point le modèle ose s'écarter du token le plus probable.

| Température | Effet | Quand l'utiliser |
|---|---|---|
| **basse** (0 – 0.3) | déterministe, factuel, répétitif | extraction, code, classification, réponses factuelles |
| **moyenne** (0.5 – 0.8) | équilibré | usage conversationnel général |
| **haute** (1.0 – 1.5) | créatif, varié, imprévisible | brainstorming, écriture créative |

> Image : la température règle la « prise de risque ». À **0**, le modèle prend presque toujours le mot le plus probable (réponses stables et reproductibles). Plus elle monte, plus il pioche dans des mots moins probables (varié… mais plus de risque d'incohérence).

```python
# pseudo-paramètres communs à la plupart des APIs/outils
{
  "temperature": 0.2,     # factuel
  "max_tokens": 500,
}
```

## top-p (nucleus sampling) — limiter le vivier de mots

`top-p` ne garde que les tokens les plus probables dont la somme des probabilités atteint `p`, et choisit parmi eux.

- `top_p = 1.0` : tous les tokens sont candidats.
- `top_p = 0.9` : on ne considère que le « noyau » des candidats les plus probables (90 %), écartant la longue traîne improbable.

> [!tip] Température OU top-p, pas les deux à fond
> Les deux contrôlent l'aléa. La pratique courante : **régler la température**, et laisser `top_p` à 0.9–1.0 (ou l'inverse). Jouer agressivement sur les deux en même temps rend le comportement difficile à prévoir.

## top-k — une autre façon de restreindre

`top-k` ne garde que les **k** tokens les plus probables (ex. `top_k = 40`). Même idée que top-p, mais en nombre fixe plutôt qu'en probabilité cumulée. Souvent disponible sur les modèles locaux (Ollama, llama.cpp).

## Les autres paramètres courants

| Paramètre | Rôle |
|---|---|
| `max_tokens` | limite la **longueur** de la réponse (sécurité coût/temps) |
| `stop` | séquence(s) qui **arrêtent** la génération si rencontrées |
| `seed` | fixe l'aléa pour des sorties **reproductibles** (à température > 0) |
| `frequency_penalty` | pénalise les tokens déjà fréquents → réduit les **répétitions** |
| `presence_penalty` | pousse à introduire de **nouveaux** sujets |

## Réglages types selon la tâche

| Tâche | Réglage conseillé |
|---|---|
| Extraction / classification / code | `temperature` ≈ 0–0.2 |
| Assistant conversationnel | `temperature` ≈ 0.5–0.7 |
| Brainstorming / création | `temperature` ≈ 0.9–1.2 |
| Sortie reproductible (tests) | `temperature` = 0 (+ `seed`) |

## Points clés

- Ces paramètres règlent **comment** le token suivant est choisi (sûr ↔ créatif).
- **Température** : basse = factuel/stable, haute = créatif/varié.
- **top-p / top-k** : restreignent le vivier de candidats (par probabilité cumulée / par nombre).
- Régler **la température OU top-p**, pas les deux agressivement.
- `max_tokens` (longueur), `stop` (arrêt), `seed` (reproductibilité), pénalités (anti-répétition).

## Liens

- [[Anatomie d'un LLM]] · [[Le prompt engineering (bases)]]
- [[🤖 IA (MOC)]]
