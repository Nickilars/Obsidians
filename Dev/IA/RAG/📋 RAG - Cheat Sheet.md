---
created: 23.06.2026 | 12:45
tags:
  - ia
  - llm
  - rag
  - cheatsheet
---
# 📋 RAG — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🤖 IA (MOC)]].

## Le principe → [[Introduction au RAG]]

```
RAG = retrouver les bons passages dans TES sources + les injecter dans le prompt

INDEXATION (1×)  : docs → chunks → embeddings → base vectorielle
INTERROGATION    : question → embedding → top-k → prompt(contexte+question) → LLM
Pour des FAITS -> RAG (pas fine-tuning, qui change le style)
```

## Chunking → [[Préparer les documents (chunking)]]

```
0. charger + nettoyer (Trafilatura web · pypdf PDF)
stratégies : taille fixe → +overlap (bon défaut) → structurel → sémantique
défaut : ~500-1000 tokens, ~10-15% overlap
métadonnées par chunk : source, page, section  (-> filtrage + citation)
```
```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=120).split_text(txt)
```

## Bases vectorielles → [[Bases de données vectorielles]]

```
recherche par similarité (top-k) via index ANN (HNSW) + filtrage métadonnées
FAISS  -> lib en mémoire (proto)      Chroma  -> embarquée (proto/local)
Qdrant -> serveur (prod)              pgvector-> dans PostgreSQL
⚠️ même modèle d'embedding pour indexer ET interroger
```
```python
import chromadb
col = chromadb.PersistentClient(path="./db").get_or_create_collection("docs")
col.add(ids=[...], documents=[...], metadatas=[...])
col.query(query_texts=["question"], n_results=4, where={"source":"a.pdf"})
```
```sql
-- pgvector
SELECT texte FROM chunks ORDER BY embedding <=> '[...]' LIMIT 3;
```

## RAG minimal → [[Construire un RAG (pas à pas)]]

```python
passages = col.query(query_texts=[q], n_results=4)["documents"][0]
contexte = "\n\n---\n\n".join(passages)
prompt = f"""Réponds en utilisant UNIQUEMENT le contexte. Sinon "Je ne sais pas".
Contexte:\n{contexte}\nQuestion: {q}"""
completion(model="ollama/llama3.2", messages=[{"role":"user","content":prompt}], temperature=0)
# conserver les métadonnées -> citer les sources
```

## Améliorer → [[Améliorer un RAG (reranking)]]

```
1. soigner les CHUNKS (cause n°1)
2. RERANKING : récupérer large (top-20) → reclasser (cross-encoder) → top-3  ⭐ meilleur gain
3. recherche HYBRIDE (vectoriel + mots-clés/BM25)  -> termes exacts
4. query rewriting / multi-query  -> questions floues / chat
```

## Production → [[RAG en production]]

```
évaluer 2 maillons : récupération (rappel/précision@k) + génération (fidélité)
diagnostic : regarder les PASSAGES récupérés avant d'accuser le LLM
outils : RAGAS · DeepEval · jeu de Q/R maison
coût : cache · top-k raisonnable · modèle plus petit (contexte fourni)
ré-indexer si docs OU modèle d'embedding changent
tracer : question + chunks + prompt + réponse (observabilité)
```
