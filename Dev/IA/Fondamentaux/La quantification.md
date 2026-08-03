---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - quantification
  - fondamentaux
---
# La quantification

## Le problème : les modèles sont lourds

Les [[Anatomie d'un LLM|paramètres]] d'un LLM sont des nombres. Par défaut, chacun est stocké en haute précision (16 bits). Un modèle « 7B » = 7 milliards de paramètres × 2 octets ≈ **14 Go** — trop pour beaucoup de machines.

La <mark style="background: #ADCCFFA6;">quantification</mark> réduit la **précision** de ces nombres (16 bits → 8, 4, voire moins) pour que le modèle prenne **beaucoup moins de mémoire** et tourne sur du matériel modeste.

> Image : compresser une photo. Un JPEG plus compressé pèse moins lourd avec une légère perte de qualité. Pareil ici : on gagne énormément de mémoire contre une petite perte de précision.

## Les niveaux de précision

| Précision | Taille relative (modèle 7B) | Qualité | Usage |
|---|---|---|---|
| **FP16 / BF16** (16 bits) | ~14 Go | référence | qualité maximale, GPU costaud |
| **INT8** (8 bits) | ~7 Go | très proche | bon compromis |
| **INT4 / Q4** (4 bits) | ~4 Go | légère baisse | **le plus courant en local** |
| **Q2/Q3** (2-3 bits) | < 4 Go | dégradation visible | matériel très contraint |

> Règle empirique : descendre jusqu'à **4 bits (Q4)** garde une qualité étonnamment bonne pour la plupart des usages. En dessous, la dégradation devient nette.

## Le compromis à arbitrer

```
   moins de mémoire / plus rapide  ◀──────────────▶  meilleure qualité
            Q2  Q3  Q4_K_M  Q5  Q6  Q8           FP16/BF16
```

Quantifier, c'est choisir un point sur cet axe selon **ta VRAM** (voir [[L'inférence d'un LLM]]) et **ton exigence de qualité**.

## Les formats que tu vas croiser

| Format | Contexte |
|---|---|
| **GGUF** | format des modèles quantifiés pour **llama.cpp / Ollama** (CPU + GPU). Le plus répandu en local. |
| **GPTQ / AWQ** | quantification orientée **GPU**, utilisée par les serveurs d'inférence (vLLM…) |
| **bitsandbytes** | quantification « à la volée » côté **Hugging Face / PyTorch** |

Les noms comme `Q4_K_M`, `Q5_K_S`… (dans l'écosystème GGUF) précisent la méthode et le niveau de quantification. `Q4_K_M` est un défaut populaire (bon équilibre).

> [!tip] En pratique (côté local)
> Avec Ollama ou llama.cpp, tu télécharges directement une **variante quantifiée** d'un modèle (souvent en GGUF). Tu choisis le niveau (`Q4_K_M`, `Q5`, …) selon la VRAM dispo. Détails dans la future section « Exécuter des LLM en local ».

## Quand NE pas quantifier

- Si tu as la **VRAM** pour le modèle en pleine précision et que tu veux la **qualité maximale**.
- Pour certaines tâches sensibles (raisonnement fin, code complexe) où une légère perte se voit davantage → privilégier Q6/Q8 ou FP16.

## Points clés

- Quantifier = réduire la **précision** des poids (16→8→4 bits) pour gagner **mémoire et vitesse**.
- Compromis **taille/vitesse ↔ qualité** ; **Q4** est le sweet spot courant en local.
- Formats : **GGUF** (llama.cpp/Ollama), **GPTQ/AWQ** (GPU/vLLM), **bitsandbytes** (HF).
- Choisir le niveau selon ta **VRAM** et ton exigence de qualité.

## Liens

- [[Anatomie d'un LLM]] · [[L'inférence d'un LLM]]
- [[🤖 IA (MOC)]]
