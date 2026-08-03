---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - introduction
---
# Découvrir l'IA générative

## Situer les termes (le jeu de poupées russes)

On entend « IA », « machine learning », « LLM »… Ces termes s'emboîtent du plus large au plus précis :

```
Intelligence Artificielle (IA)
  └─ Machine Learning (ML) — apprendre à partir de données
       └─ Deep Learning (DL) — ML avec des réseaux de neurones
            └─ IA générative — produit du contenu nouveau
                 └─ LLM — IA générative spécialisée dans le texte
```

| Terme | Définition simple |
|---|---|
| **IA** | tout système qui imite une capacité « intelligente » |
| **Machine Learning** | l'ordinateur apprend des **régularités** dans des données (au lieu d'être programmé règle par règle) |
| **Deep Learning** | du ML avec des **réseaux de neurones** profonds |
| **IA générative** | produit du **contenu neuf** (texte, image, audio, code) |
| **LLM** | *Large Language Model* — IA générative entraînée sur d'énormes quantités de **texte** |

## Prédictif vs génératif

| | IA prédictive (classique) | IA générative |
|---|---|---|
| But | **classer / prédire** | **créer** |
| Sortie | une étiquette, un nombre | du texte, une image, du code |
| Exemple | « cet email est-il un spam ? » | « rédige une réponse à cet email » |

## Qu'est-ce qu'un LLM, au fond ?

Un <mark style="background: #ADCCFFA6;">LLM</mark> est, à la base, une **machine à prédire le mot suivant**. Entraîné sur des milliards de phrases, il a appris quelle suite de mots est la plus probable dans un contexte donné. En enchaînant ces prédictions, il produit des phrases cohérentes.

> Image : un autocomplétion surpuissant. Tu donnes un début (le *prompt*), il calcule la suite la plus plausible, un morceau de mot à la fois. Le détail du mécanisme est dans [[Anatomie d'un LLM]].

> [!warning] Conséquence majeure : l'« hallucination »
> Un LLM génère ce qui est **plausible**, pas nécessairement ce qui est **vrai**. Il peut inventer une information avec assurance (une « hallucination »). D'où l'importance de **vérifier**, et de techniques comme le [[🤖 IA (MOC)|RAG]] pour l'ancrer dans des sources réelles.

## Le vocabulaire de base à connaître

| Terme | Sens |
|---|---|
| **Prompt** | le texte que tu fournis en entrée → [[Le prompt engineering (bases)]] |
| **Token** | l'unité de découpage du texte (≈ un morceau de mot) → [[Anatomie d'un LLM]] |
| **Contexte** | tout ce que le modèle « voit » à un instant (prompt + échange) |
| **Inférence** | l'acte de générer une réponse → [[L'inférence d'un LLM]] |
| **Entraînement** | la phase (coûteuse) où le modèle apprend, en amont |
| **Modèle ouvert / fermé** | poids téléchargeables (Llama, Mistral…) vs accessibles seulement via API |

## Comment on utilise un LLM (3 grandes voies)

1. **Via une API** d'un fournisseur (le plus simple) → voir la future section « Appeler des LLM ».
2. **En local**, sur sa propre machine, avec des modèles ouverts → future section « Exécuter en local » (Ollama…).
3. **Augmenté** : couplé à tes documents (**RAG**) ou à des outils (**agents**, **MCP**).

## Points clés

- IA ⊃ ML ⊃ Deep Learning ⊃ IA générative ⊃ **LLM** (spécialisé texte).
- Génératif = **créer** du contenu (vs prédictif = classer/prédire).
- Un LLM **prédit le mot suivant** : puissant, mais peut **halluciner** → vérifier.
- Vocabulaire socle : prompt, token, contexte, inférence, modèle ouvert/fermé.

## Liens

- [[Anatomie d'un LLM]] · [[Le prompt engineering (bases)]]
- [[🤖 IA (MOC)]]
