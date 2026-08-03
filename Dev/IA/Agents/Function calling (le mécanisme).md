---
created: 23.06.2026 | 13:15
tags:
  - ia
  - llm
  - agents
  - function-calling
---
# Function calling (le mécanisme)

Le <mark style="background: #ADCCFFA6;">function calling</mark> (ou *tool calling*) est la brique qui transforme un LLM en [[Qu'est-ce qu'un agent LLM|agent]]. On l'a entrevu côté [[Ollama avancé (outils, JSON, vision)|Ollama]] ; voici le mécanisme complet et sa mise en boucle.

## L'idée essentielle : le LLM ne fait rien, il *demande*

> [!warning] Le LLM n'exécute PAS les fonctions
> Le modèle ne « lance » aucun code. Il **décide** qu'une fonction serait utile et produit son **nom + arguments** (en JSON). **C'est ton programme** qui exécute la fonction et **renvoie le résultat** au modèle. Cette séparation est cruciale (et c'est aussi ce qui rend les agents sûrs à encadrer).

## Le cycle complet (4 temps)

```
1. Tu fournis la question + la LISTE des outils (nom, description, paramètres)
2. Le LLM répond : "appelle meteo(ville='Genève')"        ← il DÉCIDE
3. TON code exécute meteo("Genève") → "18°C, ensoleillé"   ← TU exécutes
4. Tu renvoies ce résultat au LLM → il rédige la réponse finale en langage naturel
```

## Définir un outil (schéma)

Un outil se décrit par un **schéma** : nom, description (le LLM s'en sert pour décider **quand** l'appeler) et paramètres typés.

```python
tools = [{
    "type": "function",
    "function": {
        "name": "meteo",
        "description": "Donne la météo actuelle d'une ville",
        "parameters": {
            "type": "object",
            "properties": {"ville": {"type": "string", "description": "Nom de la ville"}},
            "required": ["ville"],
        },
    },
}]
```

> [!tip] La description fait tout
> Le LLM choisit l'outil **uniquement** d'après son **nom** et sa **description**. Une description claire et précise (« quand l'utiliser, ce qu'elle attend ») = de bons appels. Vague = mauvais choix d'outil. Soigne-les comme un [[Le prompt engineering (bases)|prompt]].

## La boucle en code (avec [[Appeler des LLM avec LiteLLM (bases)|LiteLLM]])

```python
from litellm import completion
import json

def meteo(ville):                       # l'implémentation réelle
    return f"18°C et ensoleillé à {ville}"

messages = [{"role": "user", "content": "Quel temps fait-il à Genève ?"}]

# 1er appel : le LLM décide
r = completion(model="gpt-4o-mini", messages=messages, tools=tools)
msg = r.choices[0].message

if msg.tool_calls:                      # le LLM veut un outil
    appel = msg.tool_calls[0]
    args = json.loads(appel.function.arguments)
    resultat = meteo(**args)            # 2. TON code exécute

    # 3. on renvoie le résultat au LLM
    messages.append(msg)                                  # la demande d'outil
    messages.append({"role": "tool", "tool_call_id": appel.id,
                     "name": appel.function.name, "content": resultat})

    # 4. 2e appel : le LLM rédige la réponse finale
    final = completion(model="gpt-4o-mini", messages=messages, tools=tools)
    print(final.choices[0].message.content)   # "Il fait 18°C et ensoleillé à Genève."
```

Mettre ce bloc **en boucle** (tant que le LLM demande des outils) = un agent. C'est précisément ce que les [[Frameworks d'agents (panorama)|frameworks]] automatisent.

## Bonnes pratiques

| Pratique | Pourquoi |
|---|---|
| Outils **atomiques** et bien nommés | le LLM choisit mieux |
| **Valider** les arguments reçus | le LLM peut produire des valeurs invalides → vérifier avant d'exécuter |
| Gérer les **erreurs** d'outil | renvoyer l'erreur au LLM pour qu'il s'adapte |
| **Limiter** le nombre/portée des outils | trop d'outils = confusion ; lecture seule par défaut |

## Lien avec MCP

Les outils peuvent être définis **localement** (comme ci-dessus) ou fournis par un **serveur [[MCP & subagents|MCP]]** — un standard pour exposer des outils réutilisables. Le mécanisme de décision du LLM reste le même ; MCP standardise juste **comment** les outils sont branchés (détaillé au sous-thème F).

## Points clés

- Le LLM **décide** (nom + arguments JSON) ; **ton code exécute** et **renvoie le résultat**.
- Cycle : question+outils → demande d'outil → exécution → résultat renvoyé → réponse finale.
- Un outil = **schéma** (nom, **description**, paramètres typés) ; la description guide le choix.
- Mettre ce cycle **en boucle** = un agent.
- Valider les arguments, gérer les erreurs, limiter la portée des outils.

## Liens

- [[Qu'est-ce qu'un agent LLM]] · [[Frameworks d'agents (panorama)]] · [[Ollama avancé (outils, JSON, vision)]]
- [[Appeler des LLM avec LiteLLM (bases)]] · [[MCP & subagents]]
- [[🤖 IA (MOC)]]
