---
created: 23.06.2026 | 09:30
tags:
  - python
  - yaml
  - pratique
---
# Manipuler des données YAML

## À quoi ça sert

<mark style="background: #ADCCFFA6;">YAML</mark> (*YAML Ain't Markup Language*) est un format de données **orienté lisibilité humaine**. C'est le format roi de la **configuration** dans le monde DevOps : Docker Compose, Kubernetes, GitHub Actions, Ansible, et le `Taskfile.yml` (voir [[Makefile & Task]]).

Mêmes données que [[Manipuler des données JSON|JSON]], mais avec une syntaxe plus aérée : **indentation** au lieu d'accolades, pas de virgules.

## La syntaxe YAML en un coup d'œil

```yaml
# Un commentaire
nom: Alice                 # clé: valeur (un dictionnaire)
age: 30
actif: true                # booléen
responsable: null          # valeur nulle

versions:                  # une liste (tirets)
  - "0.7.0"
  - "0.8.0"

adresse:                   # dictionnaire imbriqué (indentation)
  ville: Genève
  pays: CH
```

> [!warning] L'indentation est SIGNIFICATIVE
> Comme en Python, ce sont les **espaces** qui définissent la structure. **Jamais de tabulations** en YAML (erreur courante). 2 espaces par niveau est la convention.

## YAML vs JSON

| | YAML | JSON |
|---|---|---|
| Lisibilité | très haute | moyenne |
| Commentaires | ✅ `#` | ❌ impossible |
| Syntaxe | indentation | accolades + virgules |
| Usage typique | **config** (k8s, CI, Ansible) | **APIs**, échange de données |

> YAML est un **sur-ensemble** de JSON : un fichier JSON est aussi du YAML valide.

## En Python : le module `PyYAML`

⚠️ Contrairement à `json`, YAML **n'est pas** dans la bibliothèque standard. Il faut l'installer :

```bash
pip install pyyaml        # ou : uv add pyyaml
```

Les fonctions sont jumelles de celles de `json` :

```python
import yaml

# Lire un fichier YAML -> dict Python
with open("config.yaml", "r", encoding="utf-8") as f:
    config = yaml.safe_load(f)

print(config["adresse"]["ville"])   # Genève

# Écrire un dict Python -> fichier YAML
data = {"nom": "Bob", "tags": ["dev", "ops"]}
with open("sortie.yaml", "w", encoding="utf-8") as f:
    yaml.safe_dump(data, f, allow_unicode=True, sort_keys=False)
```

> [!danger] Toujours `safe_load`, jamais `load`
> `yaml.load()` peut **exécuter du code arbitraire** présent dans le fichier (faille de sécurité). Utilise **toujours** `yaml.safe_load()` pour des données non fiables. C'est le réflexe à garder.

## Options utiles à l'écriture

- `allow_unicode=True` : garde les accents (équivalent du `ensure_ascii=False` de JSON).
- `sort_keys=False` : conserve l'ordre des clés au lieu de les trier alphabétiquement.

## Convertir entre les deux formats

```python
import json, yaml

# YAML -> JSON
data = yaml.safe_load(open("config.yaml", encoding="utf-8"))
json.dump(data, open("config.json", "w", encoding="utf-8"), indent=2)
```

## Points clés

- YAML = format de **configuration** lisible (k8s, CI, Docker Compose, Ansible).
- **Indentation significative**, jamais de tabulations, `-` pour les listes, `#` pour commenter.
- `pip install pyyaml` (pas dans la stdlib).
- `yaml.safe_load` / `yaml.safe_dump` — **toujours `safe_`** pour la sécurité.
- Options écriture : `allow_unicode=True`, `sort_keys=False`.

## Liens

- [[Manipuler des données JSON]] · [[Fichiers]] · [[Dictionnaires]]
- [[Makefile & Task]] (Taskfile.yml)
- [[🐍 Python (MOC)]]
