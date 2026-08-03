---
created: 23.06.2026 | 11:45
tags:
  - ia
  - llm
  - local
  - cheatsheet
---
# 📋 Exécution locale LLM — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🤖 IA (MOC)]].

## Quel outil ? → [[Exécuter un LLM en local (panorama)]]

```
1 user / proto         -> Ollama
moteur bas niveau/CPU  -> llama.cpp
recherche / fine-tuning-> Hugging Face Transformers
prod GPU, fort débit   -> vLLM / SGLang
Tous exposent une API OpenAI-compatible -> on change l'URL, pas le code.
VRAM ≈ poids (selon quantif) + KV cache (selon contexte)
```

## Ollama → [[Ollama (prise en main)]]

```bash
ollama run llama3.2          # chat (télécharge si besoin)
ollama run llama3.2 "..."    # one-shot
ollama pull mistral          ollama list      ollama ps
ollama rm <m>                ollama show <m>
# tags : llama3.2:3b · mistral:7b · :q4_K_M
# service sur http://localhost:11434  (API OpenAI sur /v1)
```

```python
from openai import OpenAI
c = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
c.chat.completions.create(model="llama3.2",
    messages=[{"role":"user","content":"..."}])
```

```dockerfile
# Modelfile
FROM llama3.2
PARAMETER temperature 0.2
SYSTEM "Assistant concis en français."
# ollama create mon-assistant -f Modelfile
```

## Ollama avancé → [[Ollama avancé (outils, JSON, vision)]]

```python
# JSON structuré (Pydantic)
response_format={"type":"json_schema",
    "json_schema":{"name":"x","schema": Modele.model_json_schema()}}

# Tool calling : tools=[{...}] -> resp...tool_calls[0].function.{name,arguments}
#   modèle DEMANDE -> tu EXÉCUTES -> tu renvoies le résultat  (base des agents)

# Vision : model="llama3.2-vision", content=[{type:text},{type:image_url, image_url:{url:"data:image/jpeg;base64,..."}}]
```

## llama.cpp → [[llama.cpp]]

```bash
pip install llama-cpp-python
llama-cli   -m modele.Q4_K_M.gguf -p "..."
llama-server -m modele.Q4_K_M.gguf --port 8080     # API OpenAI
```
```python
from llama_cpp import Llama
llm = Llama(model_path="m.Q4_K_M.gguf", n_ctx=4096, n_gpu_layers=-1)
# n_ctx=contexte · n_gpu_layers=-1 (max GPU) · n_threads · n_batch
# format GGUF (poids quantifiés, 1 fichier)
```

## Hugging Face → [[Hugging Face (Transformers)]]

```bash
pip install transformers torch accelerate bitsandbytes
huggingface-cli login            # modèles "gated" (Llama…)
```
```python
from transformers import pipeline
pipe = pipeline("text-generation", model="org/modele")
pipe("prompt", max_new_tokens=100)

# contrôle fin : AutoTokenizer + AutoModelForCausalLM (device_map="auto")
# quantif à la volée : BitsAndBytesConfig(load_in_4bit=True)
# format safetensors (≠ GGUF)
```

## Servir à l'échelle → [[Servir à l'échelle (vLLM & SGLang)]]

```bash
# vLLM (PagedAttention, standard)
pip install vllm
vllm serve org/modele --port 8000

# SGLang (RadixAttention : réutilise les préfixes communs)
python -m sglang.launch_server --model-path org/modele --port 30000
# les deux -> API OpenAI-compatible
```
