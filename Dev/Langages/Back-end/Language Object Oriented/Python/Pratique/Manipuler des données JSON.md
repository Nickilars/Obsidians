---
created: 23.06.2026 | 09:30
tags:
  - python
  - json
  - pratique
---
# Manipuler des données JSON

## À quoi ça sert

<mark style="background: #ADCCFFA6;">JSON</mark> (*JavaScript Object Notation*) est le format d'échange de données le plus répandu : APIs web, fichiers de configuration, réponses de services… C'est du **texte** structuré, lisible par l'humain et par la machine.

Bonne nouvelle : JSON ressemble énormément aux structures Python. La correspondance est quasi directe.

| JSON | Python |
|---|---|
| `object` `{ }` | `dict` → [[Dictionnaires]] |
| `array` `[ ]` | `list` → [[Listes]] |
| `string` | `str` |
| `number` | `int` / `float` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

Python gère tout ça avec le module intégré `json` (rien à installer).

## Les 4 fonctions à connaître

Il y a deux axes : **fichier** vs **chaîne**, et **lire** vs **écrire**.

| Fonction | Sens | Travaille sur |
|---|---|---|
| `json.load(f)` | JSON → Python | un **fichier** |
| `json.dump(obj, f)` | Python → JSON | un **fichier** |
| `json.loads(s)` | JSON → Python | une **chaîne** (*s = string*) |
| `json.dumps(obj)` | Python → JSON | une **chaîne** |

> Astuce mnémotechnique : le `s` de `loads`/`dumps` = **s**tring (chaîne). Sans `s` = fichier.

## Chaîne ↔ Python (`loads` / `dumps`)

```python
import json

# JSON (chaîne) -> Python
texte = '{"nom": "Alice", "age": 30, "actif": true}'
data = json.loads(texte)
print(data["nom"])     # Alice
print(type(data))      # <class 'dict'>

# Python -> JSON (chaîne)
personne = {"nom": "Bob", "age": 25}
sortie = json.dumps(personne)
print(sortie)          # {"nom": "Bob", "age": 25}
```

## Fichier ↔ Python (`load` / `dump`)

Combiné avec `with open(...)` (voir [[Fichiers]]) :

```python
import json

# Lire un fichier .json -> dict Python
with open("config.json", "r", encoding="utf-8") as f:
    config = json.load(f)

# Écrire un dict Python -> fichier .json
with open("config.json", "w", encoding="utf-8") as f:
    json.dump(config, f, indent=2, ensure_ascii=False)
```

> [!tip] Les deux options à toujours mettre pour écrire
> - `indent=2` : met en forme avec une indentation lisible (sans ça, tout est sur une ligne).
> - `ensure_ascii=False` : garde les **accents** (`é`, `à`) au lieu de les transformer en `é`.

## Exemple complet

```python
import json

# Données Python
projet = {
    "nom": "acuna",
    "versions": ["0.7.0", "0.8.0"],
    "actif": True,
    "responsable": None,
}

# Sauvegarder joliment
with open("projet.json", "w", encoding="utf-8") as f:
    json.dump(projet, f, indent=2, ensure_ascii=False)

# Relire
with open("projet.json", "r", encoding="utf-8") as f:
    rechargé = json.load(f)

print(rechargé["versions"][0])   # 0.7.0
```

## Gérer un JSON invalide

Un texte mal formé lève `json.JSONDecodeError` (à attraper, voir [[Exceptions]]) :

```python
try:
    data = json.loads('{"cassé": }')
except json.JSONDecodeError as e:
    print(f"JSON invalide : {e}")
```

## Points clés

- JSON ↔ Python : `object`→`dict`, `array`→`list`, `true`→`True`, `null`→`None`.
- `load`/`dump` = **fichier** ; `loads`/`dumps` = **chaîne** (le `s` = string).
- À l'écriture : `indent=2` (lisible) + `ensure_ascii=False` (accents).
- JSON invalide → `json.JSONDecodeError`.

## Liens

- [[Dictionnaires]] · [[Fichiers]] · [[Manipuler des données YAML]]
- [[Requests (HTTP & API)]] (les APIs renvoient du JSON)
- [[🐍 Python (MOC)]]
