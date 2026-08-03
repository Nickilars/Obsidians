---
created: 22.06.2026 | 13:52
tags:
  - python
  - fichiers
  - io
---
# Lire et écrire des fichiers

## À quoi ça sert

Presque tout script utile lit ou écrit des fichiers : logs, configuration, données CSV/JSON, rapports. Python le fait avec la fonction `open()`.

## La bonne méthode : `with open(...)`

On ouvre **toujours** un fichier avec `with` : il garantit que le fichier est **automatiquement fermé**, même en cas d'erreur.

```python
with open("data.txt", "r", encoding="utf-8") as f:
    contenu = f.read()
# ici, le fichier est déjà fermé automatiquement
```

> [!tip] Pourquoi `with` ?
> Sans lui, il faudrait penser à `f.close()` à la main — facile à oublier, surtout si une erreur survient avant. `with` s'en charge pour toi. Précise toujours `encoding="utf-8"` pour éviter les surprises sur les accents.

## Les modes d'ouverture

| Mode | Signification | Si le fichier existe | S'il n'existe pas |
|---|---|---|---|
| `"r"` | lecture (défaut) | lit | ❌ erreur |
| `"w"` | écriture | **écrase tout** | crée |
| `"a"` | ajout (append) | ajoute à la fin | crée |
| `"x"` | création exclusive | ❌ erreur | crée |
| `"r+"` | lecture + écriture | ouvre | ❌ erreur |

> ⚠️ `"w"` **efface** le contenu existant. Pour ajouter sans effacer, c'est `"a"`.

## Lire un fichier

```python
with open("data.txt", "r", encoding="utf-8") as f:
    tout = f.read()          # tout le contenu en une seule chaîne

with open("data.txt", "r", encoding="utf-8") as f:
    lignes = f.readlines()   # une liste, une entrée par ligne

# ⭐ La méthode recommandée : lire ligne par ligne (économe en mémoire)
with open("data.txt", "r", encoding="utf-8") as f:
    for ligne in f:
        print(ligne.strip())   # .strip() enlève le \n de fin
```

## Écrire dans un fichier

```python
with open("sortie.txt", "w", encoding="utf-8") as f:
    f.write("Première ligne\n")    # \n = saut de ligne (pas automatique)
    f.write("Deuxième ligne\n")

# Écrire plusieurs lignes d'un coup
lignes = ["a\n", "b\n", "c\n"]
with open("sortie.txt", "w", encoding="utf-8") as f:
    f.writelines(lignes)
```

> `write()` n'ajoute **pas** de saut de ligne : il faut mettre `\n` soi-même.

## Cas concrets : JSON et CSV

Les deux formats les plus courants en automatisation.

```python
import json
# Lire du JSON -> dictionnaire Python
with open("config.json", "r", encoding="utf-8") as f:
    config = json.load(f)
# Écrire un dictionnaire -> JSON
with open("config.json", "w", encoding="utf-8") as f:
    json.dump(config, f, indent=2, ensure_ascii=False)

import csv
with open("data.csv", newline="", encoding="utf-8") as f:
    for ligne in csv.DictReader(f):   # chaque ligne devient un dict
        print(ligne["nom"])
```

## Gérer les erreurs de fichier

```python
try:
    with open("absent.txt") as f:
        ...
except FileNotFoundError:
    print("Le fichier n'existe pas.")
```

→ voir [[Exceptions]].

## Points clés

- Toujours `with open(...)` → fermeture automatique.
- Toujours préciser `encoding="utf-8"`.
- `"w"` **écrase**, `"a"` **ajoute**.
- `write()` n'ajoute pas de `\n`, il faut le mettre.
- Parcourir `for ligne in f:` pour les gros fichiers (économe en mémoire).

## Liens

- [[Exceptions]] · [[Manipuler des données JSON]]
- [[🐍 Python (MOC)]]
