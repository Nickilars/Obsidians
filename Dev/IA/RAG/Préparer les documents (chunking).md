---
created: 23.06.2026 | 12:45
tags:
  - ia
  - llm
  - rag
  - chunking
---
# Préparer les documents (chunking)

C'est l'étape **d'indexation** du [[Introduction au RAG|RAG]], et la plus sous-estimée : la qualité de tes chunks détermine la qualité des réponses.

## Pourquoi découper ?

On ne peut pas mettre un document entier dans le prompt (limite de la [[Anatomie d'un LLM|fenêtre de contexte]], et coût). On le découpe donc en <mark style="background: #ADCCFFA6;">chunks</mark> (morceaux), chacun transformé en [[Embeddings avec LiteLLM|embedding]]. À l'interrogation, on ne récupère que les **quelques chunks** pertinents.

> Enjeu : un chunk doit être **assez petit** pour être précis (un seul sujet) mais **assez grand** pour rester compréhensible seul. C'est tout l'art du chunking.

## Étape 0 : charger et nettoyer

Avant de découper, il faut extraire le **texte propre** des sources (PDF, HTML, Word…).

| Source | Outil typique |
|---|---|
| Pages web | **Trafilatura** (extrait le contenu utile, vire menus/pubs) |
| PDF | `pypdf`, `pdfplumber`, `unstructured` |
| Bureautique | `python-docx`, `unstructured` |

> Nettoyer = retirer le superflu (navigation, en-têtes répétés, balises) qui pollueraient les embeddings. Un texte sale → de mauvais vecteurs.

## Les stratégies de découpage

### 1. Taille fixe (fixed-size)

Découper tous les N [[Anatomie d'un LLM|tokens]] (ou caractères). Simple, mais coupe brutalement (au milieu d'une phrase).

### 2. Taille fixe avec **chevauchement** (overlap)

On répète un peu de texte entre chunks consécutifs pour ne pas perdre le contexte aux frontières.

```
chunk 1 : [........ phrase A phrase B]
chunk 2 :        [phrase B phrase C ........]   <- "phrase B" en commun (overlap)
```

> [!tip] Le réglage de départ qui marche bien
> **Taille ≈ 500–1000 tokens**, **chevauchement ≈ 10–15 %**. C'est un bon point de départ ; à ajuster selon tes documents et la qualité observée.

### 3. Structurel (par séparateurs)

Découper en respectant la **structure** : paragraphes, titres Markdown, sections. Le `RecursiveCharacterTextSplitter` (LangChain) essaie de couper d'abord aux `\n\n`, puis `\n`, etc. → chunks plus cohérents.

### 4. Sémantique

Découper là où le **sens change** : on compare les embeddings de phrases voisines et on coupe quand la similarité chute. Plus malin, plus coûteux. Utile pour des textes hétérogènes.

## Comparatif rapide

| Stratégie | Coût | Cohérence des chunks |
|---|---|---|
| Taille fixe | très bas | faible (coupe au hasard) |
| Fixe + overlap | bas | correcte ⭐ (bon défaut) |
| Structurel | bas | bonne (respecte la structure) |
| Sémantique | élevé | la meilleure |

## Les métadonnées : ne pas les oublier

À chaque chunk, attache des **métadonnées** : source, titre, page, date, section… On pourra ainsi **filtrer** la recherche (« seulement les docs RH ») et **citer** la source dans la réponse.

```python
chunk = {
    "texte": "...",
    "metadata": {"source": "contrat.pdf", "page": 3, "section": "Résiliation"},
}
```

## Exemple (LangChain, le plus courant)

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=800,        # taille cible (caractères ici)
    chunk_overlap=120,     # chevauchement
)
chunks = splitter.split_text(texte_nettoye)
```

## Points clés

- Chunking = découper les docs en morceaux indexables ; **détermine la qualité du RAG**.
- D'abord **charger + nettoyer** (Trafilatura pour le web, pypdf pour les PDF…).
- Stratégies : taille fixe → **+ overlap** (bon défaut) → structurel → sémantique.
- Défaut raisonnable : **~500–1000 tokens, ~10–15 % d'overlap**.
- **Métadonnées** (source, page, section) → filtrage + citation des sources.

## Liens

- [[Introduction au RAG]] · [[Bases de données vectorielles]] · [[Embeddings avec LiteLLM]]
- [[Anatomie d'un LLM]]
- [[🤖 IA (MOC)]]
