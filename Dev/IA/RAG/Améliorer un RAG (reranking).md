---
created: 23.06.2026 | 12:45
tags:
  - ia
  - llm
  - rag
  - reranking
  - avance
---
# Améliorer un RAG (reranking & co)

Un [[Construire un RAG (pas à pas)|RAG de base]] fonctionne, mais sa **qualité de récupération** est souvent perfectible. Voici les leviers classiques, du plus rentable au plus avancé.

## Le constat : la recherche vectorielle seule a des angles morts

La similarité d'embeddings capture le **sens global**, mais peut :
- rater une correspondance sur un **mot-clé exact** (un code produit, un nom propre) ;
- remonter des passages « thématiquement proches » mais **pas vraiment utiles** ;
- mal classer (le meilleur passage n'est pas toujours en tête).

## Levier 1 — La recherche hybride

Combiner **recherche vectorielle** (sens) et **recherche par mots-clés** (lexicale, ex. BM25). On récupère les résultats des deux, puis on les fusionne.

> Le meilleur des deux mondes : le vectoriel attrape les reformulations (« voiture » ≈ « automobile »), le lexical garantit les **termes exacts** (références, sigles).

## Levier 2 — Le reranking (le plus rentable)

Idée en deux temps :

1. **Récupérer large** : la base vectorielle remonte beaucoup de candidats (ex. top-**20**), vite mais grossièrement.
2. **Reclasser finement** : un <mark style="background: #ADCCFFA6;">reranker</mark> (un *cross-encoder*) évalue la pertinence **réelle** de chaque candidat vis-à-vis de la question, et on ne garde que les **meilleurs** (top-3).

```
question → base vecto. (top-20, rapide/grossier) → reranker (note chaque paire) → top-3 (précis) → prompt
```

> [!tip] Pourquoi ça marche si bien
> Le reranker compare **question + passage ensemble** (plus précis qu'une simple distance entre deux vecteurs calculés séparément). Coûteux par candidat → on ne l'applique qu'à une présélection. C'est souvent l'amélioration **la plus rentable** d'un RAG. Modèles courants : Cohere Rerank, BGE-reranker, Jina.

## Levier 3 — Réécrire la question (query rewriting)

La question de l'utilisateur n'est pas toujours optimale pour la recherche :

| Technique | Idée |
|---|---|
| **Reformulation** | un LLM réécrit la question en requête plus explicite |
| **Multi-query** | générer plusieurs variantes de la question, chercher avec chacune, fusionner |
| **Décontextualisation** | dans un chat, rendre la question autonome (« et son prix ? » → « quel est le prix du produit X ? ») |

## Levier 4 — Soigner les chunks

Souvent, le vrai problème est en amont (voir [[Préparer les documents (chunking)]]) :
- chunks trop **gros** (bruit) ou trop **petits** (contexte perdu) → ajuster la taille/l'overlap ;
- découpage qui **casse** le sens → passer en structurel/sémantique ;
- ajouter un **titre/contexte** en tête de chaque chunk pour qu'il se suffise.

## Par quoi commencer ?

```
1. Vérifier/ajuster les CHUNKS          (cause n°1 des mauvais résultats)
2. Ajouter un RERANKER                  (gain le plus net pour l'effort)
3. Recherche HYBRIDE                    (si termes exacts importants)
4. Query rewriting / multi-query        (questions floues ou conversationnelles)
```

> Mesure l'effet de chaque changement (voir [[RAG en production]]) : on optimise ce qu'on évalue, pas au feeling.

## Points clés

- La recherche vectorielle seule a des angles morts (mots-clés exacts, classement imparfait).
- **Reranking** = récupérer large (top-20) puis reclasser finement (cross-encoder) → souvent le **meilleur gain**.
- **Recherche hybride** (vectoriel + mots-clés/BM25) pour ne pas rater les termes exacts.
- **Query rewriting / multi-query** pour les questions floues ou en contexte de chat.
- Mais d'abord : **soigner les chunks** (cause n°1). Tout se **mesure**.

## Liens

- [[Construire un RAG (pas à pas)]] · [[Préparer les documents (chunking)]] · [[RAG en production]]
- [[🤖 IA (MOC)]]
