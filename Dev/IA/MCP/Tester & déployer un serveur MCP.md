---
created: 23.06.2026 | 13:45
tags:
  - ia
  - llm
  - mcp
  - tests
  - deploiement
---
# Tester & déployer un serveur MCP

Dernière étape : valider son [[Créer un serveur MCP (Python)|serveur]] puis le mettre à disposition.

## Tester avec le MCP Inspector

Le **MCP Inspector** est un outil officiel : une interface web pour **explorer et tester** un serveur **sans** brancher un LLM. On voit ses outils/ressources/prompts et on les appelle à la main.

```bash
mcp dev mon_serveur.py        # lance le serveur + ouvre l'Inspector
# ou directement :
npx @modelcontextprotocol/inspector python mon_serveur.py
```

Dans l'Inspector : lister les [[MCP - le protocole en profondeur|primitives]], appeler un outil avec des arguments, voir la réponse JSON brute. Idéal pour vérifier **avant** d'intégrer à un agent.

## Tests automatisés

On teste un serveur MCP comme du [[Tests (unittest)|code Python normal]] : la logique des outils sont des fonctions, on les teste avec **pytest**.

```python
# La logique d'un tool reste une fonction Python testable
def test_meteo():
    assert "Genève" in meteo("Genève")
```

Pour des tests **d'intégration** (via le protocole), on écrit un [[Créer un client MCP & l'intégrer à un agent|client]] de test qui se connecte au serveur et appelle `call_tool`, puis on vérifie la réponse.

> [!tip] La pyramide de tests s'applique
> Beaucoup de tests **unitaires** sur la logique des outils (rapides), quelques tests **d'intégration** via le protocole MCP. Mêmes principes que [[Tests (unittest)]].

## Déployer : selon le transport

Le mode de déploiement découle du [[Transports MCP (stdio & HTTP)|transport]] choisi.

| Transport | Déploiement |
|---|---|
| **stdio** (local) | **packager** le serveur (script, ou via `uvx`/`pipx`) ; l'hôte le lance en sous-processus |
| **Streamable HTTP** (distant) | **héberger** un service web qui tourne en continu (conteneur, VM, cloud) |

### Cas stdio : packager et distribuer

```bash
# Lancement direct via uv/uvx (sans installer durablement)
uvx mon-serveur-mcp

# ou déclaré dans la config d'un hôte (Claude Code) :
claude mcp add mon-serveur -- uvx mon-serveur-mcp
```

### Cas HTTP : héberger un service

```dockerfile
# Dockerfile (idée)
FROM python:3.12-slim
COPY . /app
RUN pip install -e /app
CMD ["python", "mon_serveur.py"]   # serveur lancé en transport HTTP
```

À prévoir pour un service distant :
- **[[Sécurité MCP (+ OAuth)|Authentification]]** (OAuth) — obligatoire dès qu'il est exposé.
- **HTTPS**, derrière un reverse proxy.
- **Observabilité** : [[Logging (tracer son application)|logs]], métriques, suivi des appels d'outils.
- **CI/CD** : tests + [[MegaLinter|lint]] avant déploiement.

## La checklist avant de publier

- [ ] Outils testés via l'**Inspector** et en **pytest**.
- [ ] Docstrings/descriptions claires (le LLM les lit).
- [ ] Entrées **validées**, erreurs explicites.
- [ ] **Moindre privilège** (cf. [[Sécurité MCP (+ OAuth)]]).
- [ ] Si distant : **auth** + HTTPS + logs.

## Points clés

- **MCP Inspector** (`mcp dev`) : tester un serveur à la main, sans LLM.
- Tests **unitaires** sur la logique des outils (pytest) + quelques tests **d'intégration** via le protocole.
- Déploiement selon le transport : **stdio** → packager (uvx/pipx, lancé par l'hôte) ; **HTTP** → héberger un service (conteneur).
- Serveur distant : **auth (OAuth)**, HTTPS, observabilité, CI/CD.

## Liens

- [[Créer un serveur MCP (Python)]] · [[Transports MCP (stdio & HTTP)]] · [[Sécurité MCP (+ OAuth)]]
- [[Tests (unittest)]] · [[Logging (tracer son application)]] · [[MegaLinter]]
- [[🤖 IA (MOC)]]
