---
created: 22.06.2026 | 13:52
tags:
  - claude-code
  - ia
  - outils
---
# Claude Code — Installation & prise en main

## Qu'est-ce que Claude Code ?

<mark style="background: #ADCCFFA6;">Claude Code</mark> est un **agent de développement** en ligne de commande, créé par Anthropic. Tu lui décris une tâche en langage naturel ; il lit ton code, le modifie, lance des commandes, exécute des tests — en te demandant validation aux étapes sensibles.

Disponible en **CLI** (terminal), dans le **bureau** (app Mac/Windows), sur le **web** (claude.ai/code) et en **extension IDE** (VS Code, JetBrains).

## Installation

```bash
# via npm (Node.js requis)
npm install -g @anthropic-ai/claude-code

# vérifier
claude --version
```

Au premier lancement, `claude` te demande de t'authentifier (compte Anthropic / Claude).

## Démarrer

```bash
cd mon-projet      # se placer dans le projet
claude             # lance la session interactive dans ce dossier
```

Claude travaille **dans le dossier courant** : il voit tes fichiers, ton historique Git, ta structure.

## Les commandes de session utiles

| Commande | Effet |
|---|---|
| `/help` | aide et liste des commandes |
| `/clear` | repartir d'un contexte vierge |
| `/init` | générer un `CLAUDE.md` pour le projet → [[Configurer CLAUDE.md]] |
| `/config` | réglages (modèle, thème…) |
| `/model` | changer de modèle (Opus, Sonnet, Haiku) |
| `! <commande>` | exécuter une commande shell directement dans la session |
| `Échap` | interrompre Claude en cours de réponse |

## Le premier réflexe : donner du contexte

Plus Claude comprend ton projet, meilleur est le résultat. Au démarrage d'un nouveau projet :

```
/init
```

…génère un fichier [[Configurer CLAUDE.md|CLAUDE.md]] qui décrit ton projet (commandes, conventions) et est **chargé automatiquement** à chaque session.

## Les modèles

| Modèle | Pour |
|---|---|
| **Opus** | tâches complexes, raisonnement, architecture (le plus capable) |
| **Sonnet** | usage quotidien, bon équilibre |
| **Haiku** | tâches simples et rapides, économique |

→ détails dans [[MCP & subagents]] et la doc officielle.

## Points clés

- Claude Code = agent de dev en CLI (aussi desktop/web/IDE).
- `npm install -g @anthropic-ai/claude-code` puis `claude` dans le projet.
- Travaille dans le **dossier courant** (voit code + Git).
- `/init` pour générer le `CLAUDE.md` ; `! cmd` pour le shell ; `Échap` pour interrompre.
- Choisir le modèle selon la complexité (Opus/Sonnet/Haiku).

## Liens

- [[Prompting & workflow réel]] · [[Configurer CLAUDE.md]]
- [[⚡ Claude Code (MOC)]]
