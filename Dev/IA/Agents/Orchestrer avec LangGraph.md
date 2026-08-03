---
created: 23.06.2026 | 13:15
tags:
  - ia
  - llm
  - agents
  - langgraph
  - orchestration
---
# Orchestrer avec LangGraph

## Quand on dépasse la simple boucle

Une [[Function calling (le mécanisme)|boucle agentique]] basique suffit pour « LLM ↔ outils ». Mais dès qu'un processus a **plusieurs étapes**, des **branches** (« si X alors… »), des **cycles** (réessayer, valider), ou doit **reprendre** après une pause, il faut une vraie **orchestration**.

<mark style="background: #ADCCFFA6;">LangGraph</mark> modélise l'agent comme un **graphe d'états** : des **nœuds** (étapes) reliés par des **arêtes** (transitions), avec un **état** qui circule. On contrôle explicitement le flux, au lieu de tout laisser au LLM.

> Image : une **machine à états** / un organigramme. Chaque nœud fait une chose, et des règles décident du nœud suivant — y compris revenir en arrière (cycles).

Installation :

```bash
pip install langgraph        # ou : uv add langgraph
```

## Les 3 concepts

| Concept | Rôle |
|---|---|
| **State** | les données qui circulent dans le graphe (messages, résultats intermédiaires) |
| **Node** (nœud) | une étape : appeler le LLM, exécuter un outil, valider… |
| **Edge** (arête) | la transition entre nœuds ; **conditionnelle** pour brancher selon l'état |

## Exemple : la boucle agent ↔ outils, en graphe

```python
from langgraph.graph import StateGraph, END

# 1. Le graphe se construit autour d'un État partagé (ici : la liste des messages)
builder = StateGraph(MonEtat)

# 2. Des nœuds
builder.add_node("agent", appeler_llm)        # le LLM décide
builder.add_node("outils", executer_outils)   # on exécute les outils demandés

# 3. Des arêtes (le flux)
builder.set_entry_point("agent")
builder.add_conditional_edges(
    "agent",
    lambda etat: "outils" if etat.a_un_appel_outil() else END,  # branche
)
builder.add_edge("outils", "agent")           # après les outils -> retour à l'agent (CYCLE)

graphe = builder.compile()
graphe.invoke({"messages": [{"role": "user", "content": "..."}]})
```

> Le **cycle** `agent → outils → agent` est exactement la boucle agentique, mais **explicite et contrôlable** : tu vois et maîtrises chaque transition.

## Ce que LangGraph apporte en plus

| Fonction | Intérêt |
|---|---|
| **Cycles contrôlés** | boucler avec une condition d'arrêt nette (pas de boucle folle) |
| **Branches conditionnelles** | router selon l'état (validation, type de tâche) |
| **Persistance / checkpoints** | sauvegarder l'état → **reprendre** une exécution, mémoire longue |
| **Human-in-the-loop** | **mettre en pause** pour une validation humaine, puis reprendre |
| **Multi-agents** | un nœud peut être… un autre agent → [[Patterns & multi-agents]] |

> [!tip] PydanticAI ou LangGraph ?
> - **[[Agents avec PydanticAI|PydanticAI]]** : un agent qui appelle des outils, simple et typé → la majorité des cas.
> - **LangGraph** : tu as besoin d'un **flux explicite** (branches, cycles, pause/reprise, plusieurs agents). Plus puissant, mais plus verbeux. Ne l'introduis que si la simple boucle ne suffit plus.

## Points clés

- LangGraph = agent comme **graphe d'états** : nœuds (étapes) + arêtes (transitions) + état partagé.
- Permet **branches**, **cycles contrôlés**, **persistance/reprise**, **human-in-the-loop**, multi-agents.
- Le cycle `agent → outils → agent` devient **explicite et maîtrisable**.
- Choisir LangGraph pour les **workflows complexes** ; PydanticAI pour le cas simple.

## Liens

- [[Frameworks d'agents (panorama)]] · [[Agents avec PydanticAI]] · [[Patterns & multi-agents]]
- [[Qu'est-ce qu'un agent LLM]] · [[Mémoire des agents]]
- [[🤖 IA (MOC)]]
