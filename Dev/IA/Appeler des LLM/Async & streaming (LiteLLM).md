---
created: 23.06.2026 | 12:15
tags:
  - ia
  - llm
  - litellm
  - async
  - streaming
---
# Async & streaming (LiteLLM)

Deux techniques pour rendre une application LLM **réactive** : afficher la réponse au fur et à mesure (streaming) et traiter plusieurs appels **sans bloquer** (async).

## Le streaming : afficher au fil de l'eau

Par défaut, `completion()` attend la réponse **complète** avant de la rendre. Avec `stream=True`, les [[Anatomie d'un LLM|tokens]] arrivent **un par un**, dès qu'ils sont générés — c'est l'effet « machine à écrire » des interfaces de chat.

```python
from litellm import completion

flux = completion(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Raconte une courte histoire"}],
    stream=True,
)
for morceau in flux:
    contenu = morceau.choices[0].delta.content   # delta = le NOUVEAU bout
    if contenu:
        print(contenu, end="", flush=True)
```

> [!tip] Pourquoi streamer ?
> Ça réduit la [[L'inférence d'un LLM|latence ressentie]] : l'utilisateur voit la réponse démarrer tout de suite, au lieu d'attendre les yeux sur un spinner. Le temps total est identique, mais l'expérience est bien meilleure.

> Différence clé : en streaming, on lit `delta.content` (le **nouveau** fragment) ; sans streaming, `message.content` (le texte **entier**).

## L'async : ne pas bloquer

Un appel LLM dure plusieurs secondes. En [[Fonctions|code]] synchrone, le programme **attend, bloqué**. L'**async** (`async`/`await`) permet de lancer plusieurs appels **en parallèle** et de faire autre chose pendant l'attente — essentiel pour une API web ou un traitement de masse.

```python
import asyncio
from litellm import acompletion        # version async de completion

async def demander(question):
    r = await acompletion(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": question}],
    )
    return r.choices[0].message.content

async def main():
    # 3 appels LANCÉS EN MÊME TEMPS (pas l'un après l'autre)
    questions = ["Capitale de la Suisse ?", "2+2 ?", "Couleur du ciel ?"]
    reponses = await asyncio.gather(*(demander(q) for q in questions))
    for r in reponses:
        print(r)

asyncio.run(main())
```

> `acompletion` = le pendant async de `completion`. `asyncio.gather(...)` lance tout en parallèle : 3 appels de 2 s prennent ~2 s au total au lieu de ~6 s.

## Async + streaming combinés

```python
flux = await acompletion(model="gpt-4o-mini", messages=msgs, stream=True)
async for morceau in flux:
    print(morceau.choices[0].delta.content or "", end="", flush=True)
```

## Sync ou async : lequel choisir ?

| Contexte | Choix |
|---|---|
| Script simple, un appel à la fois | **sync** (`completion`) — plus simple |
| **Beaucoup** d'appels (batch, web, API) | **async** (`acompletion` + `gather`) |
| Interface de chat (UX) | **streaming** (avec ou sans async) |

> [!warning] L'async se propage
> Une fonction `async` ne s'appelle qu'avec `await`, depuis un autre contexte async. Ça « contamine » la chaîne d'appels. N'introduis l'async que si tu en as besoin (volume, concurrence) ; sinon, le sync suffit et reste plus lisible.

## Points clés

- **Streaming** (`stream=True`) : tokens au fil de l'eau → latence **ressentie** réduite ; lire `delta.content`.
- **Async** (`acompletion` + `await`/`asyncio.gather`) : appels **parallèles**, sans bloquer.
- Combinables : `async for` sur un flux.
- Sync pour le simple ; async pour le **volume/concurrence** ; streaming pour l'**UX chat**.

## Liens

- [[Appeler des LLM avec LiteLLM (bases)]] · [[L'inférence d'un LLM]] · [[Fonctions]]
- [[🤖 IA (MOC)]]
