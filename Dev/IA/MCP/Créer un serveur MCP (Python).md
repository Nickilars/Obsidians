---
created: 23.06.2026 | 13:45
tags:
  - ia
  - llm
  - mcp
  - serveur
  - python
---
# Créer un serveur MCP (Python)

## Le SDK officiel & FastMCP

Le SDK Python `mcp` fournit **FastMCP** : une API à base de [[Décorateurs|décorateurs]] qui rend la création d'un serveur aussi simple que d'écrire des fonctions. Tu déclares des outils/ressources/prompts ; le SDK gère le [[MCP - le protocole en profondeur|JSON-RPC]] et le [[Transports MCP (stdio & HTTP)|transport]].

```bash
pip install "mcp[cli]"        # ou : uv add "mcp[cli]"
```

## Un serveur minimal

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("mon-serveur")          # nom du serveur

@mcp.tool()
def meteo(ville: str) -> str:
    """Donne la météo actuelle d'une ville."""   # docstring = description pour le LLM
    return f"18°C et ensoleillé à {ville}"

if __name__ == "__main__":
    mcp.run()                         # transport stdio par défaut
```

C'est tout : `meteo` est désormais un **[[MCP - le protocole en profondeur|tool]]** MCP, exploitable par n'importe quel hôte (Claude Code, ton agent…).

> Comme pour [[Agents avec PydanticAI|PydanticAI]] : la **signature typée** + la **docstring** génèrent le schéma de l'outil. Soigne la docstring — c'est elle qui dit au LLM **quand** utiliser l'outil.

## Exposer les 3 primitives

```python
# TOOL : une action (le modèle décide de l'appeler)
@mcp.tool()
def creer_ticket(titre: str, priorite: str = "normale") -> str:
    """Crée un ticket et renvoie son identifiant."""
    return f"TICKET-{hash(titre) % 1000}"

# RESOURCE : une donnée à lire (l'appli la charge dans le contexte)
@mcp.resource("config://app")
def get_config() -> str:
    """Expose la configuration de l'application."""
    return "version=1.0\nmode=prod"

# RESOURCE paramétrée (template d'URI)
@mcp.resource("fichier://{nom}")
def lire_fichier(nom: str) -> str:
    """Lit un fichier de données."""
    return open(f"data/{nom}", encoding="utf-8").read()

# PROMPT : un modèle réutilisable (déclenché par l'utilisateur)
@mcp.prompt()
def resume_pr(diff: str) -> str:
    """Modèle de prompt pour résumer une pull request."""
    return f"Résume cette PR en 3 points :\n\n{diff}"
```

## Choisir le transport au lancement

```python
mcp.run()                        # stdio (local, défaut)
mcp.run(transport="streamable-http")   # HTTP (distant) -> voir [[Transports MCP (stdio & HTTP)]]
```

## Bonnes pratiques de conception d'outils

| Pratique | Pourquoi |
|---|---|
| **Docstrings claires** + types | le LLM choisit l'outil d'après elles |
| Outils **atomiques** (une action) | choix plus fiable, réponses d'erreur nettes |
| **Valider** les entrées | le LLM peut envoyer des valeurs invalides ([[Exceptions]]) |
| Messages d'**erreur explicites** | renvoyés au LLM, qui peut se corriger |
| **Moindre privilège** | n'exposer que le strict nécessaire (cf. [[Sécurité MCP (+ OAuth)]]) |

## Tester en local

```bash
mcp dev mon_serveur.py        # ouvre le MCP Inspector (UI de test) -> [[Tester & déployer un serveur MCP]]
```

## Points clés

- SDK `mcp` + **FastMCP** : des **décorateurs** transforment des fonctions en serveur MCP.
- `@mcp.tool()` (action), `@mcp.resource(uri)` (donnée), `@mcp.prompt()` (modèle).
- Signature typée + **docstring** = schéma de l'outil (soigne la docstring).
- `mcp.run()` = stdio ; `transport="streamable-http"` = distant.
- Outils atomiques, entrées validées, erreurs explicites, moindre privilège.

## Liens

- [[MCP - le protocole en profondeur]] · [[Créer un client MCP & l'intégrer à un agent]] · [[Transports MCP (stdio & HTTP)]]
- [[Agents avec PydanticAI]] · [[Décorateurs]] · [[Sécurité MCP (+ OAuth)]]
- [[🤖 IA (MOC)]]
