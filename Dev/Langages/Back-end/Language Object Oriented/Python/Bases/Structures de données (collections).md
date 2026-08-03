---
created: 22.06.2026 | 13:52
tags:
  - python
  - collections
  - structures-de-controle
---
# Structures de contrôle & collections

Cette note fait le pont entre les variables simples et les **collections** (qui stockent plusieurs valeurs). On y voit d'abord comment faire **réagir** un programme (conditions, boucles), puis un panorama des 4 collections de Python.

## Conditions : `if` / `elif` / `else`

Le programme choisit un chemin selon qu'une condition est vraie ou fausse.

```python
age = 20
if age >= 18:
    print("Majeur")
elif age >= 13:
    print("Adolescent")
else:
    print("Enfant")
```

Opérateurs de comparaison : `==` (égal), `!=` (différent), `<`, `>`, `<=`, `>=`.
Opérateurs logiques : `and`, `or`, `not`.

```python
if age >= 18 and possede_permis:
    print("Peut conduire")
```

## Boucles

### `for` — répéter pour chaque élément

```python
for i in range(5):        # 0, 1, 2, 3, 4
    print(i)

for fruit in ["pomme", "kiwi"]:
    print(fruit)
```

> `range(début, fin, pas)` : `fin` est **exclue**. `range(2, 10, 2)` → 2, 4, 6, 8.

### `while` — répéter tant qu'une condition est vraie

```python
compteur = 0
while compteur < 3:
    print(compteur)
    compteur += 1     # ⚠️ sans cette ligne, boucle infinie !
```

### Contrôler une boucle

```python
for x in range(10):
    if x == 5:
        break       # arrête complètement la boucle
    if x % 2 == 0:
        continue    # saute à l'itération suivante
    print(x)
```

## Les 4 collections de Python

C'est le point le plus important à mémoriser. Chacune a un usage précis :

| Collection | Syntaxe | Ordonnée ? | Modifiable ? | Doublons ? | Pour quoi faire |
|---|---|---|---|---|---|
| **Liste** | `[1, 2, 3]` | ✅ oui | ✅ oui | ✅ oui | séquence qu'on modifie souvent → [[Listes]] |
| **Tuple** | `(1, 2, 3)` | ✅ oui | ❌ non | ✅ oui | valeurs fixes, protégées → [[Tuples]] |
| **Dictionnaire** | `{"clé": "val"}` | ✅ oui* | ✅ oui | clés uniques | associer clé → valeur → [[Dictionnaires]] |
| **Ensemble (set)** | `{1, 2, 3}` | ❌ non | ✅ oui | ❌ non | valeurs uniques, opérations d'ensembles |

\* Les dictionnaires conservent l'ordre d'insertion depuis Python 3.7.

### L'ensemble (set) en bref

Idéal pour **supprimer les doublons** et tester l'appartenance.

```python
nombres = [1, 2, 2, 3, 3, 3]
uniques = set(nombres)    # {1, 2, 3}

a = {1, 2, 3}
b = {2, 3, 4}
a & b    # {2, 3}     intersection (présents dans les deux)
a | b    # {1, 2, 3, 4} union
a - b    # {1}        différence
```

## Points clés

- `range(fin)` exclut `fin` ; commence à 0 par défaut.
- `while` → toujours prévoir une condition de sortie (sinon boucle infinie).
- Choisir la bonne collection : **liste** (modifiable), **tuple** (figé), **dict** (clé→valeur), **set** (unique).

## Liens

- [[Listes]] · [[Tuples]] · [[Dictionnaires]] · [[Slicing]]
- [[Fonctions]]
- [[🐍 Python (MOC)]]
