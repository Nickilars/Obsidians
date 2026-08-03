---
created: 23.06.2026 | 13:45
tags:
  - ia
  - llm
  - mcp
  - client
  - agents
---
# Créer un client MCP & l'intégrer à un agent

## Le rôle du client

Le <mark style="background: #ADCCFFA6;">client</mark> MCP est le pendant du [[Créer un serveur MCP (Python)|serveur]] : il **se connecte** à un serveur, **découvre** ses capacités, et **appelle** ses outils. Dans un [[Qu'est-ce qu'un agent LLM|agent]], le client est le pont entre le LLM et les outils exposés par MCP.

> Souvent, **tu n'écris pas le client toi-même** : l'hôte le fournit (Claude Code, ou un framework d'agents). Mais comprendre/écrire un client est utile pour intégrer MCP dans **ton propre** agent.

## Un client minimal (transport stdio)

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

# 1. comment lancer le serveur (sous-processus stdio)
params = StdioServerParameters(command="python", args=["mon_serveur.py"])

async def main():
    async with stdio_client(params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()                  # handshake

            # 2. DÉCOUVRIR les outils disponibles
            outils = await session.list_tools()
            for t in outils.tools:
                print(t.name, "→", t.description)

            # 3. APPELER un outil
            res = await session.call_tool("meteo", {"ville": "Genève"})
            print(res.content)
```

> C'est de l'[[Async & streaming (LiteLLM)|async]] (`async with`, `await`) : les connexions MCP sont asynchrones.

## L'intégration avec un agent (le pattern clé)

Le client fait le lien entre les outils MCP et le [[Function calling (le mécanisme)|function calling]] du LLM, en **3 temps** :

```
1. DÉCOUVERTE : le client liste les outils MCP → on les convertit au format "tools" du LLM
2. DÉCISION   : le LLM (via tool calling) demande d'appeler "meteo(ville=Genève)"
3. EXÉCUTION  : le client appelle l'outil MCP → renvoie le résultat au LLM
```

```python
# Schéma (simplifié) de la boucle d'intégration
outils_mcp = await session.list_tools()
tools_llm = [convertir_au_format_llm(t) for t in outils_mcp.tools]   # 1

reponse = completion(model="gpt-4o-mini", messages=msgs, tools=tools_llm)  # 2
if reponse.choices[0].message.tool_calls:
    appel = reponse.choices[0].message.tool_calls[0]
    resultat = await session.call_tool(appel.function.name,
                                       json.loads(appel.function.arguments))  # 3
    # ... renvoyer resultat au LLM pour la réponse finale
```

> [!tip] MCP = des outils « branchables » pour tes agents
> Au lieu de coder chaque outil **dans** l'agent ([[Function calling (le mécanisme)|tool calling local]]), tu **te connectes** à des serveurs MCP existants. Le même agent gagne de nouveaux outils sans toucher son code → c'est tout l'intérêt du standard.

## Les frameworks le font pour toi

- **Claude Code** : ajoute un serveur avec `claude mcp add ...` ([[MCP & subagents]]) → ses outils deviennent dispo automatiquement.
- **PydanticAI / LangGraph** : intègrent des clients MCP pour brancher des serveurs sur tes [[Frameworks d'agents (panorama)|agents]].

## Points clés

- Le **client** se connecte au serveur, **découvre** (`list_tools`) et **appelle** (`call_tool`) ses capacités.
- Connexions MCP **asynchrones** (`async with` / `await`).
- Intégration agent en 3 temps : **découvrir** les outils MCP → **convertir** au format tools du LLM → **exécuter** sur demande du LLM.
- Avantage : ajouter des outils à un agent **sans modifier son code** (on branche un serveur).
- Souvent fourni par l'hôte/framework (Claude Code, PydanticAI…).

## Liens

- [[Créer un serveur MCP (Python)]] · [[MCP - le protocole en profondeur]] · [[Function calling (le mécanisme)]]
- [[MCP & subagents]] · [[Frameworks d'agents (panorama)]] · [[Async & streaming (LiteLLM)]]
- [[🤖 IA (MOC)]]
