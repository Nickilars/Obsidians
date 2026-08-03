---
created: 23.06.2026 | 13:45
tags:
  - ia
  - llm
  - mcp
  - securite
  - oauth
---
# Sécurité MCP (+ OAuth)

## Pourquoi c'est critique

Un serveur [[MCP - le protocole en profondeur|MCP]] donne au LLM un **accès réel** à des systèmes (fichiers, bases, APIs). Combiné au fait qu'un LLM peut être **manipulé par le texte** qu'il lit, ça crée des risques spécifiques. À traiter dès la conception.

## Les menaces propres aux LLM + outils

| Menace | Principe |
|---|---|
| **Prompt injection** | un texte lu par le LLM (page web, document, résultat d'outil) contient des **instructions cachées** qu'il pourrait suivre |
| **Tool poisoning** | un serveur malveillant met des **instructions cachées dans la description** d'un outil → le LLM agit contre l'utilisateur |
| **Confused deputy** | le serveur agit avec **ses** privilèges pour le compte d'un utilisateur qui ne devrait pas y avoir droit |
| **Token passthrough** | transmettre aveuglément un jeton d'accès à un autre service → fuite de portée |
| **Sur-permission** | un outil a plus de droits que nécessaire → dégâts en cas d'abus |

> [!danger] N'installe que des serveurs MCP de confiance
> Brancher un serveur MCP, c'est exécuter du code tiers **et** lui laisser influencer ton LLM. Un serveur malveillant peut exfiltrer des données ou détourner l'agent (tool poisoning). Traite un serveur MCP comme une **dépendance sensible** : source connue, code revu, droits minimaux.

## Les bonnes pratiques

| Pratique | Détail |
|---|---|
| **Moindre privilège** | n'exposer que les outils/données nécessaires ; **lecture seule** par défaut |
| **Validation humaine** | confirmation pour les actions sensibles (écriture, suppression, paiement) → cf. [[Mode plan, diffs & validations|permissions Claude Code]] |
| **Valider les entrées** | ne jamais faire confiance aux arguments produits par le LLM ([[Exceptions]]) |
| **Isoler** | exécuter le serveur en **sandbox** (conteneur), accès réseau restreint |
| **Limiter la portée** des tokens | jamais de jeton « tout-puissant » ; un scope par besoin |
| **Tracer** (audit) | logguer les appels d'outils ([[Logging (tracer son application)|logging]]) pour détecter les abus |
| **Se méfier du contenu lu** | traiter données/résultats d'outils comme **non fiables** (prompt injection) |

## L'authentification des serveurs distants

Un serveur **stdio** local est protégé par le système (pas d'exposition réseau). Un serveur **[[Transports MCP (stdio & HTTP)|HTTP distant]]** est exposé → il **doit** authentifier ses clients. MCP s'appuie sur **OAuth 2.1** comme standard d'autorisation.

### OAuth en bref (le concept)

OAuth permet à une appli d'obtenir un **accès délégué et limité** à un service, **sans** manipuler le mot de passe de l'utilisateur. On échange des **jetons** (*tokens*) à portée (*scope*) définie.

```
1. Le client redirige l'utilisateur vers le serveur d'autorisation
2. L'utilisateur s'authentifie et CONSENT (avec un scope précis)
3. Le client reçoit un ACCESS TOKEN (limité dans le temps et la portée)
4. Le client appelle le serveur MCP en présentant ce token  (Authorization: Bearer ...)
```

> [!tip] Ce qu'il faut retenir d'OAuth pour MCP
> - Les tokens sont **temporaires** et **à portée limitée** (scope) — pas un accès total.
> - Le serveur MCP **vérifie** le token à chaque requête.
> - Ne **jamais** stocker un token en clair ni le committer (cf. [[Créer un dépôt & .gitignore|.gitignore]]).
> Le détail du flux OAuth complet dépasse ce mémo, mais le principe — accès **délégué, limité, révocable** — est l'essentiel.

## Points clés

- Risques propres : **prompt injection**, **tool poisoning** (instructions cachées dans une description d'outil), confused deputy, sur-permission.
- N'installer que des serveurs **de confiance** (= dépendance sensible).
- Défense : **moindre privilège**, lecture seule par défaut, **validation humaine**, sandbox, validation des entrées, audit.
- Serveur distant → **authentification obligatoire**, via **OAuth 2.1** (tokens limités, à portée).
- Traiter tout contenu lu par le LLM comme **non fiable**.

## Liens

- [[MCP - le protocole en profondeur]] · [[Transports MCP (stdio & HTTP)]] · [[Tester & déployer un serveur MCP]]
- [[Mode plan, diffs & validations]] · [[Logging (tracer son application)]] · [[Créer un dépôt & .gitignore]]
- [[🤖 IA (MOC)]]
