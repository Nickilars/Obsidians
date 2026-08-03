---
created: 23.06.2026 | 13:45
tags:
  - ia
  - llm
  - mcp
  - protocole
---
# MCP : le protocole en profondeur

> Cette section approfondit ce qui a été introduit côté [[MCP & subagents|Claude Code]]. Ici : l'architecture, les primitives, et comment construire ses propres serveurs/clients.

## Le problème : N applis × M outils

Avant MCP, chaque application IA devait coder **sa propre intégration** pour chaque outil (GitHub, une base, le système de fichiers…). N applis × M outils = explosion d'intégrations sur mesure.

Le <mark style="background: #ADCCFFA6;">MCP</mark> (*Model Context Protocol*, standard ouvert d'Anthropic) résout ça : un **protocole unique** entre les applis IA et les outils. On écrit un serveur **une fois**, toute appli compatible MCP peut l'utiliser.

> Analogie consacrée : MCP est le **« port USB-C » de l'IA**. Une prise standard ; tout ce qui la respecte se branche partout.

## L'architecture : host, client, serveur

```
┌─────────────────────── HÔTE (l'appli IA : Claude Code, ton agent) ───────────────────────┐
│   contient le LLM                                                                          │
│   ┌──────────┐   protocole MCP   ┌────────────┐                                            │
│   │  CLIENT  │ ◀──────────────▶ │  SERVEUR   │  expose des outils/données vers un système │
│   └──────────┘   (1 par serveur) └────────────┘  (GitHub, DB, fichiers…)                   │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

| Rôle | C'est quoi |
|---|---|
| **Hôte** (host) | l'application qui contient le LLM (Claude Code, ton [[Qu'est-ce qu'un agent LLM|agent]]) |
| **Client** | dans l'hôte, gère **une** connexion à **un** serveur |
| **Serveur** | expose des capacités (outils, données) d'un système donné |

## Les 3 primitives de MCP

Un serveur MCP peut exposer trois types de capacités — c'est la distinction clé du protocole :

| Primitive | Contrôlé par | Analogie | Usage |
|---|---|---|---|
| **Tools** (outils) | le **modèle** | une fonction à appeler | actions : requête API, calcul, écriture → le LLM **décide** ([[Function calling (le mécanisme)|function calling]]) |
| **Resources** (ressources) | l'**application** | un fichier en lecture | données à fournir au contexte : un doc, un schéma de base, un log |
| **Prompts** | l'**utilisateur** | un modèle/raccourci | gabarits de prompt réutilisables (ex. « résume ce PR ») |

> [!tip] La nuance qui compte
> - **Tools** = le **LLM** choisit de les appeler (actions). 
> - **Resources** = l'**appli/l'utilisateur** décide de les charger (données passives).
> - **Prompts** = des modèles que l'**utilisateur** déclenche.
> Beaucoup de serveurs n'exposent que des *tools*, mais resources et prompts sont précieux pour donner du contexte proprement.

## Sous le capot : JSON-RPC

MCP repose sur <mark style="background: #FF5582A6;">JSON-RPC 2.0</mark> : des messages [[Manipuler des données JSON|JSON]] standardisés (requête → réponse) pour lister les capacités (`tools/list`), appeler un outil (`tools/call`), lire une ressource (`resources/read`)… Tu n'écris quasi jamais ce JSON à la main — les SDK le gèrent — mais c'est utile pour déboguer.

```jsonc
// exemple de message (le SDK le génère pour toi)
{ "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": { "name": "meteo", "arguments": { "ville": "Genève" } } }
```

## Le cycle de vie d'une connexion

1. **Initialisation** : client et serveur échangent leurs versions et **capacités** (handshake).
2. **Découverte** : le client demande la liste des tools/resources/prompts disponibles.
3. **Utilisation** : le client appelle les outils, lit les ressources, à la demande.
4. **Fermeture** : la connexion se termine proprement.

## Points clés

- MCP = **protocole standard** (USB-C de l'IA) : un serveur écrit une fois, utilisable par toute appli compatible.
- Architecture **hôte → client → serveur** (1 client par serveur).
- 3 primitives : **tools** (le modèle agit), **resources** (données pour le contexte), **prompts** (modèles utilisateur).
- Transport de messages en **JSON-RPC 2.0** (géré par les SDK).
- Cycle : initialisation (handshake) → découverte → utilisation → fermeture.

## Liens

- [[MCP & subagents]] · [[Transports MCP (stdio & HTTP)]] · [[Créer un serveur MCP (Python)]]
- [[Function calling (le mécanisme)]]
- [[🤖 IA (MOC)]]
