---
created: 22.06.2026 | 13:52
tags:
  - python
  - modules
  - packages
---
# Modules et packages

## Définition / À quoi ça sert

Quand un script grossit, on le **découpe** en plusieurs fichiers réutilisables :
- un <mark style="background: #ADCCFFA6;">module</mark> = un fichier `.py`.
- un <mark style="background: #ADCCFFA6;">package</mark> = un dossier contenant plusieurs modules.

Cela rend le code organisé, réutilisable et plus facile à maintenir.

## Importer un module

```python
import math                 # importe tout le module
math.sqrt(16)               # 4.0  -> on préfixe par math.

from math import sqrt, pi   # importe seulement ce qu'on veut
sqrt(16)                    # 4.0  -> pas de préfixe

import numpy as np          # alias (raccourci de nom)
```

> [!warning] Évite `from module import *`
> Cela importe **tout** sans préfixe et pollue l'espace de noms : on ne sait plus d'où vient quoi, et des noms peuvent se télescoper.

## Créer son propre module

Fichier `outils.py` :

```python
def saluer(nom):
    return f"Bonjour {nom}"

PI = 3.14159
```

Fichier `main.py` (dans le même dossier) :

```python
import outils
print(outils.saluer("Alice"))
print(outils.PI)
```

## Le bloc `if __name__ == "__main__"`

Idiome très courant. Le code à l'intérieur ne s'exécute **que si le fichier est lancé directement**, pas s'il est importé comme module.

```python
def main():
    print("Programme lancé")

if __name__ == "__main__":
    main()      # exécuté seulement via `python main.py`,
                # PAS lors d'un `import main` depuis un autre fichier
```

> Cela permet d'avoir du code de test/lancement dans un fichier sans qu'il se déclenche quand on importe ses fonctions ailleurs.

## Créer un package

Un dossier devient un package. Historiquement il contenait un fichier `__init__.py` (peut être vide) :

```
mon_projet/
├── main.py
└── utils/
    ├── __init__.py
    ├── texte.py
    └── maths.py
```

```python
from utils.maths import additionner
from utils import texte
```

## La bibliothèque standard (à connaître)

Python est « piles incluses » : énormément de modules sont déjà disponibles.

| Module | Pour |
|---|---|
| `os`, `pathlib` | fichiers et chemins |
| `sys` | arguments, interpréteur |
| `json`, `csv` | formats de données |
| `datetime` | dates et heures |
| `random` | aléatoire |
| `re` | expressions régulières → [[Expressions régulières]] |
| `math` | maths |
| `subprocess` | lancer des commandes système |

## Installer un module externe (pip)

Pour les modules qui ne sont pas dans la bibliothèque standard :

```bash
pip install requests
```

→ à faire **dans un environnement virtuel** : voir [[Environnements virtuels]].

## Points clés

- Module = un fichier `.py` ; package = un dossier de modules.
- `import x` (avec préfixe `x.`) ou `from x import y` (sans préfixe).
- Éviter `import *`.
- `if __name__ == "__main__":` = code exécuté seulement en lancement direct.
- `pip install` pour les modules externes, dans un venv.

## Liens

- [[Environnements virtuels]] · [[pip & pipx]]
- [[POO - Les bases]]
- [[🐍 Python (MOC)]]
