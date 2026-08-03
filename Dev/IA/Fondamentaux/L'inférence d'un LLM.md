---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - inference
  - fondamentaux
---
# L'inférence d'un LLM

## Définition

L'<mark style="background: #ADCCFFA6;">inférence</mark> est la phase d'**utilisation** d'un modèle : lui donner un prompt et obtenir une réponse. À distinguer de l'**entraînement** (la phase, bien plus coûteuse, où le modèle apprend, faite une fois en amont).

| | Entraînement | Inférence |
|---|---|---|
| Quand | une fois, en amont | à chaque utilisation |
| Coût | énorme (des semaines de calcul) | celui de chaque requête |
| Ce que tu fais | (généralement) tu n'y touches pas | c'est ton quotidien |

## Les deux temps d'une réponse : prefill & decode

Une génération se déroule en deux étapes, utiles à comprendre pour les performances :

| Phase | Ce qui se passe | Ce qu'on ressent |
|---|---|---|
| **Prefill** | le modèle lit/encode tout le **prompt** d'un coup | délai **avant** le 1ᵉʳ mot (*TTFT*) |
| **Decode** | il génère la réponse **token par token** | la vitesse de « défilement » |

> D'où l'effet machine à écrire : après un court temps de réflexion (prefill), les mots arrivent au rythme du decode (un [[Anatomie d'un LLM|token]] à la fois).

## Les métriques de performance

| Métrique | Signifie | Sigle |
|---|---|---|
| **Latence** | temps avant le 1ᵉʳ token | TTFT (*time to first token*) |
| **Débit** | tokens générés par seconde | tok/s |
| **Throughput** | requêtes servies en parallèle | (pour un serveur) |

> [!tip] Latence ≠ débit
> Pour un **chat**, la latence (réponse qui démarre vite) prime. Pour du **traitement en masse** (batch), c'est le débit/throughput total qui compte. Deux objectifs différents → deux réglages différents.

## Ce qui consomme la mémoire : le KV cache

Pendant le decode, le modèle réutilise ses calculs sur les tokens déjà vus en les gardant dans un <mark style="background: #FF5582A6;">KV cache</mark> (cache des « clés/valeurs » d'attention). Conséquence :

- ça **accélère** la génération (on ne recalcule pas tout à chaque token) ;
- mais ça **occupe de la mémoire**, proportionnellement à la longueur du contexte → un contexte très long coûte cher en VRAM.

## CPU vs GPU

| Matériel | Pour l'inférence LLM |
|---|---|
| **GPU** | massivement parallèle → **rapide** ; la **VRAM** est le facteur limitant |
| **CPU** | possible (petits modèles, [[La quantification|quantifiés]]) mais **lent** |

> Le nerf de la guerre côté local : la **VRAM** (mémoire de la carte graphique). Elle doit contenir les poids du modèle **+** le KV cache. D'où l'intérêt de la [[La quantification|quantification]] pour réduire la taille des poids.

## Où tourne l'inférence ?

- **API d'un fournisseur** : tu n'as rien à gérer, tu paies au token.
- **En local** : tu héberges le modèle (Ollama, llama.cpp…) → future section « Exécuter en local ».
- **Serveur d'inférence GPU** : pour servir à l'échelle (vLLM, SGLang…) → même future section.

## Points clés

- Inférence = **utiliser** le modèle (vs entraînement = l'apprendre, en amont).
- Deux temps : **prefill** (lit le prompt → latence/TTFT) puis **decode** (génère, tok/s).
- **Latence** (démarrer vite) ≠ **débit** (tokens/s) ≠ **throughput** (requêtes parallèles).
- Le **KV cache** accélère mais consomme de la mémoire (croît avec le contexte).
- **GPU** rapide, limité par la **VRAM** → la [[La quantification]] aide à faire tenir le modèle.

## Liens

- [[Anatomie d'un LLM]] · [[La quantification]]
- [[🤖 IA (MOC)]]
