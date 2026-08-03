---
created: 23.06.2026 | 13:15
tags:
  - ia
  - llm
  - agents
  - memoire
---
# Mémoire des agents

## Le problème : un LLM n'a pas de mémoire

Rappel : un LLM est **sans état**. Entre deux appels, il **oublie tout** — il ne « voit » que ce qui est dans sa [[Anatomie d'un LLM|fenêtre de contexte]] à l'instant T. Pour qu'un [[Qu'est-ce qu'un agent LLM|agent]] tienne une conversation ou se souvienne de faits, **c'est à toi** d'organiser sa mémoire.

## Deux types de mémoire

| Type | C'est quoi | Stockage |
|---|---|---|
| **Court terme** | l'échange en cours (les messages de la conversation) | dans le **contexte** (la liste de messages) |
| **Long terme** | des faits qui persistent entre les sessions | dans une **base** (vectorielle ou classique) |

### Mémoire court terme = l'historique des messages

La plus simple : on **réinjecte** tout l'historique à chaque appel.

```python
messages = [{"role": "system", "content": "..."}]
messages.append({"role": "user", "content": "Je m'appelle Nicolas."})
# ... réponse ...
messages.append({"role": "user", "content": "Comment je m'appelle ?"})
# le LLM "se souvient" car TOUT l'historique est dans messages
```

> [!warning] Le contexte se remplit (et coûte)
> À chaque tour, l'historique grossit → plus de [[Anatomie d'un LLM|tokens]], plus cher, et un jour ça **dépasse la fenêtre de contexte**. Il faut une stratégie de gestion.

## Gérer un historique qui grandit

| Stratégie | Principe |
|---|---|
| **Fenêtre glissante** | ne garder que les N derniers messages |
| **Résumé (summarization)** | un LLM résume les vieux messages en quelques lignes, qu'on garde à la place |
| **Hybride** | résumé du passé + N derniers messages en clair |

## Mémoire long terme = se souvenir entre les sessions

Pour qu'un agent retienne des faits **durablement** (préférences, infos clés), on les **stocke à l'extérieur** et on les **réinjecte** quand c'est pertinent. Le plus courant : une [[Bases de données vectorielles|base vectorielle]].

```
À retenir → embedding → stocké dans la base vectorielle
Nouvelle question → on recherche les souvenirs PERTINENTS → on les ajoute au contexte
```

> C'est exactement le mécanisme du [[Introduction au RAG|RAG]], appliqué aux **souvenirs** de l'agent plutôt qu'à des documents. La mémoire long terme d'un agent = un RAG sur son propre vécu.

## Quoi mémoriser (et quoi oublier)

- **Mémoriser** : préférences stables, faits sur l'utilisateur, décisions, résultats coûteux à recalculer.
- **Ne pas tout garder** : le bruit dégrade la pertinence. Mieux vaut **peu de souvenirs utiles** que tout l'historique.

## Dans les frameworks

- **[[Orchestrer avec LangGraph|LangGraph]]** : la **persistance/checkpoints** sert de mémoire (l'état est sauvegardé et rechargé).
- **[[Agents avec PydanticAI|PydanticAI]]** : on passe l'historique via le contexte ; la mémoire long terme se branche via les dépendances (une base).
- Des libs dédiées (ex. Mem0) gèrent une mémoire long terme « prête à l'emploi ».

## Points clés

- Un LLM est **sans état** : la mémoire est **ton** travail (autour du modèle).
- **Court terme** = historique des messages dans le contexte → grossit, coûte, sature.
- Gérer la taille : **fenêtre glissante**, **résumé**, ou hybride.
- **Long terme** = stocker des faits dans une base (souvent **vectorielle**) et les réinjecter → c'est du **RAG sur les souvenirs**.
- Mémoriser **peu mais utile** ; le bruit nuit à la pertinence.

## Liens

- [[Qu'est-ce qu'un agent LLM]] · [[Anatomie d'un LLM]] · [[Bases de données vectorielles]] · [[Introduction au RAG]]
- [[Orchestrer avec LangGraph]]
- [[🤖 IA (MOC)]]
