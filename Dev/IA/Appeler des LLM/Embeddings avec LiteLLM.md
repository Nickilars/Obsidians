---
created: 23.06.2026 | 12:15
tags:
  - ia
  - llm
  - embeddings
  - litellm
---
# Embeddings avec LiteLLM

## Qu'est-ce qu'un embedding ?

Un <mark style="background: #ADCCFFA6;">embedding</mark> transforme un texte en un **vecteur** : une liste de nombres (souvent des centaines) qui capture son **sens**. Des textes au sens proche donnent des vecteurs proches dans l'espace.

> Image : on place chaque texte comme un **point dans un espace** à N dimensions. « chien » et « chat » sont voisins ; « chien » et « tracteur » sont loin. On peut alors **mesurer la proximité de sens** entre deux textes — chose impossible avec une simple comparaison de mots.

> [!info] Embedding ≠ LLM
> Un **LLM** génère du texte ; un **modèle d'embedding** produit un vecteur. Ce sont deux modèles distincts. Les embeddings ne « répondent » pas — ils servent à **comparer**, **rechercher**, **classer**.

## À quoi ça sert

| Usage | Principe |
|---|---|
| **Recherche sémantique** | trouver les textes dont le sens est proche d'une requête (pas les mots exacts) |
| **RAG** | retrouver les passages pertinents à injecter dans le prompt → sous-thème D |
| **Clustering / classification** | regrouper des textes par similarité |
| **Détection de doublons** | repérer des contenus quasi identiques |

C'est la **brique de base du [[🤖 IA (MOC)|RAG]]** : on transformera tous tes documents en vecteurs pour retrouver les bons passages.

## Générer un embedding avec LiteLLM

Même logique unifiée que [[Appeler des LLM avec LiteLLM (bases)|completion()]], avec la fonction `embedding()` :

```python
from litellm import embedding

resp = embedding(
    model="text-embedding-3-small",          # ou "ollama/nomic-embed-text" en local
    input=["Le chat dort.", "Un félin se repose."],
)
vecteur = resp.data[0]["embedding"]
print(len(vecteur))     # ex. 1536 -> la "dimension" du modèle
```

Chaque texte d'`input` produit un vecteur. La **dimension** (taille du vecteur) dépend du modèle ; elle doit être **cohérente** entre l'indexation et la recherche.

## Mesurer la similarité (cosinus)

On compare deux vecteurs avec la **similarité cosinus** : proche de **1** = sens très proche, proche de **0** = sans rapport.

```python
import numpy as np

def cosinus(a, b):
    a, b = np.array(a), np.array(b)
    return a @ b / (np.linalg.norm(a) * np.linalg.norm(b))

e = embedding(model="text-embedding-3-small",
              input=["Le chat dort", "Un félin se repose", "Le PIB a augmenté"])
v0, v1, v2 = (d["embedding"] for d in e.data)
print(cosinus(v0, v1))   # élevé  (même sens)
print(cosinus(v0, v2))   # faible (sans rapport)
```

## Choisir un modèle d'embedding

| Critère | À savoir |
|---|---|
| **Dimension** | plus grande = plus fine, mais plus lourde à stocker/comparer |
| **Local vs API** | `ollama/nomic-embed-text`, `bge-m3`… en local ; modèles API sinon |
| **Multilingue** | vérifier que le modèle gère le **français** si besoin |
| **Cohérence** | indexer et rechercher avec **le même** modèle (sinon vecteurs incomparables) |

> [!warning] Toujours le même modèle pour indexer ET interroger
> Les vecteurs de deux modèles différents ne sont **pas comparables**. Si tu changes de modèle d'embedding, il faut **ré-indexer** tout ton corpus.

## Et après ? Les bases vectorielles

Calculer des embeddings, c'est l'étape 1. Pour en stocker des milliers et retrouver les plus proches **vite**, on utilise une **base de données vectorielle** (FAISS, Chroma, Qdrant, pgvector) → c'est le cœur du sous-thème **D (RAG)**.

## Points clés

- Embedding = texte → **vecteur de sens** ; sens proches → vecteurs proches.
- Modèle d'embedding ≠ LLM (compare/recherche, ne génère pas).
- `embedding(model=..., input=[...])` avec LiteLLM ; **dimension** selon le modèle.
- Similarité **cosinus** (≈1 proche, ≈0 sans rapport).
- **Même modèle** pour indexer et interroger ; brique de base du **RAG** (+ bases vectorielles).

## Liens

- [[Appeler des LLM avec LiteLLM (bases)]] · [[Anatomie d'un LLM]]
- [[🤖 IA (MOC)]] (sous-thème D : RAG)
