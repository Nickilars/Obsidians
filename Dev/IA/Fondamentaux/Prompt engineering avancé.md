---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - prompt-engineering
  - avance
---
# Prompt engineering avancé

Au-delà des [[Le prompt engineering (bases)|bases]], des techniques qui améliorent nettement le **raisonnement** et la **fiabilité** des réponses.

## Chain-of-Thought (raisonnement pas à pas)

Demander au modèle de **réfléchir étape par étape** avant de conclure améliore fortement les tâches de logique, maths et analyse. En déroulant son raisonnement, il fait moins d'erreurs.

```text
Question : un train parcourt 240 km en 3 h, puis 180 km en 2 h. Vitesse moyenne ?
Raisonne étape par étape avant de donner la réponse finale.
```

> Pourquoi ça marche : forcé de produire les étapes intermédiaires (qui deviennent du contexte), le modèle « pose son calcul » au lieu de deviner d'un coup. Variante express : ajouter *« Réfléchis étape par étape. »*

## Décomposition (prompt chaining)

Enchaîner **plusieurs prompts**, chacun avec une sous-tâche, la sortie de l'un alimentant le suivant. Plus fiable qu'un méga-prompt.

```
1) "Extrais les faits clés de ce texte."        -> faits
2) "À partir de ces faits, rédige un résumé."   -> résumé
3) "Traduis ce résumé en anglais."              -> sortie
```

## Role prompting (assigner un rôle)

Donner un **rôle/persona** oriente le style et la profondeur.

```text
Tu es un relecteur de code senior, exigeant sur la sécurité.
Relis cette fonction et liste les risques par ordre de gravité.
```

## Imposer un format structuré

Pour exploiter la sortie **par programme**, exiger un format strict (souvent du [[Manipuler des données JSON|JSON]]).

```text
Réponds UNIQUEMENT avec ce JSON, sans texte autour :
{"niveau_risque": "faible|moyen|élevé", "raisons": ["..."]}
```

> [!tip] Sorties structurées « garanties »
> Beaucoup d'outils proposent un mode **structured output** / **JSON mode** qui *force* le modèle à produire un JSON valide conforme à un schéma. Plus fiable que de l'espérer via le seul prompt — on le verra dans les sections pratiques (Ollama, LiteLLM).

## Few-shot avancé : la qualité des exemples

Quelques exemples **bien choisis** (couvrant les cas limites, format homogène) valent mieux que beaucoup d'exemples bâclés. Veille à ce qu'ils soient **représentatifs** et **cohérents** entre eux.

## Donner une porte de sortie

Réduire les [[Découvrir l'IA générative|hallucinations]] en **autorisant l'ignorance** :

```text
Réponds uniquement à partir du contexte fourni.
Si l'information n'y figure pas, réponds exactement : "Information non disponible".
```

C'est un principe central du **RAG** (ancrer les réponses dans des sources) → future section.

## Anti-patterns à éviter

| À éviter | Pourquoi |
|---|---|
| Instructions contradictoires | le modèle en privilégie une au hasard |
| Tout empiler dans un seul prompt géant | mieux vaut **décomposer** |
| Négations vagues (« ne sois pas trop long ») | préférer une **consigne positive** chiffrée (« max 100 mots ») |
| Supposer un savoir implicite | **donner** le contexte nécessaire |

## Points clés

- **Chain-of-thought** : « raisonne étape par étape » → meilleure logique.
- **Décomposer** en une chaîne de prompts > un méga-prompt.
- **Role prompting** pour cadrer style/expertise.
- **Format strict** (JSON) + idéalement un mode *structured output* pour exploiter la sortie.
- Autoriser « je ne sais pas » pour limiter les **hallucinations** (base du RAG).
- Consignes **positives et chiffrées**, pas de contradictions.

## Liens

- [[Le prompt engineering (bases)]] · [[Découvrir l'IA générative]]
- [[Manipuler des données JSON]]
- [[🤖 IA (MOC)]]
