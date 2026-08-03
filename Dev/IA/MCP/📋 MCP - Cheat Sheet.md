---
created: 23.06.2026 | 13:45
tags:
  - ia
  - llm
  - mcp
  - cheatsheet
---
# 📋 MCP — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🤖 IA (MOC)]]. Bases côté Claude Code : [[MCP & subagents]].

## Protocole → [[MCP - le protocole en profondeur]]

```
MCP = "USB-C de l'IA" : serveur écrit 1×, utilisable par toute appli compatible
Architecture : HÔTE (LLM) → CLIENT (1 par serveur) → SERVEUR (expose un système)
Messages : JSON-RPC 2.0 (tools/list, tools/call, resources/read...)

3 primitives :
  tools     -> actions ; le MODÈLE décide d'appeler  (function calling)
  resources -> données pour le contexte ; l'APPLI charge
  prompts   -> modèles ; l'UTILISATEUR déclenche
```

## Transports → [[Transports MCP (stdio & HTTP)]]

```
stdio            -> serveur LOCAL (sous-processus) ; rapide, pas de réseau
streamable-http  -> serveur DISTANT (service) ; multi-users ; AUTH obligatoire
SSE = ancien transport HTTP (remplacé par streamable-http)
```

## Serveur (FastMCP) → [[Créer un serveur MCP (Python)]]

```python
from mcp.server.fastmcp import FastMCP     # pip install "mcp[cli]"
mcp = FastMCP("mon-serveur")

@mcp.tool()
def meteo(ville: str) -> str:
    """Donne la météo."""                  # docstring = description pour le LLM
    return "..."

@mcp.resource("config://app")
def cfg() -> str: ...                       # donnée

@mcp.prompt()
def resume(diff: str) -> str: ...           # modèle de prompt

mcp.run()                                   # stdio (défaut)
mcp.run(transport="streamable-http")        # distant
```

## Client → [[Créer un client MCP & l'intégrer à un agent]]

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

params = StdioServerParameters(command="python", args=["serveur.py"])
async with stdio_client(params) as (r, w):
    async with ClientSession(r, w) as session:
        await session.initialize()
        await session.list_tools()                 # DÉCOUVRIR
        await session.call_tool("meteo", {"ville":"Genève"})   # APPELER

# intégration agent : list_tools -> convertir au format tools du LLM -> call_tool sur demande
```

## Sécurité → [[Sécurité MCP (+ OAuth)]]

```
menaces : prompt injection · tool poisoning (instructions cachées dans desc.)
          confused deputy · token passthrough · sur-permission
défense  : moindre privilège · lecture seule par défaut · validation humaine
          sandbox · valider les entrées · audit · contenu lu = NON FIABLE
n'installer que des serveurs DE CONFIANCE (= dépendance sensible)

distant -> OAuth 2.1 : tokens temporaires, à PORTÉE (scope), vérifiés à chaque requête
           jamais de token en clair / committé
```

## Tester & déployer → [[Tester & déployer un serveur MCP]]

```bash
mcp dev serveur.py            # MCP Inspector (test manuel, sans LLM)
# tests : pytest sur la logique + tests d'intégration via un client

# déploiement
stdio  -> packager : uvx mon-serveur-mcp  (lancé par l'hôte)
http   -> héberger un service (Docker) + auth + HTTPS + logs + CI/CD
```
