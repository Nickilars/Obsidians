---
created: 23.06.2026 | 12:15
tags:
  - ia
  - llm
  - litellm
  - router
  - proxy
  - production
---
# Router & Proxy LiteLLM

Passer de « j'appelle un LLM » à « je gère **plusieurs** LLM de façon fiable et centralisée ». Deux briques : le **Router** (côté code) et le **Proxy** (un serveur partagé).

## Le Router : fiabilité & répartition (dans ton code)

Le <mark style="background: #ADCCFFA6;">Router</mark> LiteLLM gère **un groupe de modèles** avec des règles : répartir la charge, basculer en cas d'échec, respecter des limites. Indispensable dès qu'on vise la production.

```python
from litellm import Router

router = Router(model_list=[
    {"model_name": "assistant",                       # nom logique
     "litellm_params": {"model": "gpt-4o-mini"}},
    {"model_name": "assistant",                       # MÊME nom logique
     "litellm_params": {"model": "anthropic/claude-haiku-4-5"}},
])

# On appelle le nom logique : le router choisit une instance réelle
r = router.completion(model="assistant",
                      messages=[{"role": "user", "content": "Bonjour"}])
```

Ce qu'il apporte :

| Fonction | Effet |
|---|---|
| **Load balancing** | répartit les appels entre plusieurs modèles/clés |
| **Fallbacks** | si un fournisseur échoue, bascule **automatiquement** sur un autre |
| **Retries** | réessaie en cas d'erreur transitoire |
| **Rate limiting** | respecte les quotas (RPM/TPM) |

> [!tip] Les fallbacks : la résilience en une ligne
> Si OpenAI tombe ou sature, le router rebascule sur Anthropic (ou ton [[Ollama (prise en main)|Ollama]] local) sans casser l'application. La robustesse devient une **config**, pas du code à écrire.

## Le Proxy : une passerelle centrale (un serveur)

Le <mark style="background: #FF5582A6;">Proxy</mark> LiteLLM est un **serveur** qui expose une **API OpenAI unique** devant **tous** tes fournisseurs. Tes applications parlent au proxy ; lui route vers les vrais modèles. C'est une **passerelle (gateway) LLM** d'entreprise.

```yaml
# config.yaml
model_list:
  - model_name: assistant
    litellm_params:
      model: gpt-4o-mini
      api_key: os.environ/OPENAI_API_KEY
  - model_name: local
    litellm_params:
      model: ollama/llama3.2
```

```bash
litellm --config config.yaml       # démarre le proxy (port 4000 par défaut)
```

Les applis l'utilisent comme l'API OpenAI :

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:4000", api_key="clé-virtuelle")
client.chat.completions.create(model="assistant", messages=[...])
```

### Pourquoi une passerelle ?

| Bénéfice | Détail |
|---|---|
| **Clés centralisées** | les vraies clés restent sur le proxy ; les applis ont des **clés virtuelles** |
| **Budgets & quotas** | plafonner les dépenses par équipe/projet |
| **Observabilité** | logs, coûts, métriques en un point unique → relie à [[Logging (tracer son application)|logging]] |
| **Un seul point à changer** | basculer de modèle/fournisseur sans toucher les applis |

## Router ou Proxy ?

| | Router | Proxy |
|---|---|---|
| Forme | objet **dans ton code** Python | **serveur** séparé |
| Idéal pour | une application | **plusieurs** applis/équipes |
| Apporte | fallback, load balancing, retries | + clés virtuelles, budgets, observabilité centralisée |

> En pratique : **Router** pour fiabiliser une appli ; **Proxy** quand plusieurs applications/équipes partagent l'accès aux LLM (gouvernance, coûts).

## Points clés

- **Router** (dans le code) : load balancing, **fallbacks** auto, retries, rate limiting sur un groupe de modèles.
- **Proxy** (serveur) : passerelle OpenAI unique devant tous les fournisseurs.
- Proxy → **clés virtuelles**, **budgets**, **observabilité** centralisée, un seul point de bascule.
- Router pour une appli ; Proxy pour **plusieurs** applis/équipes.

## Liens

- [[Appeler des LLM avec LiteLLM (bases)]] · [[Async & streaming (LiteLLM)]]
- [[Logging (tracer son application)]] · [[Servir à l'échelle (vLLM & SGLang)]]
- [[🤖 IA (MOC)]]
