---
created: 23.06.2026 | 13:15
tags:
  - ia
  - llm
  - agents
  - patterns
  - multi-agents
---
# Patterns & multi-agents

Les **schémas de conception** récurrents pour des agents efficaces, et comment faire **collaborer plusieurs agents**.

## Les patterns d'agent (un seul agent)

| Pattern | Idée | Quand |
|---|---|---|
| **ReAct** | alterner raisonnement et action ([[Qu'est-ce qu'un agent LLM|boucle de base]]) | usage général |
| **Plan-and-Execute** | d'abord **planifier** toutes les étapes, puis les exécuter | tâches longues/multi-étapes |
| **Reflection** | l'agent **critique sa propre sortie** puis la corrige | qualité (code, rédaction) |
| **Tool use** | déléguer aux [[Function calling (le mécanisme)|outils]] ce que le LLM fait mal (calcul, données) | factualité, accès au monde réel |

> [!tip] Reflection : le gain qualité le plus simple
> Faire **relire et corriger** sa réponse par l'agent (« critique ce résultat, puis améliore-le ») élève nettement la qualité, surtout pour le code et l'analyse. C'est l'équivalent agentique du « relire avant de livrer ».

## Le multi-agents : plusieurs spécialistes

Plutôt qu'un seul agent « à tout faire », on compose **plusieurs agents spécialisés** qui collaborent. Chacun a un **rôle**, des **outils** et un **prompt** ciblés.

### Le pattern orchestrateur–travailleurs (le plus courant)

```
          ┌──────────────┐
          │ Orchestrateur│  découpe la tâche, répartit, agrège
          └──────┬───────┘
        ┌────────┼────────┐
        ▼        ▼        ▼
   [Agent A] [Agent B] [Agent C]   spécialistes (recherche, code, rédaction)
```

Un agent **chef** décompose le but, délègue des sous-tâches à des agents **spécialisés**, puis **assemble** leurs résultats. (C'est l'idée des [[MCP & subagents|subagents de Claude Code]] : un contexte isolé par sous-tâche.)

### Autres topologies

| Topologie | Idée |
|---|---|
| **Pipeline** | les agents se passent le relais en chaîne (A → B → C) |
| **Débat / révision** | un agent produit, un autre **critique**, on itère |
| **Réseau** | les agents communiquent librement (plus puissant, plus dur à maîtriser) |

Frameworks orientés multi-agents : **CrewAI**, **AutoGen** ([[Frameworks d'agents (panorama)|panorama]]) ; **LangGraph** peut aussi en orchestrer (un nœud = un agent).

> [!warning] Le multi-agents n'est pas gratuit
> Plus d'agents = plus d'appels (coût, latence) et plus de complexité/bugs. **Commence par un seul agent.** Passe au multi-agents seulement si des **rôles vraiment distincts** ou la **parallélisation** le justifient.

## La sûreté : sandbox & garde-fous

Un agent qui **exécute du code** ou des actions réelles doit être **isolé** :

- **Sandbox** : exécuter le code dans un conteneur/VM jetable, sans accès au système hôte ni au réseau sensible.
- **Outils en lecture seule** par défaut ; **validation humaine** pour les actions destructrices ([[Mode plan, diffs & validations|comme Claude Code]]).
- **Limites** : nombre d'itérations, budget, temps max.
- **Moindre privilège** : ne donner que les outils strictement nécessaires.

## Points clés

- Patterns mono-agent : **ReAct**, **Plan-and-Execute**, **Reflection** (auto-critique = gros gain qualité), **Tool use**.
- **Multi-agents** : des spécialistes qui collaborent ; pattern courant = **orchestrateur–travailleurs**.
- Topologies : pipeline, débat/révision, réseau. Frameworks : CrewAI, AutoGen, LangGraph.
- **Commencer simple** (1 agent) ; le multi-agents ajoute coût et complexité.
- Sûreté : **sandbox**, lecture seule par défaut, validation humaine, limites, moindre privilège.

## Liens

- [[Qu'est-ce qu'un agent LLM]] · [[Frameworks d'agents (panorama)]] · [[Orchestrer avec LangGraph]] · [[Mémoire des agents]]
- [[MCP & subagents]] · [[Mode plan, diffs & validations]]
- [[🤖 IA (MOC)]]
