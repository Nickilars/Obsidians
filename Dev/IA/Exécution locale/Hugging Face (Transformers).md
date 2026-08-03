---
created: 23.06.2026 | 11:45
tags:
  - ia
  - llm
  - hugging-face
  - transformers
  - local
---
# Hugging Face (Transformers)

## Qu'est-ce que Hugging Face ?

<mark style="background: #ADCCFFA6;">Hugging Face</mark> est **le** hub de l'écosystème IA open source : un site (huggingface.co) qui héberge des **centaines de milliers de modèles**, de jeux de données, et la bibliothèque Python **Transformers** pour les utiliser.

Deux facettes :
- **Le Hub** : on y télécharge modèles et datasets (c'est de là que viennent aussi les [[llama.cpp|GGUF]] pour Ollama).
- **La bibliothèque `transformers`** : le couteau suisse Python pour charger et exécuter des modèles, faire du fine-tuning, etc. Orientée **recherche / développement**.

> Quand l'utiliser plutôt qu'Ollama ? Pour le **fine-tuning**, l'accès à des modèles très récents/spécialisés, ou un contrôle total en Python. Pour juste « discuter avec un modèle en local », [[Ollama (prise en main)|Ollama]] reste plus simple.

## Installation

```bash
pip install transformers torch        # torch = le moteur de calcul (PyTorch)
# accélérations : pip install accelerate bitsandbytes
```

## Le plus simple : `pipeline`

`pipeline` masque toute la mécanique (tokenisation, modèle, post-traitement) :

```python
from transformers import pipeline

generateur = pipeline("text-generation", model="meta-llama/Llama-3.2-1B-Instruct")
sortie = generateur("Explique l'inférence en une phrase.", max_new_tokens=60)
print(sortie[0]["generated_text"])
```

Le 1ᵉʳ appel **télécharge** le modèle depuis le Hub (mis en cache localement ensuite).

## Le contrôle fin : tokenizer + model

Pour maîtriser chaque étape (utile en recherche) :

```python
from transformers import AutoTokenizer, AutoModelForCausalLM

nom = "meta-llama/Llama-3.2-1B-Instruct"
tokenizer = AutoTokenizer.from_pretrained(nom)
model = AutoModelForCausalLM.from_pretrained(nom, device_map="auto")  # GPU si dispo

msgs = [{"role": "user", "content": "Bonjour !"}]
entree = tokenizer.apply_chat_template(msgs, return_tensors="pt").to(model.device)
sortie = model.generate(entree, max_new_tokens=100)
print(tokenizer.decode(sortie[0], skip_special_tokens=True))
```

> On retrouve concrètement la [[Anatomie d'un LLM|tokenisation]] : `tokenizer` (texte ↔ tokens) et `model` (génère). `device_map="auto"` répartit le modèle sur le GPU dispo.

## Quantification à la volée (bitsandbytes)

Pour charger un gros modèle en réduisant la mémoire sans fichier GGUF :

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig

cfg = BitsAndBytesConfig(load_in_4bit=True)         # [[La quantification|4 bits]] à la volée
model = AutoModelForCausalLM.from_pretrained(nom, quantization_config=cfg, device_map="auto")
```

## Notions d'écosystème à connaître

| Élément | Rôle |
|---|---|
| **Hub** | dépôt de modèles/datasets (`from_pretrained("org/modèle")`) |
| `transformers` | charger & exécuter les modèles |
| `datasets` | charger des jeux de données |
| **safetensors** | format de poids sûr et rapide (≠ GGUF) |
| `huggingface-cli login` | s'authentifier (modèles « gated » comme Llama) |
| **Spaces** | héberger une démo (souvent avec Gradio) |

> [!tip] safetensors vs GGUF
> **safetensors** = format natif Hugging Face/PyTorch (recherche, fine-tuning, GPU). **GGUF** = format llama.cpp/Ollama (inférence locale simple). On convertit souvent un modèle safetensors → GGUF pour le faire tourner dans Ollama.

## Points clés

- Hugging Face = **Hub** (modèles/datasets) + bibliothèque **Transformers** (Python).
- `pipeline(...)` pour démarrer vite ; `AutoTokenizer` + `AutoModel` pour le contrôle fin.
- `device_map="auto"` (GPU), `BitsAndBytesConfig(load_in_4bit=True)` (quantif à la volée).
- Format **safetensors** (HF/recherche) ≠ **GGUF** (Ollama/llama.cpp).
- Modèles « gated » → `huggingface-cli login`.

## Liens

- [[llama.cpp]] · [[Ollama (prise en main)]] · [[La quantification]] · [[Anatomie d'un LLM]]
- [[🤖 IA (MOC)]]
