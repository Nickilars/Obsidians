---
created: 22.06.2026 | 13:52
tags:
  - claude-code
  - configuration
  - outils
---
# Settings, rules, skills & hooks

Au-delà du [[Configurer CLAUDE.md|CLAUDE.md]], Claude Code se personnalise avec quatre briques. Voici quand utiliser quoi.

## 1. Settings (`settings.json`) — la configuration

Le fichier `settings.json` règle le **comportement** de Claude Code : permissions, variables d'environnement, modèle, hooks…

| Emplacement | Portée |
|---|---|
| `~/.claude/settings.json` | global (tous tes projets) |
| `.claude/settings.json` | projet (partagé via Git) |
| `.claude/settings.local.json` | projet, **perso** (dans `.gitignore`) |

```json
{
  "permissions": {
    "allow": ["Bash(npm run test:*)", "Bash(ruff *)"],
    "deny": ["Bash(rm -rf *)"]
  }
}
```

Usage typique : **pré-autoriser** des commandes sûres (tests, lint) pour réduire les demandes de permission.

## 2. Rules ciblées — des consignes contextuelles

Là où `CLAUDE.md` est **toujours** chargé, une <mark style="background: #ADCCFFA6;">rule</mark> ne s'applique qu'à un **contexte précis** (certains fichiers/dossiers). Exemple : « dans `src/api/`, toujours valider les entrées avec Pydantic ». Évite de surcharger le `CLAUDE.md` global avec des règles locales.

## 3. Skills — des compétences réutilisables

Une <mark style="background: #ADCCFFA6;">skill</mark> est un mode d'emploi packagé que Claude **charge à la demande** quand la tâche correspond. Elle peut embarquer des instructions, des scripts, des modèles. Idéal pour standardiser une procédure répétée (ex. « créer un nouveau composant selon notre convention »).

> Une skill répond à « **comment** fait-on X ici » ; le `CLAUDE.md` répond à « **quoi** sait-on sur ce projet ».

## 4. Hooks — de l'automatisation déterministe

Un <mark style="background: #FF5582A6;">hook</mark> est une commande **déclenchée automatiquement** par un événement (avant/après une modif de fichier, à la fin d'une réponse…). Contrairement à une consigne (que Claude *peut* suivre), un hook est **exécuté par le système** — donc garanti.

Exemples :
- Lancer `ruff format` **après chaque** écriture de fichier Python.
- Bloquer toute commande contenant `rm -rf`.
- Jouer un son quand Claude a terminé.

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command", "command": "ruff format ." }]
    }]
  }
}
```

> [!tip] Consigne vs hook
> « À partir de maintenant, formate toujours après modif » = un **comportement automatique** → c'est un **hook** (le système l'exécute), pas une simple phrase dans le `CLAUDE.md`.

## Récap : quand utiliser quoi

| Besoin | Brique |
|---|---|
| Régler permissions / modèle / env | **settings.json** |
| Contexte durable du projet | [[Configurer CLAUDE.md|CLAUDE.md]] |
| Consigne limitée à certains fichiers | **rule** ciblée |
| Procédure réutilisable « comment faire X » | **skill** |
| Action automatique garantie sur événement | **hook** |

## Points clés

- **settings.json** : permissions, env, modèle (3 niveaux : global/projet/local).
- **rules** : consignes limitées à un contexte (vs CLAUDE.md toujours chargé).
- **skills** : procédures réutilisables chargées à la demande.
- **hooks** : automatisations **garanties** déclenchées par des événements.

## Liens

- [[Configurer CLAUDE.md]] · [[MCP & subagents]] · [[Mode plan, diffs & validations]]
- [[⚡ Claude Code (MOC)]]
