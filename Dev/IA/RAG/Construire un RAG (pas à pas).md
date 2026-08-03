---
created: 23.06.2026 | 12:45
tags:
  - ia
  - llm
  - rag
  - pratique
---
# Construire un RAG (pas à pas)

On assemble ici les briques vues précédemment en un RAG **complet et minimal**. Deux pipelines : **indexer** (une fois) puis **interroger** (à chaque question).

## Pipeline 1 — Indexation (une fois)

```python
from litellm import embedding
import chromadb

# 1. Charger + découper (voir [[Préparer les documents (chunking)]])
from langchain_text_splitters import RecursiveCharacterTextSplitter
texte = open("doc.txt", encoding="utf-8").read()
chunks = RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=120).split_text(texte)

# 2. Stocker dans une base vectorielle (Chroma calcule l'embedding ici)
client = chromadb.PersistentClient(path="./rag_db")
col = client.get_or_create_collection("docs")
col.add(
    ids=[f"c{i}" for i in range(len(chunks))],
    documents=chunks,
    metadatas=[{"source": "doc.txt", "chunk": i} for i in range(len(chunks))],
)
```

> Cette étape ne se refait que quand les documents **changent**. Voir [[Bases de données vectorielles]].

## Pipeline 2 — Interrogation (à chaque question)

```python
from litellm import completion

def repondre(question: str) -> str:
    # 1. Retrouver les passages pertinents (top-k)
    res = col.query(query_texts=[question], n_results=4)
    passages = res["documents"][0]

    # 2. Construire le contexte
    contexte = "\n\n---\n\n".join(passages)

    # 3. Prompt RAG : répondre UNIQUEMENT à partir du contexte
    prompt = f"""Réponds à la question en utilisant uniquement le contexte ci-dessous.
Si la réponse n'y figure pas, réponds "Je ne sais pas".

Contexte :
{contexte}

Question : {question}"""

    # 4. Générer (voir [[Appeler des LLM avec LiteLLM (bases)]])
    r = completion(
        model="ollama/llama3.2",                 # local, ou un modèle distant
        messages=[{"role": "user", "content": prompt}],
        temperature=0,                            # factuel : [[Paramètres de génération (température, top-p)]]
    )
    return r.choices[0].message.content

print(repondre("Quelle est la durée du préavis ?"))
```

## Le schéma mental

```
INDEXATION (1×)   doc → chunks → embeddings → base vectorielle
INTERROGATION     question → top-k chunks → prompt(contexte+question) → LLM → réponse
```

## Citer les sources

Comme on a gardé les [[Préparer les documents (chunking)|métadonnées]], on peut indiquer **d'où** vient la réponse — essentiel pour la confiance :

```python
res = col.query(query_texts=[question], n_results=4)
for doc, meta in zip(res["documents"][0], res["metadatas"][0]):
    print(f"[{meta['source']} #chunk {meta['chunk']}]")
```

> [!tip] Faire citer le LLM
> Ajoute au prompt : *« Cite la source ([source #chunk]) après chaque affirmation. »* On obtient des réponses **traçables**, ce qui rassure et permet de vérifier.

## Frameworks vs « à la main »

Ce RAG minimal est volontairement **sans gros framework**, pour comprendre les rouages. En pratique, **LangChain** et **LlamaIndex** fournissent ces briques clés en main (loaders, splitters, retrievers, chaînes). Bon à savoir, mais comprendre le pipeline manuel reste essentiel pour déboguer.

## Points clés

- RAG = **2 pipelines** : indexation (chunk → embedding → base) puis interrogation (recherche → prompt → LLM).
- Prompt RAG : « réponds **uniquement** à partir du contexte », `temperature=0`.
- Conserver les **métadonnées** → **citer les sources** (traçabilité).
- LangChain / LlamaIndex industrialisent, mais comprendre le pipeline manuel aide à déboguer.

## Liens

- [[Introduction au RAG]] · [[Préparer les documents (chunking)]] · [[Bases de données vectorielles]] · [[Embeddings avec LiteLLM]]
- [[Améliorer un RAG (reranking)]] · [[RAG en production]]
- [[🤖 IA (MOC)]]
