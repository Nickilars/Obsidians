---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - prompt-engineering
  - fondamentaux
---
# Le prompt engineering (bases)

## À quoi ça sert

Le <mark style="background: #ADCCFFA6;">prompt engineering</mark> est l'art de **formuler ses instructions** pour obtenir la meilleure réponse d'un LLM. À modèle égal, un bon prompt change radicalement le résultat. Ce n'est pas magique : ce sont surtout des principes de **clarté**.

## Les rôles d'un prompt

La plupart des LLM distinguent trois rôles dans une conversation :

| Rôle | Contenu |
|---|---|
| **system** | les **instructions générales** : qui est l'assistant, ton, contraintes, format |
| **user** | la demande de l'utilisateur |
| **assistant** | les réponses du modèle (l'historique) |

```text
system : Tu es un assistant juridique. Réponds en français, de façon concise,
         et signale toujours quand une question dépasse ton périmètre.
user   : Résume-moi ce contrat en 3 points.
```

> Le **system prompt** est puissant : il cadre tout l'échange. C'est là qu'on met le rôle, le ton et les règles durables.

## Les 5 principes d'un bon prompt

### 1. Être spécifique

| Vague | Précis |
|---|---|
| « parle-moi des chiens » | « liste 5 races de chiens adaptées à un appartement, avec une phrase chacune » |

### 2. Donner du contexte

Le modèle ne sait que ce que tu lui donnes. Fournis les éléments nécessaires (données, public visé, contraintes).

```text
Public : débutants en informatique.
Explique ce qu'est une API en 3 phrases simples, sans jargon.
```

### 3. Spécifier le format de sortie

Demande explicitement la forme voulue : liste, tableau, JSON, longueur…

```text
Réponds uniquement avec un objet JSON : {"résumé": "...", "mots_clés": [...]}
```

### 4. Montrer des exemples (zero-shot vs few-shot)

- **Zero-shot** : tu demandes sans exemple.
- **Few-shot** : tu donnes **quelques exemples** entrée→sortie. Le modèle imite le motif — très efficace pour un format précis.

```text
Classe le sentiment (positif/négatif).
Exemple : "J'adore ce produit" -> positif
Exemple : "Service décevant"   -> négatif
Texte : "Livraison rapide et soignée" ->
```

### 5. Découper la tâche

Pour une tâche complexe, demande des **étapes** plutôt qu'un bloc monolithique (« d'abord résume, puis traduis le résumé »).

## La structure qui marche

Un prompt clair suit souvent cet ordre :

```
[Rôle/contexte]  Tu es un expert en cybersécurité.
[Tâche]          Analyse le log ci-dessous et identifie les anomalies.
[Données]        <<< log >>>
[Format]         Réponds en tableau : horodatage | type | gravité.
[Contraintes]    Maximum 10 lignes. En français.
```

> [!tip] Sépare visuellement les sections
> Utilise des délimiteurs (`###`, `"""`, balises `<doc>...</doc>`) pour distinguer instructions et données. Le modèle s'y retrouve mieux, surtout avec de longs textes.

## Itérer

Le premier prompt est rarement parfait. Observe la réponse, **ajuste** (plus de contexte ? format plus strict ? exemple ?), recommence. C'est un dialogue. (Le même réflexe que pour piloter [[Prompting & workflow réel|Claude Code]].)

## Points clés

- Cadrer le rôle/ton/règles dans le **system prompt**.
- 5 principes : **spécifique**, **du contexte**, **format explicite**, **exemples (few-shot)**, **découper**.
- **Few-shot** = donner des exemples entrée→sortie pour imposer un motif.
- Séparer instructions et données avec des **délimiteurs**.
- **Itérer** : observer → ajuster → recommencer.

## Liens

- [[Prompt engineering avancé]] · [[Paramètres de génération (température, top-p)]]
- [[Prompting & workflow réel]] (appliqué à Claude Code)
- [[🤖 IA (MOC)]]
