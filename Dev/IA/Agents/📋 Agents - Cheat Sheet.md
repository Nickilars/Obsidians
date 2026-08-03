---
created: 23.06.2026 | 13:15
tags:
  - ia
  - llm
  - agents
  - cheatsheet
---
# 📋 Agents LLM — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🤖 IA (MOC)]].

## Concept → [[Qu'est-ce qu'un agent LLM]]

```
Agent = LLM + boucle : raisonner → agir (outils) → observer → ... → réponse
Motif ReAct : alterner pensée et action
Ingrédients : LLM (tool calling) + outils + mémoire (+ orchestration)
Autonomie : workflow < agent guidé < agent autonome  -> préférer le MINIMUM
Garde-fous : limite d'itérations, validation humaine, sandbox
```

## Function calling → [[Function calling (le mécanisme)]]

```
Le LLM DÉCIDE (nom + args JSON) ; TON code EXÉCUTE et renvoie le résultat.
Cycle : question+outils → demande d'outil → exécution → résultat → réponse finale
Outil = schéma {name, DESCRIPTION, parameters}  (la description guide le choix)
```
```python
tools=[{"type":"function","function":{"name":"meteo",
  "description":"...","parameters":{"type":"object",
  "properties":{"ville":{"type":"string"}},"required":["ville"]}}}]
r = completion(model=..., messages=msgs, tools=tools)
r.choices[0].message.tool_calls[0].function.{name,arguments}
# -> exécuter, puis renvoyer {"role":"tool","tool_call_id":...,"content":résultat}
```

## Frameworks → [[Frameworks d'agents (panorama)]]

```
PydanticAI  -> typé, simple, fiable (cas courant)
LangGraph   -> workflows complexes (branches, cycles, reprise)
smolagents  -> "code agent" (le LLM écrit du code -> sandbox)
LangChain/LlamaIndex -> écosystème, RAG
CrewAI/AutoGen -> multi-agents par rôles
Chainlit    -> UI de chat rapide
⚠️ souvent un simple tool calling suffit (pas de framework)
```

## PydanticAI → [[Agents avec PydanticAI]]

```python
from pydantic_ai import Agent
agent = Agent("openai:gpt-4o-mini", system_prompt="...")

@agent.tool_plain
def meteo(ville: str) -> str:
    """Donne la météo."""        # signature + docstring -> schéma auto
    return "..."

agent.run_sync("...").output
# output_type=ModelePydantic -> sortie validée/typée
# deps_type=... + @agent.tool(ctx) -> injection de dépendances (DB, clients)
# await agent.run(...) / agent.run_stream(...)
```

## LangGraph → [[Orchestrer avec LangGraph]]

```python
from langgraph.graph import StateGraph, END
b = StateGraph(MonEtat)
b.add_node("agent", appeler_llm); b.add_node("outils", executer_outils)
b.set_entry_point("agent")
b.add_conditional_edges("agent", lambda s: "outils" if s.appel() else END)
b.add_edge("outils", "agent")          # cycle
graphe = b.compile(); graphe.invoke({...})
# State + Node + Edge ; cycles, branches, persistance/reprise, human-in-the-loop
```

## Mémoire → [[Mémoire des agents]]

```
LLM = SANS ÉTAT -> la mémoire est ton travail
court terme = historique des messages (grossit, coûte, sature)
  -> fenêtre glissante / résumé / hybride
long terme  = stocker des faits dans une base vectorielle + réinjecter
  = RAG sur les souvenirs ; mémoriser PEU mais UTILE
```

## Patterns & multi-agents → [[Patterns & multi-agents]]

```
mono : ReAct · Plan-and-Execute · Reflection (auto-critique = gros gain) · Tool use
multi : orchestrateur–travailleurs (chef délègue à des spécialistes)
        pipeline · débat/révision · réseau   (CrewAI, AutoGen, LangGraph)
⚠️ commencer par 1 agent ; multi = + coût + complexité
sûreté : sandbox · lecture seule par défaut · validation humaine · limites · moindre privilège
```
