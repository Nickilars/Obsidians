---
created: 23.06.2026 | 12:45
tags:
  - ia
  - llm
  - rag
  - production
---
# RAG en production

Passer d'un [[Construire un RAG (pas à pas)|RAG qui marche sur ta machine]] à un RAG **fiable, mesuré et maintenable**.

## Évaluer : la priorité n°1

On n'améliore pas ce qu'on ne mesure pas. Un RAG s'évalue sur **deux maillons** distincts :

| Maillon | Question | Métriques |
|---|---|---|
| **Récupération** | a-t-on remonté les **bons** passages ? | rappel@k, précision@k, MRR |
| **Génération** | la réponse est-elle **fidèle** au contexte ? | fidélité (*faithfulness*), pertinence |

> [!tip] Diagnostiquer où ça casse
> Mauvaise réponse mais **bons** passages récupérés → problème de **génération** (prompt, modèle). Mauvaise réponse et **mauvais** passages → problème de **récupération** (chunks, embeddings, [[Améliorer un RAG (reranking)|reranking]]). Toujours regarder **ce qui a été récupéré** avant de blâmer le LLM.

Outils d'évaluation : **RAGAS**, **DeepEval**, ou un **jeu de questions/réponses de référence** maison (le plus fiable pour ton domaine).

## Le contrôle des hallucinations

Même avec du contexte, le LLM peut déborder. Garde-fous :
- prompt strict : « **uniquement** à partir du contexte », « sinon dis *je ne sais pas* » (voir [[Prompt engineering avancé]]) ;
- **citer les sources** → l'utilisateur vérifie ;
- détecter les réponses **non soutenues** par le contexte (vérification de fidélité).

## Performance & coût

| Levier | Effet |
|---|---|
| **Cache** | mettre en cache embeddings et réponses fréquentes → moins d'appels, moins cher |
| **Top-k raisonnable** | trop de passages = prompt long, coûteux, et bruit ; ajuster k |
| **Taille du modèle** | un petit modèle suffit souvent **parce que** le contexte est fourni |
| **Embeddings par lot** | indexer en *batch* plutôt qu'un par un |

> Un bon RAG permet souvent d'utiliser un **modèle plus petit/moins cher** : puisqu'on lui donne la réponse dans le contexte, il n'a pas besoin de « tout savoir ».

## Maintenir l'index à jour

Les documents évoluent. Prévoir :
- une **ré-indexation** (totale ou incrémentale) quand les sources changent ;
- la **suppression** des chunks de documents retirés ;
- ⚠️ si tu changes de **modèle d'embedding**, il faut **tout ré-indexer** (vecteurs incomparables — voir [[Embeddings avec LiteLLM]]).

## Observabilité

Tracer chaque requête pour pouvoir déboguer et améliorer (relie à [[Logging (tracer son application)|logging]] et au [[Router & Proxy LiteLLM|proxy LiteLLM]]) :
- la **question**, les **chunks récupérés** (+ scores), le **prompt final**, la **réponse** ;
- latence, tokens, coût ;
- les retours utilisateurs (👍/👎) pour repérer les cas qui échouent.

## Les pièges fréquents

| Piège | Remède |
|---|---|
| Chunks mal découpés | revoir le [[Préparer les documents (chunking)|chunking]] (cause n°1) |
| On blâme le LLM sans regarder la récup. | **logguer les passages récupérés** |
| Index jamais mis à jour | pipeline de ré-indexation |
| Pas d'évaluation | jeu de Q/R de référence + RAGAS/DeepEval |
| Contexte trop long | réduire k, [[Améliorer un RAG (reranking)|reranker]] |

## Points clés

- **Évaluer séparément** récupération (a-t-on les bons passages ?) et génération (réponse fidèle ?).
- Diagnostic : regarder **les passages récupérés** avant d'accuser le LLM.
- Garde-fous d'hallucination : prompt strict + **citations** + vérif. de fidélité.
- Optimiser coût : **cache**, top-k raisonnable, modèle plus petit (le contexte compense).
- **Ré-indexer** quand les docs ou le modèle d'embedding changent ; **tracer** tout (observabilité).

## Liens

- [[Construire un RAG (pas à pas)]] · [[Améliorer un RAG (reranking)]] · [[Préparer les documents (chunking)]]
- [[Logging (tracer son application)]] · [[Router & Proxy LiteLLM]] · [[Prompt engineering avancé]]
- [[🤖 IA (MOC)]]
