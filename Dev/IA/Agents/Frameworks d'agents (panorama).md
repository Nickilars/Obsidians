---
created: 23.06.2026 | 13:15
tags:
  - ia
  - llm
  - agents
  - frameworks
  - panorama
---
# Frameworks d'agents (panorama)

## Pourquoi un framework ?

Écrire la [[Function calling (le mécanisme)|boucle agentique]] à la main est formateur, mais répétitif et fragile dès qu'on ajoute mémoire, plusieurs outils, gestion d'erreurs, plusieurs agents… Un <mark style="background: #ADCCFFA6;">framework d'agents</mark> fournit ces briques : boucle, outils, mémoire, orchestration, observabilité.

## Les principaux (2026)

| Framework | Philosophie | Idéal pour |
|---|---|---|
| **[[Agents avec PydanticAI|PydanticAI]]** | typé, simple, « pythonique » | agents fiables et **typés**, sorties structurées |
| **[[Orchestrer avec LangGraph|LangGraph]]** | graphe d'états explicite | workflows **complexes**, cycles, contrôle fin |
| **smolagents** (Hugging Face) | minimaliste, « code agents » | agents légers, l'agent **écrit du code** pour agir |
| **LangChain / LlamaIndex** | écosystème très complet | chaînes, intégrations nombreuses, RAG |
| **CrewAI / AutoGen** | multi-agents « rôles » | équipes d'agents qui collaborent |

> Tous reposent sur le **même mécanisme** ([[Function calling (le mécanisme)|function calling]] en boucle) ; ils diffèrent par le niveau d'abstraction et le style.

## Deux styles d'agent

| Style | Comment l'agent agit | Exemple |
|---|---|---|
| **Tool-calling** | le LLM appelle des outils prédéfinis (JSON) | PydanticAI, LangGraph |
| **Code agent** | le LLM **écrit du code** Python qui appelle les outils | smolagents |

> Le « code agent » est souvent plus expressif (l'agent compose des appels, fait des boucles) mais demande une **[[Patterns & multi-agents|sandbox]]** (il exécute du code).

## Comment choisir ?

```
Tu veux des agents simples, typés, fiables ?        -> PydanticAI
Tu as un workflow complexe avec états/cycles ?      -> LangGraph
Tu veux un agent léger qui écrit du code ?          -> smolagents
Tu fais déjà du RAG/chaînes avec l'écosystème ?     -> LangChain / LlamaIndex
Tu orchestres une ÉQUIPE d'agents par rôles ?       -> CrewAI / AutoGen
```

> [!tip] Ne pas surdimensionner
> Pour beaucoup de besoins, un **simple appel avec [[Function calling (le mécanisme)|tool calling]]** suffit (pas de framework). Ajoute un framework quand tu as vraiment besoin d'orchestration, de mémoire structurée ou de plusieurs agents. La complexité d'un agent doit suivre celle du problème.

## Une interface pour discuter avec l'agent : Chainlit

Au-delà de la logique, on veut souvent une **UI de chat** pour tester/démo. **Chainlit** (ou Streamlit/Gradio) crée rapidement une interface conversationnelle en Python, branchée sur ton agent — utile pour itérer et présenter.

## Points clés

- Un framework fournit boucle + outils + mémoire + orchestration (vs tout coder à la main).
- **PydanticAI** (typé/simple), **LangGraph** (workflows complexes), **smolagents** (code agents), **LangChain/LlamaIndex** (écosystème), **CrewAI/AutoGen** (multi-agents).
- Deux styles : **tool-calling** (outils JSON) vs **code agent** (le LLM écrit du code → sandbox).
- Tous reposent sur le **function calling en boucle** ; choisir selon la complexité réelle.
- **Chainlit** pour une UI de chat rapide.

## Liens

- [[Function calling (le mécanisme)]] · [[Agents avec PydanticAI]] · [[Orchestrer avec LangGraph]]
- [[Patterns & multi-agents]]
- [[🤖 IA (MOC)]]
