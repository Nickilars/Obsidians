---
created: 23.06.2026 | 16:45
tags:
  - moc
  - index
  - accueil
---
# 🗺️ Carte du savoir

> **Page d'accueil du vault.** Point d'entrée vers tous les domaines d'apprentissage. Chaque domaine a sa propre carte (MOC) ; chaque section a un sommaire et un cheat sheet.

## Les domaines

### 💻 [[📚 Dev (MOC)|Dev — Développement]]
Programmer et outiller. Sections : **Langages** (Python, SQL, C++, JavaScript, HTML/CSS), **Git** (contrôle de version), **Outils** (Regex, Conventional Commits, Claude Code, VS Code, Makefile, MegaLinter), **IA / LLM** (parcours complet : fondamentaux, exécution locale, LiteLLM, RAG, agents, MCP).

### 🛠️ [[🛠️ Ops (MOC)|Ops — Infrastructure & Exploitation]]
Déployer et exploiter. Section en place : **Conteneurisation** (Docker, Kubernetes). À venir : Linux, Réseaux, Cloud, Virtualisation, Infra as Code, CI/CD, Observabilité…

### 🔐 [[🔐 Sécuriser (MOC)|Sécurité]]
Cybersécurité & DevSecOps. Section **[[🔐 Sécuriser (MOC)|Sécuriser]]** (principes, menaces, durcissement, secrets, **supply chain**, conformités) + parcours pratique **TryHackMe** (`Security/TryHackMe/` : Pre-Security, Defensive Security/SOC, Jr Pentester…).

### ⚡ Électronique &nbsp;·&nbsp; dossier `Electronic/`
Les bases de l'électronique.

---

## Comment naviguer

1. **Apprendre** : ouvre la MOC d'un domaine → choisis une section → suis les notes dans l'ordre.
2. **Réviser / retrouver une commande** : va directement au **cheat sheet** de la section.
3. **Explorer** : ouvre la **vue graphe** d'Obsidian pour voir les liens entre notes (les domaines se rejoignent : ex. Docker ↔ CI/CD, RAG ↔ SQL/pgvector, sécurité conteneurs ↔ Sec).

## Organisation du vault

```
Learning/
├── Dev/        💻 Langages · Git · Outils · IA
├── Ops/        🛠️ Conteneurisation (+ infra à venir)
├── Security/   🔐 TryHackMe
└── Electronic/ ⚡ Les bases
```

> Sources principales : [blog.stephane-robert.info](https://blog.stephane-robert.info/docs/) (Dev, IA, Ops) et TryHackMe (Sécurité).
