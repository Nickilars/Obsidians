---
created: 23.06.2026 | 13:45
tags:
  - ia
  - llm
  - mcp
  - transport
---
# Transports MCP (stdio & HTTP)

## Qu'est-ce qu'un transport ?

Le <mark style="background: #ADCCFFA6;">transport</mark> est le **canal** par lequel circulent les messages [[MCP - le protocole en profondeur|JSON-RPC]] entre client et serveur. Le protocole (le *quoi*) est le même ; le transport est le *comment ça voyage*. Deux choix principaux, selon que le serveur tourne en **local** ou à **distance**.

## stdio — pour les serveurs locaux

En <mark style="background: #FF5582A6;">stdio</mark> (*standard input/output*), l'hôte **lance le serveur comme un sous-processus** et communique via son entrée/sortie standard (les « tuyaux » du terminal).

```
Hôte ──(lance le processus)──► Serveur MCP
   │  écrit sur stdin  ─────────►  │
   │  ◄───────── lit sur stdout    │
```

| Caractéristique | stdio |
|---|---|
| Le serveur tourne… | en **local**, sur la même machine |
| Démarrage | l'hôte **lance** le processus |
| Latence | très faible (pas de réseau) |
| Sécurité | pas d'exposition réseau |
| Idéal pour | outils locaux : système de fichiers, Git, scripts perso |

> C'est le transport des serveurs MCP qu'on branche dans Claude Code en local (`claude mcp add ... -- <commande>` lance bien un processus).

## Streamable HTTP — pour les serveurs distants

Pour un serveur **hébergé** (accessible par plusieurs utilisateurs, sur un autre serveur), on utilise le transport **HTTP** (dit *Streamable HTTP*, qui a remplacé l'ancien HTTP+SSE). Les messages passent par des requêtes HTTP, avec **streaming** des réponses.

| Caractéristique | Streamable HTTP |
|---|---|
| Le serveur tourne… | à **distance**, accessible via une URL |
| Démarrage | le serveur tourne **en continu** (service) |
| Multi-clients | ✅ plusieurs utilisateurs |
| Sécurité | exposé au réseau → **authentification requise** ([[Sécurité MCP (+ OAuth)|OAuth]]) |
| Idéal pour | services partagés, SaaS, outils d'entreprise |

> [!info] SSE, l'ancien transport
> Tu croiseras des mentions de **HTTP+SSE** (*Server-Sent Events*) : c'était le transport distant historique. Il est **remplacé** par Streamable HTTP (plus robuste). Bon à reconnaître dans du code ancien.

## Choisir le transport

```
Serveur local, un seul utilisateur (outils perso, fichiers, Git)  -> stdio
Serveur distant, partagé, plusieurs utilisateurs                  -> Streamable HTTP (+ auth)
```

> [!tip] Le code du serveur ne change presque pas
> Avec les SDK ([[Créer un serveur MCP (Python)|FastMCP]]), tu écris **la même logique** d'outils ; tu choisis juste le transport au lancement (`stdio` ou `http`). On prototype en stdio, on déploie en HTTP.

## Points clés

- Le **transport** = canal des messages JSON-RPC (le protocole, lui, est identique).
- **stdio** : serveur **local** lancé en sous-processus → rapide, pas d'exposition réseau, outils perso.
- **Streamable HTTP** : serveur **distant** en service → multi-utilisateurs, mais **auth obligatoire**.
- **SSE** = ancien transport HTTP, remplacé par Streamable HTTP.
- Choix selon local/distant ; le code des outils ne change quasi pas.

## Liens

- [[MCP - le protocole en profondeur]] · [[Créer un serveur MCP (Python)]] · [[Sécurité MCP (+ OAuth)]]
- [[Tester & déployer un serveur MCP]]
- [[🤖 IA (MOC)]]
