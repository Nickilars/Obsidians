---
created: 22.06.2026 | 13:52
tags:
  - claude-code
  - cheatsheet
---
# 📋 Claude Code — Cheat Sheet

> Mémo. Détails : [[⚡ Claude Code (MOC)]].

## Installation & lancement

```bash
npm install -g @anthropic-ai/claude-code
claude --version
cd mon-projet && claude        # session dans le dossier courant
```

## Commandes de session

```
/help        aide
/clear       réinitialiser le contexte
/init        générer CLAUDE.md
/config      réglages
/model       changer de modèle (Opus/Sonnet/Haiku)
! <cmd>      exécuter une commande shell
Shift+Tab    basculer en MODE PLAN
Échap        interrompre Claude
```

## MCP (outils externes)

```bash
claude mcp add <nom> -- <commande>
claude mcp list
```

## Fichiers de configuration

```
~/.claude/CLAUDE.md            mémoire GLOBALE (tous projets)
./CLAUDE.md                    mémoire PROJET (versionnée)
./CLAUDE.local.md              mémoire perso (gitignore)
~/.claude/settings.json        config globale
./.claude/settings.json        config projet
./.claude/settings.local.json  config perso (gitignore)
./.claude/agents/              subagents personnalisés
```

## Exemple settings.json

```json
{
  "permissions": {
    "allow": ["Bash(pytest *)", "Bash(ruff *)"],
    "deny": ["Bash(rm -rf *)"]
  },
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command", "command": "ruff format ." }]
    }]
  }
}
```

## Quelle brique pour quoi ?

```
settings.json  -> permissions, env, modèle
CLAUDE.md      -> contexte durable du projet (chargé toujours)
rule           -> consigne limitée à certains fichiers
skill          -> procédure réutilisable « comment faire X »
hook           -> automatisation GARANTIE sur événement
MCP            -> brancher un outil/service externe
subagent       -> déléguer une sous-tâche (contexte isolé / parallèle)
```

## Réflexe workflow

```
Prompt précis (contexte + critère de réussite + contraintes)
   -> Mode plan (Shift+Tab) pour tâche non triviale
   -> valider le plan
   -> lire les diffs
   -> faire lancer tests/lint  (preuve avant « fini »)
```
