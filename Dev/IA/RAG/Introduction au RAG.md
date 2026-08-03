---
created: 23.06.2026 | 12:45
tags:
  - ia
  - llm
  - rag
  - introduction
---
# Introduction au RAG

## Le problème que ça résout

Un LLM ne connaît que ce qu'il a vu à l'entraînement. Il ne sait **rien** de :
- tes **documents privés** (contrats, wiki interne, procédures) ;
- l'**actualité** postérieure à son entraînement ;
- des faits précis qu'il risque d'**[[Découvrir l'IA générative|halluciner]]**.

Le <mark style="background: #ADCCFFA6;">RAG</mark> (*Retrieval-Augmented Generation*, « génération augmentée par la récupération ») répond à ça : on **retrouve** les passages pertinents dans **tes** sources, et on les **injecte dans le prompt** pour que le LLM réponde **à partir d'eux**.

> Image : au lieu de demander à quelqu'un de répondre de mémoire, on lui glisse d'abord **les bonnes pages ouvertes sous les yeux**. Il répond alors en s'appuyant sur des sources réelles — et peut les **citer**.

## RAG vs les alternatives

| Approche | Idée | Quand |
|---|---|---|
| **Prompt seul** | tout mettre dans le prompt | corpus minuscule |
| **RAG** | retrouver + injecter les passages utiles | **connaissances privées/volumineuses/changeantes** |
| **Fine-tuning** | ré-entraîner le modèle | changer le *style/comportement*, pas pour des faits qui changent |

> Réflexe : pour faire **connaître des faits** à un LLM (surtout s'ils changent), c'est **RAG**, pas fine-tuning. Le fine-tuning sert plutôt à changer la *forme* des réponses.

## Les deux temps du RAG

Le RAG se découpe en **deux pipelines** distincts.

### 1. Indexation (une fois, en amont)

```
Documents → découpage en morceaux (chunking) → embedding de chaque morceau → stockage dans une base vectorielle
```

→ voir [[Préparer les documents (chunking)]] et [[Bases de données vectorielles]].

### 2. Interrogation (à chaque question)

```
Question → embedding → recherche des morceaux les plus proches → on les injecte dans le prompt → le LLM répond
```

```
┌─────────── INDEXATION (1×) ───────────┐   ┌────────── INTERROGATION (à chaque question) ──────────┐
docs → chunks → embeddings → base vecto.     question → embedding → top-k chunks → prompt+contexte → LLM → réponse
```

## Le prompt RAG type

On donne au LLM **le contexte récupéré** + une consigne stricte (principe vu en [[Prompt engineering avancé]]) :

```text
Réponds à la question en utilisant UNIQUEMENT le contexte ci-dessous.
Si la réponse n'y figure pas, dis "Je ne sais pas".

Contexte :
{passages récupérés}

Question : {question de l'utilisateur}
```

> [!tip] Le RAG réduit (mais n'élimine pas) les hallucinations
> En ancrant la réponse dans des sources et en autorisant « je ne sais pas », on limite fortement l'invention. Mais la qualité dépend **entièrement** de la qualité de la récupération : si on injecte les mauvais passages, le LLM répondra à côté (« garbage in, garbage out »).

## Le vocabulaire du RAG

| Terme | Sens |
|---|---|
| **Chunk** | un morceau de document → [[Préparer les documents (chunking)]] |
| **Embedding** | vecteur de sens d'un chunk → [[Embeddings avec LiteLLM]] |
| **Base vectorielle** | stocke les vecteurs et cherche les plus proches → [[Bases de données vectorielles]] |
| **Top-k** | les k passages les plus pertinents récupérés |
| **Contexte** | les passages injectés dans le prompt |
| **Reranking** | reclasser les passages récupérés → [[Améliorer un RAG (reranking)]] |

## Points clés

- RAG = **retrouver** des passages dans **tes** sources + les **injecter** dans le prompt.
- Résout : connaissances privées, récentes, et **hallucinations**.
- Pour des **faits** → RAG (pas fine-tuning, qui change le *style*).
- Deux pipelines : **indexation** (chunk → embedding → base) et **interrogation** (question → recherche → prompt → LLM).
- Qualité du RAG = qualité de la **récupération** (garbage in, garbage out).

## Liens

- [[Préparer les documents (chunking)]] · [[Bases de données vectorielles]] · [[Construire un RAG (pas à pas)]]
- [[Embeddings avec LiteLLM]] · [[Prompt engineering avancé]] · [[Découvrir l'IA générative]]
- [[🤖 IA (MOC)]]
