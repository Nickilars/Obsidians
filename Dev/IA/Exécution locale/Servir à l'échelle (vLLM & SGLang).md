---
created: 23.06.2026 | 11:45
tags:
  - ia
  - llm
  - vllm
  - sglang
  - production
  - local
---
# Servir à l'échelle : vLLM & SGLang

## Le besoin : passer du proto à la production

[[Ollama (prise en main)|Ollama]] et [[llama.cpp]] sont parfaits pour **un utilisateur** sur un poste. Mais pour servir **beaucoup de requêtes en parallèle** (une appli, une équipe, une API interne), il faut un **serveur d'inférence GPU** taillé pour le **débit**. C'est le rôle de vLLM et SGLang.

> Rappel [[L'inférence d'un LLM|inférence]] : ici on optimise le **throughput** (requêtes simultanées) et le **débit** (tok/s agrégés), pas seulement la latence d'un seul appel.

## vLLM

<mark style="background: #ADCCFFA6;">vLLM</mark> est le serveur d'inférence GPU le plus répandu. Son innovation clé, le **PagedAttention**, gère le [[L'inférence d'un LLM|KV cache]] comme la mémoire virtuelle d'un OS (en « pages »), ce qui permet de servir **beaucoup plus de requêtes simultanées** sans gaspiller la VRAM.

```bash
pip install vllm

# Démarrer un serveur avec une API OpenAI-compatible
vllm serve meta-llama/Llama-3.2-3B-Instruct --port 8000
```

```python
# On l'interroge comme l'API OpenAI -> code identique au reste
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="vllm")
r = client.chat.completions.create(
    model="meta-llama/Llama-3.2-3B-Instruct",
    messages=[{"role": "user", "content": "Bonjour"}],
)
```

Atouts : **batching continu** (regroupe les requêtes à la volée), support multi-GPU (*tensor parallelism*), quantifications GPU ([[La quantification|AWQ/GPTQ]]).

## SGLang

<mark style="background: #ADCCFFA6;">SGLang</mark> est un serveur d'inférence plus récent, concurrent de vLLM, souvent très performant. Son point fort : le **RadixAttention**, qui **réutilise le KV cache** entre requêtes partageant un préfixe commun (ex. le **même system prompt** envoyé à chaque appel) → gros gain quand beaucoup de requêtes partagent du contexte.

```bash
pip install "sglang[all]"
python -m sglang.launch_server --model-path meta-llama/Llama-3.2-3B-Instruct --port 30000
```

Lui aussi expose une **API OpenAI-compatible**.

## vLLM ou SGLang ?

| | vLLM | SGLang |
|---|---|---|
| Maturité / adoption | très large, standard de fait | plus récent, en forte croissance |
| Atout phare | PagedAttention (KV cache paginé) | RadixAttention (réutilise les préfixes communs) |
| Idéal quand… | charge générale, multi-GPU | beaucoup de **préfixes partagés** (system prompts, few-shot) |

> Les deux évoluent vite et se rapprochent en fonctionnalités. Pour démarrer : **vLLM** (le plus documenté). SGLang si tes requêtes partagent énormément de contexte.

## Le dénominateur commun : l'API OpenAI

Comme Ollama, vLLM et SGLang exposent une **API compatible OpenAI**. Conséquence concrète :

> Tu développes contre Ollama sur ton poste, puis tu pointes vers un serveur vLLM en prod **en changeant juste l'URL**. Le code applicatif ne bouge pas. C'est ce qui rend la future couche **LiteLLM** (section « Appeler des LLM ») si naturelle.

## Quand choisir quoi (récap local)

```
1 utilisateur, poste de travail      -> Ollama / llama.cpp
Recherche, fine-tuning               -> Hugging Face Transformers
Production, fort débit, multi-users  -> vLLM (ou SGLang)
```

## Points clés

- vLLM / SGLang = serveurs d'inférence **GPU** pour servir **à l'échelle** (débit, parallélisme).
- **vLLM** : PagedAttention (KV cache paginé), standard de fait, multi-GPU.
- **SGLang** : RadixAttention (réutilise les **préfixes communs** → idéal system prompts partagés).
- Les deux exposent une **API OpenAI-compatible** → on change l'URL, pas le code.
- Local = échelle d'usage : Ollama (1 user) → HF (recherche) → vLLM/SGLang (prod).

## Liens

- [[L'inférence d'un LLM]] · [[La quantification]] · [[Exécuter un LLM en local (panorama)]]
- [[Ollama (prise en main)]] · [[Hugging Face (Transformers)]]
- [[🤖 IA (MOC)]]
