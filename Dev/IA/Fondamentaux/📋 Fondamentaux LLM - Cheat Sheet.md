---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - cheatsheet
---
# 📋 Fondamentaux LLM — Cheat Sheet

> Mémo conceptuel. Détails : note liée. Index : [[🤖 IA (MOC)]].

## Vocabulaire → [[Découvrir l'IA générative]]

```
IA ⊃ ML ⊃ Deep Learning ⊃ IA générative ⊃ LLM (texte)
LLM        = prédit le token suivant (peut HALLUCINER -> vérifier)
prompt     = texte d'entrée
token      = morceau de mot (≈ 4 caractères ≈ ¾ mot)
contexte   = ce que le modèle voit d'un coup (mémoire de travail, non permanente)
inférence  = générer une réponse · entraînement = apprendre (en amont)
embedding  = texte -> vecteur de sens (≠ LLM qui génère)
```

## Anatomie → [[Anatomie d'un LLM]]

```
Texte -> tokens -> nombres
Génération = AUTORÉGRESSIVE (token par token, en boucle)
Fenêtre de contexte = limite EN TOKENS (prompt + historique + réponse)
Architecture = Transformer + attention (pèse tous les tokens)
Taille "7B/70B" = milliards de PARAMÈTRES (+ = + capable, + lourd)
```

## Paramètres de génération → [[Paramètres de génération (température, top-p)]]

```
temperature  basse(0-0.3)=factuel  /  haute(1+)=créatif
top_p        garde le noyau probable (0.9)      } régler L'UN
top_k        garde les k meilleurs (40)         } ou l'autre
max_tokens   longueur max de la réponse
stop         séquence d'arrêt
seed         reproductibilité (à temp > 0)
frequency/presence_penalty  anti-répétition / nouveauté

Extraction/code -> temp 0-0.2 · Chat -> 0.5-0.7 · Créa -> 0.9-1.2
```

## Prompt engineering → [[Le prompt engineering (bases)]] · [[Prompt engineering avancé]]

```
Rôles : system (cadre/ton/règles) · user · assistant

Bon prompt : Spécifique · Contexte · Format explicite · Exemples · Découper
Structure : [rôle/contexte] [tâche] [données] [format] [contraintes]
Délimiteurs ### """ <doc>...</doc> pour séparer instructions/données

zero-shot   = sans exemple
few-shot    = quelques exemples entrée->sortie (impose un motif)

AVANCÉ :
- "Raisonne étape par étape"   (chain-of-thought)
- décomposer en chaîne de prompts
- role prompting ("tu es un expert...")
- format JSON strict / structured output
- "Si l'info n'est pas dans le contexte, dis-le" (anti-hallucination / RAG)
```

## Inférence → [[L'inférence d'un LLM]]

```
prefill (lit le prompt -> latence/TTFT) puis decode (génère, tok/s)
latence (démarrer vite) ≠ débit (tok/s) ≠ throughput (req. parallèles)
KV cache : accélère mais consomme de la mémoire (croît avec le contexte)
GPU rapide, limité par la VRAM (poids + KV cache)
```

## Quantification → [[La quantification]]

```
Réduit la précision des poids : 16 bits -> 8 -> 4 (gain mémoire/vitesse)
modèle 7B :  FP16 ~14 Go · INT8 ~7 Go · Q4 ~4 Go
Q4 (ex. Q4_K_M) = sweet spot courant en local ; < Q4 -> dégradation nette
Formats : GGUF (llama.cpp/Ollama) · GPTQ/AWQ (GPU/vLLM) · bitsandbytes (HF)
Choisir selon VRAM dispo + exigence de qualité
```
