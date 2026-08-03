---
created: 23.06.2026 | 13:15
tags:
  - ia
  - llm
  - agents
  - introduction
---
# Qu'est-ce qu'un agent LLM

## D'un LLM qui répond à un agent qui agit

Un LLM « nu » ne fait qu'**une** chose : transformer un prompt en texte. Un <mark style="background: #ADCCFFA6;">agent</mark> ajoute autour du LLM une **boucle** qui lui permet de **décider d'actions**, de les **exécuter** (via des outils) et de **réagir au résultat** — jusqu'à atteindre un objectif.

> Différence clé : un LLM **répond** ; un agent **poursuit un but** en plusieurs étapes, en utilisant des outils et en s'adaptant aux résultats. Claude Code est un agent : il lit des fichiers, lance des commandes, observe, recommence.

## La boucle agentique

Le cœur d'un agent est une boucle **raisonner → agir → observer**, répétée jusqu'à la réponse finale.

```
        ┌───────────────────────────────────────────┐
        ▼                                           │
 [LLM raisonne] → décide : répondre OU appeler un outil
        │                              │
   réponse finale            [exécuter l'outil] → [observer le résultat]
        ▼                              └───────────► (réinjecté au LLM)
      STOP
```

1. Le LLM **réfléchit** à l'étape suivante.
2. Soit il **répond** (fini), soit il **appelle un outil** (avec des arguments).
3. On **exécute** l'outil, on lui **renvoie** le résultat (*observation*).
4. Il intègre l'observation et **recommence** — jusqu'à la réponse finale.

C'est exactement le cycle du [[Function calling (le mécanisme)|function calling]], mis en boucle.

## ReAct : raisonner + agir

Le motif le plus courant s'appelle <mark style="background: #FF5582A6;">ReAct</mark> (*Reasoning + Acting*) : le LLM alterne **pensée** (« pour répondre, j'ai besoin de la météo ») et **action** (appeler l'outil météo). Le [[Prompt engineering avancé|raisonnement explicite]] guide le choix des outils.

## Les 3 ingrédients d'un agent

| Ingrédient | Rôle |
|---|---|
| **Le LLM** (le « cerveau ») | raisonne et décide → un modèle capable de [[Function calling (le mécanisme)|tool calling]] |
| **Les outils** | ce que l'agent peut *faire* : recherche web, calcul, API, requête SQL, exécuter du code |
| **La mémoire** | ce qu'il retient (l'échange en cours, et parfois plus) → [[Mémoire des agents]] |

À cela s'ajoute souvent une **orchestration** (qui gère la boucle, les étapes, plusieurs agents) → [[Frameworks d'agents (panorama)]].

## Niveaux d'autonomie

Tous les « agents » ne se valent pas :

| Niveau | Description |
|---|---|
| **Workflow** | enchaînement d'étapes **fixé** par toi (le LLM remplit des trous) |
| **Agent guidé** | le LLM choisit les outils, mais dans un cadre **contraint** |
| **Agent autonome** | le LLM planifie et décide librement, en boucle, jusqu'au but |

> [!tip] Le moins d'autonomie possible
> Plus un agent est autonome, plus il est **puissant** mais **imprévisible et coûteux** (boucles, appels multiples). Bonne pratique : commencer par un **workflow** simple, et n'ajouter de l'autonomie que si la tâche l'exige vraiment.

## Garde-fous (à prévoir dès le départ)

Un agent agit pour de vrai → il faut le **borner** :
- **limite d'itérations** (éviter les boucles infinies) et de coût ;
- **validation humaine** pour les actions sensibles (cf. [[Mode plan, diffs & validations|permissions de Claude Code]]) ;
- **exécution isolée** (sandbox) si l'agent exécute du code ;
- outils en **lecture seule** par défaut quand c'est possible.

## Points clés

- Agent = LLM **+ boucle** raisonner → agir (outils) → observer, jusqu'au but.
- Motif **ReAct** : alterner raisonnement et actions.
- 3 ingrédients : **LLM** (capable de tool calling) + **outils** + **mémoire** (+ orchestration).
- Autonomie graduée : **workflow** < agent guidé < agent autonome → préférer le **minimum** nécessaire.
- Prévoir des **garde-fous** : limite d'itérations, validation humaine, sandbox.

## Liens

- [[Function calling (le mécanisme)]] · [[Frameworks d'agents (panorama)]] · [[Mémoire des agents]]
- [[MCP & subagents]] · [[Prompt engineering avancé]] · [[Mode plan, diffs & validations]]
- [[🤖 IA (MOC)]]
