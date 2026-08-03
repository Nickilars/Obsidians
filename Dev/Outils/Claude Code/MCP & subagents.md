---
created: 22.06.2026 | 13:52
tags:
  - claude-code
  - mcp
  - subagents
  - outils
---
# MCP & subagents

Deux mécanismes qui étendent les capacités de Claude Code : **MCP** lui donne de nouveaux outils, les **subagents** lui donnent des « assistants ».

## MCP (Model Context Protocol)

### L'idée

Le <mark style="background: #ADCCFFA6;">MCP</mark> est un **protocole standard** qui connecte Claude à des outils et services externes : une base de données, GitHub, Linear, Figma, un navigateur (Playwright)… Chaque service expose un **serveur MCP** que Claude peut interroger.

> Image : MCP est une **prise universelle**. Au lieu d'une intégration sur mesure par service, tout se branche via le même standard.

### Ajouter un serveur MCP

```bash
claude mcp add <nom> -- <commande pour lancer le serveur>
claude mcp list                 # voir les serveurs configurés
```

Ou via configuration (`.mcp.json` / settings). Une fois branché, les **outils** du serveur deviennent disponibles dans la session (ex. « lis l'issue Linear ABI-42 », « prends une capture de la page avec Playwright »).

### Exemples d'usage

- **GitHub / Linear** : lire/créer des issues et PR depuis la conversation.
- **Base de données** : interroger un schéma, exécuter des requêtes.
- **Playwright** : piloter un vrai navigateur (tester une UI, extraire du contenu).

> [!warning] Sécurité
> Un serveur MCP donne à Claude un **accès réel** à un service. N'ajoute que des serveurs de confiance, et limite leurs permissions (lecture seule quand c'est possible).

## Les subagents

### L'idée

Un <mark style="background: #ADCCFFA6;">subagent</mark> est une **instance de Claude lancée pour une sous-tâche**, avec son **propre contexte** séparé. Il fait son travail, puis ne renvoie que **le résultat** — sans polluer ta conversation principale.

Deux grands intérêts :
- **Paralléliser** : lancer plusieurs subagents sur des tâches indépendantes en même temps.
- **Préserver le contexte** : une recherche large (lire 30 fichiers) se fait dans le contexte du subagent ; tu ne récupères que la conclusion.

### Exemples

- « Explore le code et dis-moi où est gérée l'authentification » → un subagent lit large, te rend une synthèse.
- Revue de code multi-aspects : un subagent par dimension (bugs, sécurité, perf) en parallèle.

### Subagents personnalisés

On peut définir ses propres types de subagents (rôle, outils autorisés, modèle) dans `.claude/agents/`, pour des tâches récurrentes (ex. un agent « relecteur » avec ses consignes).

## MCP ou subagent ?

| Besoin | Mécanisme |
|---|---|
| Connecter Claude à un **service/outil externe** | **MCP** |
| Déléguer une **sous-tâche** dans un contexte isolé / en parallèle | **subagent** |

## Points clés

- **MCP** = protocole standard pour brancher des **outils externes** (GitHub, DB, navigateur…).
- `claude mcp add` pour connecter un serveur ; n'ajouter que du **fiable**.
- **Subagent** = Claude lancé sur une sous-tâche, **contexte isolé**, ne renvoie que le résultat.
- Subagents → parallélisme + préservation du contexte principal.

## Liens

- [[Settings, rules, skills & hooks]] · [[Installation & prise en main]]
- [[⚡ Claude Code (MOC)]]
