---
created: 22.06.2026 | 13:52
tags:
  - python
  - tests
  - qualite
---
# Tester son code (unittest & pytest)

## À quoi ça sert

Un <mark style="background: #ADCCFFA6;">test automatisé</mark> est du code qui vérifie que ton code fait bien ce qu'il doit. Avantage : à chaque modification, tu relances les tests et tu sais **immédiatement** si tu as cassé quelque chose. Indispensable dès qu'un projet grandit.

On teste typiquement le résultat d'une fonction : « pour cette entrée, j'attends ce résultat ».

## La fonction à tester

```python
# calculs.py
def additionner(a, b):
    return a + b
```

## Avec `unittest` (inclus dans Python)

On crée une classe qui hérite de `unittest.TestCase`, avec une méthode `test_...` par cas.

```python
# test_calculs.py
import unittest
from calculs import additionner

class TestAdditionner(unittest.TestCase):
    def test_positifs(self):
        self.assertEqual(additionner(2, 3), 5)

    def test_negatifs(self):
        self.assertEqual(additionner(-1, -1), -2)

if __name__ == "__main__":
    unittest.main()
```

Lancer :

```bash
python -m unittest test_calculs.py
python -m unittest discover        # découvre tous les test_*.py
```

### Les assertions courantes

| Assertion | Vérifie que… |
|---|---|
| `assertEqual(a, b)` | `a == b` |
| `assertTrue(x)` / `assertFalse(x)` | `x` est vrai / faux |
| `assertIn(x, liste)` | `x` est dans `liste` |
| `assertRaises(Erreur)` | une exception est levée |
| `assertIsNone(x)` | `x` est `None` |

## Avec `pytest` (recommandé)

`pytest` est un outil externe plus simple et plus populaire : pas de classe, juste des fonctions `test_...` et le mot-clé `assert`.

```bash
pip install pytest
```

```python
# test_calculs.py
from calculs import additionner

def test_positifs():
    assert additionner(2, 3) == 5

def test_negatifs():
    assert additionner(-1, -1) == -2
```

Lancer :

```bash
pytest                 # découvre et lance tous les tests
pytest -v              # mode détaillé
pytest test_calculs.py # un seul fichier
```

> [!tip] unittest ou pytest ?
> `unittest` est intégré (rien à installer). `pytest` est plus concis (`assert` au lieu de `self.assertEqual`) et plus riche → **préféré** dans la majorité des projets modernes.

## La convention AAA (Arrange, Act, Assert)

Structure un test en 3 temps pour le garder lisible :

```python
def test_panier():
    panier = Panier()          # Arrange : préparer
    panier.ajouter("pomme")    # Act     : exécuter l'action
    assert panier.total() == 1 # Assert  : vérifier le résultat
```

## Points clés

- Un test vérifie automatiquement qu'une fonction renvoie le résultat attendu.
- `unittest` : intégré, classes + `self.assertEqual`.
- `pytest` : externe, fonctions + `assert`, plus simple → recommandé.
- Nommer les fichiers `test_*.py` pour la découverte automatique.
- Structure AAA : préparer → agir → vérifier.

## Liens

- [[Linting & Ruff]] · [[Fonctions]]
- [[🐍 Python (MOC)]]
