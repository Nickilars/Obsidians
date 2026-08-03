---
created: 23.06.2026 | 11:45
tags:
  - ia
  - llm
  - ollama
  - local
---
# Ollama (prise en main)

## À quoi ça sert

<mark style="background: #ADCCFFA6;">Ollama</mark> est l'outil le plus simple pour faire tourner un LLM en local. Il télécharge des modèles ([[La quantification|quantifiés]], au format GGUF), les exécute, et expose une **API HTTP** locale. En deux commandes, tu discutes avec un modèle sur ta machine.

> Sous le capot, Ollama s'appuie sur [[llama.cpp]] ; il en masque la complexité (un peu comme `apt` masque la compilation).

## Installation

```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh
# Windows : installeur sur ollama.com
ollama --version
```

Ollama tourne comme un **service** en arrière-plan (un serveur local sur le port `11434`).

## Les commandes de base

```bash
ollama run llama3.2          # télécharge (si besoin) ET lance un chat interactif
ollama pull mistral          # télécharger un modèle sans le lancer
ollama list                  # modèles installés localement
ollama ps                    # modèles actuellement chargés en mémoire
ollama rm llama3.2           # supprimer un modèle
ollama show llama3.2         # détails (taille, quantification, paramètres)
```

Lancer une question en une ligne (sans entrer dans le chat) :

```bash
ollama run llama3.2 "Explique le théorème de Pythagore en 2 phrases"
```

> [!tip] Choisir la bonne variante (taille / quantification)
> Les modèles ont des **tags** : `llama3.2:1b`, `llama3.2:3b`, `mistral:7b`, ou des suffixes de quantification (`:q4_K_M`, `:q8_0`). Prends la plus grosse qui tient dans ta [[L'inférence d'un LLM|VRAM]]. Sans tag, Ollama prend une variante par défaut (souvent Q4).

## L'API HTTP (le vrai intérêt pour coder)

Ollama expose deux interfaces. La plus pratique : l'**API compatible OpenAI**, qui marche avec les clients habituels.

```python
# API native Ollama
import requests
r = requests.post("http://localhost:11434/api/generate", json={
    "model": "llama3.2",
    "prompt": "Bonjour !",
    "stream": False,
})
print(r.json()["response"])
```

```python
# API compatible OpenAI (recommandée : code portable)
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")  # clé factice

resp = client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "Dis bonjour en 3 langues"}],
)
print(resp.choices[0].message.content)
```

> On retrouve les [[Le prompt engineering (bases)|rôles]] `system`/`user` et les [[Paramètres de génération (température, top-p)|paramètres]] (`temperature`, etc.). Pour une API unifiée vers **tous** les fournisseurs, on verra **LiteLLM** dans la section « Appeler des LLM ».

## Personnaliser un modèle : le `Modelfile`

Un `Modelfile` permet de créer ta propre variante (system prompt par défaut, paramètres figés) — l'équivalent d'un `Dockerfile` pour les modèles.

```dockerfile
# Modelfile
FROM llama3.2
PARAMETER temperature 0.2
SYSTEM "Tu es un assistant DevSecOps concis, en français."
```

```bash
ollama create mon-assistant -f Modelfile
ollama run mon-assistant
```

## Points clés

- Ollama = la voie la plus simple pour un LLM local (s'appuie sur [[llama.cpp]]).
- `ollama run <modèle>` (chat), `pull`, `list`, `rm`, `show` ; service sur le port **11434**.
- Choisir le **tag** (taille/quantification) selon la VRAM.
- API **OpenAI-compatible** sur `/v1` → code Python portable.
- `Modelfile` (`FROM`/`PARAMETER`/`SYSTEM`) pour figer une variante personnalisée.

## Liens

- [[Exécuter un LLM en local (panorama)]] · [[Ollama avancé (outils, JSON, vision)]]
- [[llama.cpp]] · [[Paramètres de génération (température, top-p)]]
- [[🤖 IA (MOC)]]
