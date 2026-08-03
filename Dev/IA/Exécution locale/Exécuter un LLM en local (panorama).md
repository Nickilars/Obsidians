---
created: 23.06.2026 | 11:45
tags:
  - ia
  - llm
  - local
  - panorama
---
# Exécuter un LLM en local (panorama)

## Pourquoi faire tourner un LLM chez soi ?

Plutôt que d'appeler l'API d'un fournisseur, on peut exécuter un **modèle ouvert** sur sa propre machine ou son serveur.

| Avantage | Détail |
|---|---|
| **Confidentialité** | les données ne sortent **pas** de chez toi (RGPD, secrets) |
| **Coût** | pas de facturation au token ; le matériel est le seul coût |
| **Hors-ligne** | fonctionne sans Internet |
| **Contrôle** | choix du modèle, des versions, des [[Paramètres de génération (température, top-p)|paramètres]] |

| Limite | Détail |
|---|---|
| **Matériel** | il faut de la [[L'inférence d'un LLM|VRAM]] (carte graphique) pour les bons modèles |
| **Qualité** | les meilleurs modèles fermés gardent souvent une longueur d'avance |
| **Maintenance** | c'est toi qui gères mises à jour, mises à l'échelle… |

## Les deux questions à se poser

### 1. Quel modèle ? (et quelle taille)

Un modèle ouvert (Llama, Mistral, Qwen, Gemma…) existe en plusieurs **tailles** (« 7B », « 70B » → [[Anatomie d'un LLM|paramètres]]). Plus c'est gros, plus c'est capable… et gourmand. Règle pratique : choisis la plus grosse taille qui **tient dans ta VRAM** une fois [[La quantification|quantifiée]].

### 2. Quel format / quel outil ?

Le choix de l'outil dépend de ton besoin :

| Outil | Pour qui / quoi | Format |
|---|---|---|
| [[Ollama (prise en main)]] | le plus simple, poste de travail, prototypage | GGUF |
| [[llama.cpp]] | le moteur bas niveau sous Ollama, CPU+GPU, embarqué | GGUF |
| [[Hugging Face (Transformers)]] | recherche, fine-tuning, écosystème Python complet | safetensors |
| [[Servir à l'échelle (vLLM & SGLang)]] | production, fort débit, multi-utilisateurs (GPU) | safetensors/AWQ |

## L'arbre de décision

```
Tu veux juste essayer / coder vite en local ?      -> Ollama
Tu veux le moteur, l'embarqué, du CPU pur ?        -> llama.cpp
Tu fais de la recherche / du fine-tuning Python ?  -> Hugging Face Transformers
Tu sers beaucoup d'utilisateurs en prod (GPU) ?    -> vLLM / SGLang
```

## Le dimensionnement matériel (ordre d'idées)

La mémoire nécessaire ≈ taille des poids (selon la [[La quantification|quantification]]) **+** le KV cache (selon le contexte).

| Modèle quantifié Q4 | VRAM indicative |
|---|---|
| ~7-8B | ~6-8 Go (carte grand public) |
| ~13-14B | ~10-12 Go |
| ~70B | ~40+ Go (ou multi-GPU) |

> [!tip] Pas de GPU ? Ce n'est pas bloquant pour débuter
> Un petit modèle quantifié tourne **sur CPU** via Ollama/llama.cpp — plus lent, mais suffisant pour apprendre et prototyper. Le GPU devient nécessaire pour la vitesse et les gros modèles.

## Le point commun : une API « OpenAI-compatible »

La plupart de ces outils exposent une **API HTTP compatible OpenAI**. Conséquence majeure : ton code Python reste **le même** que tu vises un service distant ou ton modèle local — tu changes juste l'URL. C'est ce qui rendra la future section « Appeler des LLM » (LiteLLM) si pratique.

## Points clés

- Local = **confidentialité + coût + hors-ligne + contrôle**, au prix du **matériel** et de la **maintenance**.
- Deux choix : **quel modèle/taille** (le plus gros qui tient en VRAM, quantifié) et **quel outil**.
- **Ollama** (simple) · **llama.cpp** (moteur) · **Hugging Face** (recherche) · **vLLM/SGLang** (prod GPU).
- Sans GPU : possible sur **CPU** avec de petits modèles quantifiés.
- API **OpenAI-compatible** quasi partout → code identique local/distant.

## Liens

- [[Anatomie d'un LLM]] · [[L'inférence d'un LLM]] · [[La quantification]]
- [[Ollama (prise en main)]] · [[llama.cpp]] · [[Hugging Face (Transformers)]] · [[Servir à l'échelle (vLLM & SGLang)]]
- [[🤖 IA (MOC)]]
