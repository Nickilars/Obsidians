---
created: 22.06.2026 | 13:52
tags:
  - claude-code
  - configuration
  - outils
---
# Configurer CLAUDE.md

## À quoi sert le fichier `CLAUDE.md`

<mark style="background: #ADCCFFA6;">CLAUDE.md</mark> est un fichier de **mémoire de projet** : Claude Code le lit **automatiquement** au début de chaque session. Tu y mets les informations durables sur ton projet, pour ne pas avoir à les répéter dans chaque prompt.

> Image : c'est le « manuel d'accueil » que tu donnes à un nouveau collègue. Une fois écrit, tout le monde (toi, Claude) part avec le même contexte.

## Le générer

```bash
claude
> /init
```

`/init` analyse ton projet et propose un `CLAUDE.md` de départ (structure, commandes détectées). Tu l'ajustes ensuite à la main.

## Que mettre dedans

Le **stable et utile**, pas le contenu jetable :

```markdown
# Projet — API de facturation

## Commandes
- Lancer : `uv run python -m app`
- Tests : `pytest`
- Lint : `ruff check . --fix && ruff format .`

## Conventions
- Python 3.12, type hints partout.
- Commits au format Conventional Commits.
- Pas de logique métier dans les routes : tout dans `services/`.

## Architecture
- `api/`     : routes FastAPI
- `services/`: logique métier
- `models/`  : schémas Pydantic

## À ne pas faire
- Ne jamais committer `.env`.
- Ne pas modifier les migrations déjà appliquées.
```

> [!tip] Bonnes pratiques de contenu
> - **Court et précis** : c'est chargé à chaque session, évite le roman.
> - Les **commandes exactes** (build, test, lint) : c'est le plus rentable.
> - Les **interdits** (« ne touche jamais à X ») sont très utiles.
> - Mets-le à jour quand le projet évolue.

## Les niveaux de mémoire

| Fichier | Portée |
|---|---|
| `CLAUDE.md` (racine du projet) | partagé via Git avec l'équipe |
| `CLAUDE.local.md` | tes notes perso (à mettre dans `.gitignore`) |
| `~/.claude/CLAUDE.md` | **global** : tes préférences pour **tous** tes projets |

Le fichier de projet **complète** le global ; les instructions s'additionnent.

## Différence avec les rules ciblées

`CLAUDE.md` = contexte **toujours** chargé. Pour des règles qui ne s'appliquent qu'à certains fichiers/dossiers, on utilise des **rules ciblées** → voir [[Settings, rules, skills & hooks]].

## Points clés

- `CLAUDE.md` = mémoire de projet **chargée automatiquement** chaque session.
- `/init` pour le générer, puis ajuster.
- Y mettre : commandes exactes, conventions, architecture, interdits.
- Court et à jour > exhaustif.
- 3 niveaux : projet (`CLAUDE.md`), perso (`CLAUDE.local.md`), global (`~/.claude/CLAUDE.md`).

## Liens

- [[Prompting & workflow réel]] · [[Settings, rules, skills & hooks]]
- [[⚡ Claude Code (MOC)]]
