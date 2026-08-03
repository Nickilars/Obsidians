---
created: 23.06.2026 | 11:45
tags:
  - ia
  - llm
  - llama-cpp
  - gguf
  - local
---
# llama.cpp

## À quoi ça sert

<mark style="background: #ADCCFFA6;">llama.cpp</mark> est le **moteur d'inférence** bas niveau qui fait tourner des LLM en C/C++, optimisé pour s'exécuter **partout** : CPU seul, GPU, Mac (Metal), et même Raspberry Pi. C'est lui qui tourne **sous [[Ollama (prise en main)|Ollama]]**.

> Quand utiliser llama.cpp directement plutôt qu'Ollama ? Quand tu veux le **contrôle fin** (options de compilation, GPU offloading précis), l'**embarqué**, ou intégrer l'inférence dans une application C++/Python sans dépendre d'Ollama.

## Le format GGUF

llama.cpp a créé le format <mark style="background: #FF5582A6;">GGUF</mark> : un **fichier unique** contenant les poids [[La quantification|quantifiés]] + les métadonnées du modèle. C'est devenu le standard de l'inférence locale (Ollama, LM Studio… l'utilisent).

On télécharge les GGUF surtout depuis [[Hugging Face (Transformers)|Hugging Face]] (souvent publiés par la communauté, ex. « TheBloke » historiquement). Les variantes `Q4_K_M`, `Q5_K_M`… correspondent aux [[La quantification|niveaux de quantification]].

## Installation & usage

```bash
# Le plus simple : via les binaires/paquets, ou pip pour le binding Python
pip install llama-cpp-python
```

### En ligne de commande

```bash
# Lancer une génération avec un fichier GGUF
llama-cli -m mistral-7b-instruct.Q4_K_M.gguf -p "Bonjour, qui es-tu ?"

# Lancer un SERVEUR HTTP (API OpenAI-compatible)
llama-server -m mistral-7b-instruct.Q4_K_M.gguf --port 8080
```

### Le binding Python

```python
from llama_cpp import Llama

llm = Llama(
    model_path="mistral-7b-instruct.Q4_K_M.gguf",
    n_ctx=4096,        # taille de la fenêtre de contexte
    n_gpu_layers=-1,   # -1 = décharger un max de couches sur le GPU
)

out = llm.create_chat_completion(messages=[
    {"role": "user", "content": "Explique GGUF en une phrase."}
])
print(out["choices"][0]["message"]["content"])
```

## Les réglages clés

| Option | Rôle |
|---|---|
| `n_ctx` | taille de la [[Anatomie d'un LLM|fenêtre de contexte]] (en tokens) |
| `n_gpu_layers` | nb de couches déchargées sur le **GPU** (`-1` = max) → vitesse |
| `n_threads` | nb de threads CPU |
| `n_batch` | taille de lot (influe sur le prefill) |

> [!tip] Le GPU offloading
> Sur une carte avec peu de VRAM, tu peux mettre **une partie** des couches sur le GPU (`n_gpu_layers`) et le reste sur le CPU. Compromis vitesse/mémoire : plus de couches sur le GPU = plus rapide, mais demande plus de VRAM.

## Ollama ou llama.cpp directement ?

| | Ollama | llama.cpp |
|---|---|---|
| Simplicité | ✅ très simple | plus technique |
| Gestion des modèles | intégrée (`pull`, tags) | manuelle (fichiers GGUF) |
| Contrôle fin | limité | ✅ total |
| Embarqué / intégration native | non | ✅ |

> En pratique : **Ollama pour 90 % des cas**, llama.cpp quand tu as besoin du contrôle bas niveau ou d'embarquer le moteur.

## Points clés

- llama.cpp = **moteur** d'inférence C/C++ universel (CPU/GPU/Mac), sous Ollama.
- Créateur du format **GGUF** (fichier unique, poids quantifiés) → standard local.
- `llama-cli` (CLI), `llama-server` (API OpenAI-compatible), `llama-cpp-python` (binding).
- Réglages clés : `n_ctx` (contexte), `n_gpu_layers` (offload GPU), `n_threads`.
- Choix : Ollama (simple) vs llama.cpp (contrôle fin / embarqué).

## Liens

- [[Ollama (prise en main)]] · [[La quantification]] · [[Hugging Face (Transformers)]]
- [[Exécuter un LLM en local (panorama)]]
- [[🤖 IA (MOC)]]
