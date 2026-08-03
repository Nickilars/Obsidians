---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - moc
  - index
---
# 🤖 IA / LLM — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la zone IA. Source : [Python & IA — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/developper/programmation/python/ia/).
> La zone IA est vaste ; elle se construit par **sous-thèmes** successifs. Le premier (Fondamentaux) est en place ; les suivants viendront s'ajouter.

## ✅ A. Fondamentaux LLM — *la base conceptuelle*

1. [[Découvrir l'IA générative]] — IA/ML/DL/LLM, génératif vs prédictif, hallucinations
2. [[Anatomie d'un LLM]] — tokens, fenêtre de contexte, génération autorégressive, Transformer
3. [[Paramètres de génération (température, top-p)]] — régler créativité/déterminisme
4. [[Le prompt engineering (bases)]] — rôles, 5 principes, few-shot
5. [[Prompt engineering avancé]] — chain-of-thought, décomposition, JSON, anti-hallucination
6. [[L'inférence d'un LLM]] — prefill/decode, latence vs débit, KV cache, VRAM
7. [[La quantification]] — réduire la taille des modèles (GGUF, Q4…)

→ [[📋 Fondamentaux LLM - Cheat Sheet]]

## ✅ B. Exécuter des LLM en local — *faire tourner un modèle chez soi*

8. [[Exécuter un LLM en local (panorama)]] — pourquoi/comment, choisir modèle & outil, VRAM
9. [[Ollama (prise en main)]] — la voie la plus simple (run, pull, API, Modelfile)
10. [[Ollama avancé (outils, JSON, vision)]] — sorties structurées, tool calling, multimodal
11. [[llama.cpp]] — le moteur bas niveau, format GGUF
12. [[Hugging Face (Transformers)]] — le hub + la lib Python (recherche, fine-tuning)
13. [[Servir à l'échelle (vLLM & SGLang)]] — serveurs d'inférence GPU pour la production

→ [[📋 Exécution locale - Cheat Sheet]]

## ✅ C. Appeler des LLM en Python — *le code qui parle aux modèles*

14. [[Appeler des LLM avec LiteLLM (bases)]] — une API unique vers tous les fournisseurs
15. [[Embeddings avec LiteLLM]] — texte → vecteur de sens (la brique du RAG)
16. [[Async & streaming (LiteLLM)]] — réactivité : tokens au fil de l'eau, appels parallèles
17. [[Router & Proxy LiteLLM]] — fiabilité (fallbacks) & passerelle centrale (budgets, observabilité)

→ [[📋 LiteLLM - Cheat Sheet]]

## ✅ D. RAG — *faire répondre un LLM sur tes documents*

18. [[Introduction au RAG]] — pourquoi/comment, les 2 pipelines, vs fine-tuning
19. [[Préparer les documents (chunking)]] — charger, nettoyer, découper (overlap, sémantique)
20. [[Bases de données vectorielles]] — FAISS, Chroma, Qdrant, pgvector ; recherche par similarité
21. [[Construire un RAG (pas à pas)]] — indexation + interrogation de bout en bout
22. [[Améliorer un RAG (reranking)]] — reranking, recherche hybride, query rewriting
23. [[RAG en production]] — évaluation, hallucinations, coût, ré-indexation, observabilité

→ [[📋 RAG - Cheat Sheet]]

## ✅ E. Agents — *des LLM qui agissent*

24. [[Qu'est-ce qu'un agent LLM]] — la boucle raisonner→agir→observer, ReAct, autonomie
25. [[Function calling (le mécanisme)]] — la brique : le LLM décide, ton code exécute
26. [[Frameworks d'agents (panorama)]] — PydanticAI, LangGraph, smolagents, CrewAI…
27. [[Agents avec PydanticAI]] — agents typés, outils, sorties structurées
28. [[Orchestrer avec LangGraph]] — graphe d'états, branches, cycles, reprise
29. [[Mémoire des agents]] — court terme (contexte) vs long terme (base vectorielle)
30. [[Patterns & multi-agents]] — ReAct/Reflection, orchestrateur–travailleurs, sandbox

→ [[📋 Agents - Cheat Sheet]]

## ✅ F. MCP approfondi — *brancher des outils aux LLM*

31. [[MCP - le protocole en profondeur]] — architecture hôte/client/serveur, 3 primitives, JSON-RPC
32. [[Transports MCP (stdio & HTTP)]] — local (stdio) vs distant (Streamable HTTP)
33. [[Créer un serveur MCP (Python)]] — FastMCP : tools, resources, prompts
34. [[Créer un client MCP & l'intégrer à un agent]] — découvrir et appeler des outils
35. [[Sécurité MCP (+ OAuth)]] — prompt injection, tool poisoning, OAuth 2.1
36. [[Tester & déployer un serveur MCP]] — MCP Inspector, pytest, packaging/hébergement

→ [[📋 MCP - Cheat Sheet]]

---

> 🎉 **Parcours IA complet** (A → F). Les 6 sous-thèmes couvrent : comprendre les LLM, les exécuter, les appeler, le RAG, les agents et MCP.

## 🔗 Déjà dans le guide

- [[MCP & subagents]] — les bases de MCP côté Claude Code
- [[Requests (HTTP & API)]] — socle pour appeler une API de LLM
- [[Bases de données (SQLAlchemy)]] · [[🗄️ SQL (MOC)]] — pgvector (RAG) s'appuiera dessus

## ⬆️ Remonter

- [[📚 Dev (MOC)]]
