---
created: 23.06.2026 | 12:15
tags:
  - ia
  - llm
  - litellm
  - cheatsheet
---
# 📋 LiteLLM — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🤖 IA (MOC)]].

## Appel de base → [[Appeler des LLM avec LiteLLM (bases)]]

```python
from litellm import completion          # pip install litellm

r = completion(
    model="gpt-4o-mini",
    messages=[{"role":"system","content":"..."},
              {"role":"user","content":"..."}],
    temperature=0.2, max_tokens=500, timeout=30,
)
r.choices[0].message.content
r.usage.total_tokens
```

```python
# changer de fournisseur = changer la chaîne model
"gpt-4o-mini"                       # OpenAI
"anthropic/claude-opus-4-8"         # Anthropic
"mistral/mistral-large-latest"      # Mistral
"gemini/gemini-2.0-flash"           # Google
"ollama/llama3.2"                   # LOCAL
```

```bash
# clés en variables d'env (jamais en dur, .env -> .gitignore)
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
```

## Embeddings → [[Embeddings avec LiteLLM]]

```python
from litellm import embedding
e = embedding(model="text-embedding-3-small",   # ou ollama/nomic-embed-text
              input=["texte 1", "texte 2"])
vec = e.data[0]["embedding"]        # vecteur de sens
# similarité cosinus : ≈1 proche, ≈0 sans rapport
# ⚠️ même modèle pour indexer ET interroger ; base du RAG
```

## Streaming → [[Async & streaming (LiteLLM)]]

```python
for chunk in completion(model="gpt-4o-mini", messages=msgs, stream=True):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
# streaming -> delta.content (nouveau bout) · sans -> message.content (tout)
```

## Async → [[Async & streaming (LiteLLM)]]

```python
import asyncio
from litellm import acompletion

async def ask(q):
    r = await acompletion(model="gpt-4o-mini",
                          messages=[{"role":"user","content":q}])
    return r.choices[0].message.content

await asyncio.gather(ask("a"), ask("b"), ask("c"))   # en parallèle
```

## Router (fiabilité, dans le code) → [[Router & Proxy LiteLLM]]

```python
from litellm import Router
router = Router(model_list=[
    {"model_name":"assistant","litellm_params":{"model":"gpt-4o-mini"}},
    {"model_name":"assistant","litellm_params":{"model":"anthropic/claude-haiku-4-5"}},
])
router.completion(model="assistant", messages=msgs)
# load balancing · fallbacks auto · retries · rate limiting
```

## Proxy (passerelle, serveur) → [[Router & Proxy LiteLLM]]

```bash
litellm --config config.yaml         # API OpenAI unique, port 4000
```
```python
from openai import OpenAI
OpenAI(base_url="http://localhost:4000", api_key="clé-virtuelle") \
    .chat.completions.create(model="assistant", messages=msgs)
# clés virtuelles · budgets/quotas · observabilité centralisée
```
