---
created: 23.06.2026 | 12:15
tags:
  - ia
  - llm
  - litellm
  - python
---
# Appeler des LLM avec LiteLLM (bases)

## Le problème : une API différente par fournisseur

Chaque fournisseur (OpenAI, Anthropic, Mistral, ton [[Ollama (prise en main)|Ollama]] local…) a sa propre bibliothèque, ses noms de paramètres, son format de réponse. Changer de modèle = réécrire du code.

<mark style="background: #ADCCFFA6;">LiteLLM</mark> résout ça : **une seule fonction** pour appeler **n'importe quel** fournisseur, au **format OpenAI**. Tu changes de modèle en changeant **une chaîne de caractères**.

> C'est l'aboutissement du « [[Servir à l'échelle (vLLM & SGLang)|tout est OpenAI-compatible]] » : LiteLLM normalise même les fournisseurs qui ne le sont pas, et te donne une interface unique.

Installation :

```bash
pip install litellm        # ou : uv add litellm
```

## L'appel de base : `completion()`

Identique au format des [[Le prompt engineering (bases)|messages]] (rôles `system`/`user`) vu précédemment :

```python
from litellm import completion

reponse = completion(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "Tu es un assistant concis."},
        {"role": "user", "content": "Explique LiteLLM en une phrase."},
    ],
)
print(reponse.choices[0].message.content)
```

La réponse est **toujours** au format OpenAI (`reponse.choices[0].message.content`), quel que soit le fournisseur.

## Changer de fournisseur = changer le `model`

C'est tout l'intérêt. Le préfixe indique le fournisseur :

```python
completion(model="gpt-4o-mini", messages=msgs)                  # OpenAI
completion(model="anthropic/claude-opus-4-8", messages=msgs)    # Anthropic
completion(model="mistral/mistral-large-latest", messages=msgs) # Mistral
completion(model="ollama/llama3.2", messages=msgs)              # Ollama LOCAL
completion(model="gemini/gemini-2.0-flash", messages=msgs)      # Google
```

> [!tip] Le même code en local et en prod
> Tu prototypes avec `ollama/llama3.2` (gratuit, local), puis tu bascules vers un modèle distant **en changeant juste la chaîne** — zéro autre modification. Idéal pour développer hors-ligne puis déployer.

## Les clés d'API (variables d'environnement)

LiteLLM lit les clés depuis l'environnement, par convention :

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
export MISTRAL_API_KEY="..."
```

> [!danger] Jamais de clé en dur dans le code
> Mets les clés dans des **variables d'environnement** (ou un fichier `.env` chargé via `python-dotenv`), et ajoute `.env` au [[Créer un dépôt & .gitignore|.gitignore]]. Une clé committée = clé compromise.

```python
from dotenv import load_dotenv
load_dotenv()   # charge le .env -> les clés sont dispo pour LiteLLM
```

## Les paramètres usuels

Les mêmes [[Paramètres de génération (température, top-p)|paramètres]] qu'ailleurs, normalisés :

```python
completion(
    model="gpt-4o-mini",
    messages=msgs,
    temperature=0.2,
    max_tokens=500,
    timeout=30,            # comme pour [[Requests (HTTP & API)|requests]]
)
```

## Lire les infos de la réponse

```python
r = completion(model="gpt-4o-mini", messages=msgs)
r.choices[0].message.content      # le texte
r.usage.prompt_tokens             # tokens en entrée
r.usage.completion_tokens         # tokens générés
r.usage.total_tokens              # total (sert à estimer le coût)
```

> Le décompte en **[[Anatomie d'un LLM|tokens]]** est standardisé → tu peux suivre la consommation quel que soit le fournisseur.

## Points clés

- LiteLLM = **une API unique** (format OpenAI) vers 100+ fournisseurs, locaux ou distants.
- `completion(model="fournisseur/modèle", messages=[...])` ; réponse toujours en format OpenAI.
- **Changer de modèle = changer la chaîne `model`** (proto local → prod distant sans réécrire).
- Clés via **variables d'environnement / `.env`** (jamais en dur, `.gitignore`).
- `usage.total_tokens` pour suivre la consommation.

## Liens

- [[Embeddings avec LiteLLM]] · [[Async & streaming (LiteLLM)]] · [[Router & Proxy LiteLLM]]
- [[Ollama (prise en main)]] · [[Paramètres de génération (température, top-p)]] · [[Requests (HTTP & API)]]
- [[🤖 IA (MOC)]]
