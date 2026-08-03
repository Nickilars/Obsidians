---
created: 23.06.2026 | 12:45
tags:
  - ia
  - llm
  - rag
  - base-vectorielle
---
# Bases de données vectorielles

## À quoi ça sert

Une fois tes [[Préparer les documents (chunking)|chunks]] transformés en [[Embeddings avec LiteLLM|embeddings]], il faut les **stocker** et surtout retrouver **vite** les plus proches d'une question. C'est le rôle d'une <mark style="background: #ADCCFFA6;">base de données vectorielle</mark> : stocker des vecteurs + faire de la **recherche par similarité** à grande échelle.

> Une base SQL classique cherche des **valeurs exactes** (`WHERE nom = 'Alice'`). Une base vectorielle cherche les vecteurs **les plus proches** d'un vecteur donné — c'est-à-dire les textes au **sens le plus proche**.

## La recherche des k plus proches (k-NN / ANN)

La question type : « parmi des millions de vecteurs, donne-moi les **k** plus proches de celui-ci ». Calculer la distance avec **tous** serait trop lent à grande échelle ; les bases vectorielles utilisent un **index ANN** (*Approximate Nearest Neighbors*, ex. HNSW) qui trouve les voisins **quasi exacts** très rapidement.

```
question → embedding → [index ANN] → top-k chunks les plus similaires (+ leurs métadonnées)
```

## Le filtrage par métadonnées

Atout clé : combiner similarité **et** filtres sur les [[Préparer les documents (chunking)|métadonnées]].

> Ex. « les passages les plus proches **parmi les documents RH de 2026** ». La base filtre sur les métadonnées **puis** classe par similarité. Indispensable en vrai.

## Comparatif des solutions courantes

| Solution | Type | Idéal pour |
|---|---|---|
| **FAISS** | bibliothèque (en mémoire, Meta) | prototypage, recherche locale ultra-rapide, pas de serveur |
| **Chroma** | base embarquée (Python) | démarrer vite, petits/moyens projets locaux |
| **Qdrant** | serveur dédié (Rust) | production, filtrage avancé, scalable |
| **pgvector** | extension **PostgreSQL** | tu as **déjà** du Postgres → vecteurs + SQL au même endroit |

> [!tip] Lequel choisir ?
> - **Prototyper / apprendre** : **Chroma** (embarqué, zéro install serveur) ou **FAISS** (juste une lib).
> - **Production** : **Qdrant** (dédié, performant) ou **pgvector** si ta stack est déjà sur PostgreSQL.

## FAISS (le plus simple pour comprendre)

```python
import faiss, numpy as np

dim = 1536                              # dimension des embeddings
index = faiss.IndexFlatIP(dim)          # IP = produit scalaire (≈ cosinus si normalisé)
index.add(np.array(vecteurs_chunks))    # indexer tous les chunks

D, I = index.search(np.array([vecteur_question]), k=3)   # top-3
# I = indices des chunks les plus proches, D = scores
```

## Chroma (embarqué, gère l'embedding pour toi)

```python
import chromadb
client = chromadb.PersistentClient(path="./ma_base")
collection = client.get_or_create_collection("docs")

# Indexer (Chroma calcule l'embedding si configuré)
collection.add(ids=["1","2"], documents=["texte A","texte B"],
               metadatas=[{"source":"a.pdf"},{"source":"b.pdf"}])

# Interroger
res = collection.query(query_texts=["ma question"], n_results=3,
                       where={"source": "a.pdf"})    # filtrage métadonnées
```

## pgvector (vecteurs dans PostgreSQL)

Le pont avec ta section [[🗄️ SQL (MOC)|SQL]] : une extension qui ajoute un type `vector` à Postgres.

```sql
CREATE EXTENSION vector;
CREATE TABLE chunks (id bigserial PRIMARY KEY, texte text, embedding vector(1536));

-- recherche des 3 plus proches (<=> = distance cosinus)
SELECT texte FROM chunks ORDER BY embedding <=> '[...]' LIMIT 3;
```

> Avantage : tes vecteurs vivent dans la **même base** que tes données métier → filtres SQL + similarité, un seul système à gérer.

## Points clés

- Base vectorielle = stocker des embeddings + **recherche par similarité** (top-k).
- Index **ANN** (ex. HNSW) → voisins quasi exacts, très rapide à grande échelle.
- **Filtrage par métadonnées** + similarité = indispensable en pratique.
- Choix : **FAISS/Chroma** (proto/local), **Qdrant** (prod), **pgvector** (déjà sur Postgres).
- **Même modèle d'embedding** pour indexer et interroger (sinon vecteurs incomparables).

## Liens

- [[Embeddings avec LiteLLM]] · [[Préparer les documents (chunking)]] · [[Construire un RAG (pas à pas)]]
- [[🗄️ SQL (MOC)]] (pgvector) · [[Bases de données (SQLAlchemy)]]
- [[🤖 IA (MOC)]]
