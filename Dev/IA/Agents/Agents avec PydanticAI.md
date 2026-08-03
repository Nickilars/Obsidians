---
created: 23.06.2026 | 13:15
tags:
  - ia
  - llm
  - agents
  - pydanticai
---
# Agents avec PydanticAI

## Pourquoi PydanticAI

<mark style="background: #ADCCFFA6;">PydanticAI</mark> est un framework d'agents conçu par l'équipe de **Pydantic**, dans l'esprit « pythonique et typé ». Son atout : des agents **fiables** grâce aux **types** (validation des entrées/sorties via Pydantic) et une API simple. Bon point d'entrée pour des agents propres en production.

> Si tu connais déjà Pydantic (validation de données par classes typées), tu es chez toi. Il s'appuie aussi sur les mêmes [[Manipuler des données JSON|schémas]] que les [[Ollama avancé (outils, JSON, vision)|sorties structurées]].

Installation :

```bash
pip install pydantic-ai        # ou : uv add pydantic-ai
```

## Un agent minimal

```python
from pydantic_ai import Agent

agent = Agent(
    "openai:gpt-4o-mini",                 # le modèle
    system_prompt="Tu es un assistant concis, en français.",
)

resultat = agent.run_sync("Quelle est la capitale de la Suisse ?")
print(resultat.output)        # "Berne."
```

## Ajouter des outils

Un outil est une simple **fonction Python décorée**. PydanticAI lit la **signature typée** et la **docstring** pour générer le [[Function calling (le mécanisme)|schéma]] automatiquement — pas de JSON à écrire à la main.

```python
from pydantic_ai import Agent

agent = Agent("openai:gpt-4o-mini")

@agent.tool_plain
def meteo(ville: str) -> str:
    """Donne la météo actuelle d'une ville."""
    return f"18°C et ensoleillé à {ville}"

print(agent.run_sync("Quel temps à Genève ?").output)
# L'agent appelle meteo("Genève") tout seul, puis rédige la réponse.
```

> Le **typage** (`ville: str`) et la **docstring** deviennent le schéma de l'outil → le LLM sait quand et comment l'appeler. C'est le [[Function calling (le mécanisme)|function calling]], mais sans la plomberie.

## Sorties structurées et typées

On peut **garantir** la forme de la réponse avec un type Pydantic — l'agent renvoie un objet validé, pas du texte à parser.

```python
from pydantic import BaseModel
from pydantic_ai import Agent

class Meteo(BaseModel):
    ville: str
    temperature: int
    condition: str

agent = Agent("openai:gpt-4o-mini", output_type=Meteo)
r = agent.run_sync("Météo à Genève : 18°C, ensoleillé")
print(r.output.temperature)   # 18  (un int validé, pas une chaîne)
```

## Les dépendances (injection)

PydanticAI permet de **passer des dépendances** (connexion DB, client HTTP, utilisateur courant) aux outils de façon typée — pratique pour des agents qui interrogent **tes** systèmes.

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    db: object               # ex. une session SQLAlchemy

agent = Agent("openai:gpt-4o-mini", deps_type=Deps)

@agent.tool
def chercher_client(ctx: RunContext[Deps], nom: str) -> str:
    """Cherche un client en base."""
    return ctx.deps.db.get(nom)     # accès typé aux dépendances
```

## Async, streaming, observabilité

- `await agent.run(...)` pour l'[[Async & streaming (LiteLLM)|async]] ; `agent.run_stream(...)` pour le streaming.
- Intégration native avec **Logfire** (observabilité) pour tracer les étapes de l'agent.

## Points clés

- PydanticAI = agents **typés et fiables**, API simple ; idéal si tu aimes Pydantic.
- Outil = **fonction décorée** (`@agent.tool`) ; signature + docstring → schéma auto.
- `output_type=ModèlePydantic` → réponse **validée** (objet typé, pas du texte).
- **Injection de dépendances** typée (DB, clients) dans les outils.
- Async, streaming et observabilité (Logfire) intégrés.

## Liens

- [[Function calling (le mécanisme)]] · [[Frameworks d'agents (panorama)]] · [[Orchestrer avec LangGraph]]
- [[Manipuler des données JSON]] · [[POO - Les bases]]
- [[🤖 IA (MOC)]]
