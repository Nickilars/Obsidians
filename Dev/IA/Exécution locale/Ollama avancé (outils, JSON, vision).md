---
created: 23.06.2026 | 11:45
tags:
  - ia
  - llm
  - ollama
  - tool-calling
  - local
---
# Ollama avancé : sorties JSON, outils, vision

Au-delà du [[Ollama (prise en main)|chat de base]], trois capacités qui transforment un LLM local en brique applicative.

## 1. Sorties structurées (JSON garanti)

Pour exploiter une réponse **par programme**, on veut un JSON **valide et conforme** — pas du texte à parser à la main. Ollama peut **forcer** le format de sortie via un schéma.

```python
from openai import OpenAI
from pydantic import BaseModel

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

class Personne(BaseModel):
    nom: str
    age: int
    ville: str

resp = client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "Alice, 30 ans, vit à Genève."}],
    response_format={"type": "json_schema", "json_schema": {
        "name": "personne", "schema": Personne.model_json_schema()}},
)
data = Personne.model_validate_json(resp.choices[0].message.content)
print(data.ville)   # Genève
```

> [!tip] Pourquoi un schéma plutôt qu'un prompt « réponds en JSON »
> Demander gentiment du JSON dans le prompt **échoue parfois** (texte autour, virgule oubliée). Le mode structuré **contraint** la génération à respecter le schéma → fiable pour de la prod. C'est l'application concrète du principe vu en [[Prompt engineering avancé]]. Schémas définis avec [[Manipuler des données JSON|Pydantic]].

## 2. Tool calling (function calling)

Le <mark style="background: #ADCCFFA6;">tool calling</mark> permet au modèle de **demander l'exécution d'une fonction** que tu fournis (consulter la météo, interroger une base, faire un calcul). Le modèle ne « sait » rien faire lui-même : il **décide** quand appeler l'outil et avec quels arguments ; **toi** tu l'exécutes et lui renvoies le résultat.

```python
tools = [{
    "type": "function",
    "function": {
        "name": "meteo",
        "description": "Donne la météo d'une ville",
        "parameters": {
            "type": "object",
            "properties": {"ville": {"type": "string"}},
            "required": ["ville"],
        },
    },
}]

resp = client.chat.completions.create(
    model="llama3.2", tools=tools,
    messages=[{"role": "user", "content": "Quel temps à Genève ?"}],
)
appel = resp.choices[0].message.tool_calls[0]
print(appel.function.name)       # "meteo"
print(appel.function.arguments)  # '{"ville": "Genève"}'
# -> à toi d'exécuter meteo("Genève"), puis de renvoyer le résultat au modèle
```

Le cycle : **le modèle demande → tu exécutes → tu renvoies le résultat → le modèle rédige la réponse finale**. C'est le mécanisme **fondateur des [[🤖 IA (MOC)|agents]]** (sous-thème E).

> ⚠️ Tous les modèles ne savent pas appeler des outils — il faut un modèle entraîné pour (la plupart des modèles récents « instruct » le font).

## 3. Vision (modèles multimodaux)

Certains modèles acceptent des **images** en entrée (décrire, lire un texte, analyser un graphique). Il faut un modèle **multimodal** (ex. variantes « vision » de Llama, Qwen-VL, LLaVA…).

```python
import base64
img = base64.b64encode(open("photo.jpg", "rb").read()).decode()

resp = client.chat.completions.create(
    model="llama3.2-vision",
    messages=[{"role": "user", "content": [
        {"type": "text", "text": "Que vois-tu sur cette image ?"},
        {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{img}"}},
    ]}],
)
print(resp.choices[0].message.content)
```

## Points clés

- **Sorties structurées** : fournir un **schéma** (Pydantic) force un JSON valide → fiable pour la prod.
- **Tool calling** : le modèle **décide** d'appeler une fonction et fournit les arguments ; **toi** tu l'exécutes → base des **agents**.
- **Vision** : entrée image possible avec un modèle **multimodal** dédié.
- Tout passe par l'API OpenAI-compatible → mêmes patterns que les fournisseurs distants.

## Liens

- [[Ollama (prise en main)]] · [[Prompt engineering avancé]] · [[Manipuler des données JSON]]
- [[🤖 IA (MOC)]]
