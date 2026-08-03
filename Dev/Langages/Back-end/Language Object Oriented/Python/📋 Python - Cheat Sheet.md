---
created: 22.06.2026 | 13:52
tags:
  - python
  - cheatsheet
---
# 📋 Python — Cheat Sheet

> Mémo de syntaxe pour retrouver vite une commande. Pour comprendre, voir la note pédagogique liée à chaque section. Index complet : [[🐍 Python (MOC)]].

## Variables & types → [[Premiers pas & variables]]

```python
x = 10          # int
y = 3.14        # float
s = "texte"     # str
b = True        # bool

int("42")  float("3.1")  str(42)  bool(0)   # conversions

a + b   a - b   a * b
a / b   # division -> float
a // b  # division entière
a % b   # modulo (reste)
a ** b  # puissance
```

## Collections → [[Structures de données (collections)]]

```python
liste = [1, 2, 3]          # ordonnée, modifiable      -> [[Listes]]
tuple = (1, 2, 3)          # ordonnée, immuable        -> [[Tuples]]
dico  = {"clé": "valeur"}  # paires clé/valeur         -> [[Dictionnaires]]
ens   = {1, 2, 3}          # valeurs uniques, non ordonné
```

## Listes → [[Listes]]

```python
l[0]  l[-1]  l[1:4]  l[::2]  l[::-1]   # accès / slicing
l.append(x)   l.insert(i, x)   l.extend([a, b])
l.remove(x)   l.pop()          del l[i]
len(l)   l.index(x)   x in l   l.count(x)
l.sort()        sorted(l)            # tri en place / nouvelle liste
l.reverse()     l.copy()
[x**2 for x in l if x % 2 == 0]      # compréhension + filtre
```

## Dictionnaires → [[Dictionnaires]]

```python
d["clé"]                 d.get("clé", défaut)
d["clé"] = valeur        del d["clé"]        d.pop("clé")
d.update({"k": "v"})
d.keys()   d.values()    d.items()
for k, v in d.items(): ...
"clé" in d
{x: x**2 for x in range(5)}          # compréhension
```

## Slicing → [[Slicing]]

```python
seq[début:fin:pas]   # début INCLUS, fin EXCLUE
seq[:3]   seq[3:]   seq[:]   seq[::2]   seq[::-1]   seq[-2:]
```

## Conditions & boucles

```python
if x > 0: ...
elif x == 0: ...
else: ...
val = "pair" if x % 2 == 0 else "impair"     # ternaire

for i in range(5): ...                       # 0..4
for i, x in enumerate(liste): ...            # index + valeur
for a, b in zip(l1, l2): ...                 # en parallèle
while cond: ...
break        continue
```

## f-strings → [[Formatage de chaînes (f-strings)]]

```python
f"{nom} a {age} ans"
f"{prix:.2f} €"      # 2 décimales
f"{1000000:,}"       # séparateur de milliers
f"{42:05d}"          # zéros : 00042
f"{0.85:.1%}"        # 85.0%
f"{x = }"            # debug : x = ...
```

## Fonctions → [[Fonctions]]

```python
def f(a, b=10, *args, **kwargs):
    return a + b
return min(l), max(l)                # retourne un tuple
mini, maxi = f(...)                  # déballage
carre = lambda x: x**2               # lambda
```

## Exceptions → [[Exceptions]]

```python
try:
    risque()
except ValueError as e:
    print(e)
else:        # si aucune erreur
    ...
finally:     # toujours
    nettoyer()
raise ValueError("message")
```

## Fichiers → [[Fichiers]]

```python
with open("f.txt", "r", encoding="utf-8") as f:
    for ligne in f:
        print(ligne.strip())
with open("f.txt", "w", encoding="utf-8") as f:
    f.write("ligne\n")
# modes : "r" lire · "w" écraser · "a" ajouter · "x" créer

import json
json.load(f)    json.dump(obj, f, indent=2)
```

## Modules → [[Modules]]

```python
import math
from math import sqrt, pi
import numpy as np

if __name__ == "__main__":
    main()
```

## POO → [[POO - Les bases]]

```python
class Chien:
    def __init__(self, nom):
        self.nom = nom
    def aboyer(self):
        return f"{self.nom} : Wouf"

rex = Chien("Rex")
rex.aboyer()

class Chat(Chien):           # héritage
    def aboyer(self):        # override
        return "Miaou"
```

## Décorateurs → [[Décorateurs]]

```python
import functools
def deco(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

@deco
def f(): ...
```

## Générateurs → [[Générateurs]]

```python
def gen(n):
    for i in range(n):
        yield i
(x**2 for x in range(10))    # générateur ( ) vs liste [ ]
next(g)
```

## Outillage → [[Environnements virtuels]] · [[uv]] · [[Linting & Ruff]]

```bash
python -m venv .venv          # créer un venv
source .venv/bin/activate     # activer (Linux/macOS)
.venv\Scripts\activate        # activer (Windows)
pip install requests
pip freeze > requirements.txt

uv init    uv add X    uv run python main.py    uv sync   # moderne

pytest -v                     # tests
ruff check . --fix            # lint + corrige
ruff format .                 # formate
```
