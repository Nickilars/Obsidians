---
created: 22.06.2026 | 13:52
tags:
  - python
  - collections
  - tuple
---
# Les tuples en Python

## Définition / À quoi ça sert

Un <mark style="background: #ADCCFFA6;">tuple</mark> est comme une [[Listes|liste]]… mais **non modifiable** (*immuable*). Une fois créé, on ne peut plus ajouter, retirer ni changer ses éléments.

On l'utilise pour des données qui **ne doivent pas changer** : coordonnées `(x, y)`, une date `(année, mois, jour)`, une ligne de configuration. L'immuabilité est une **protection** : elle garantit que la valeur reste intacte.

On le reconnaît à ses **parenthèses** `( )`.

## Créer un tuple

```python
point = (3, 5)
couleur = (255, 128, 0)
seul = ("x",)        # ⚠️ tuple à UN élément : la virgule est obligatoire
vide = ()
sans_parentheses = 1, 2, 3   # les parenthèses sont optionnelles
```

> [!warning] Le piège du tuple à un seul élément
> `("x")` n'est **pas** un tuple, c'est juste la chaîne `"x"` entre parenthèses. Pour un tuple d'un élément, il faut la virgule : `("x",)`.

## Accéder aux éléments

Comme une liste : indexation à partir de 0, slicing possible (lecture seule).

```python
point = (3, 5)
point[0]      # 3
point[-1]     # 5
point[0:1]    # (3,)
```

## Ce qu'on NE peut PAS faire

```python
point = (3, 5)
point[0] = 9      # ❌ TypeError : un tuple est immuable
point.append(7)   # ❌ AttributeError : pas de méthode append
```

## Le déballage (unpacking) — l'usage le plus utile

On peut affecter chaque élément d'un tuple à une variable d'un coup :

```python
point = (3, 5)
x, y = point      # x vaut 3, y vaut 5

# Échanger deux variables sans variable temporaire :
a, b = 1, 2
a, b = b, a       # a vaut 2, b vaut 1
```

C'est exactement ce qui se passe quand une fonction « retourne plusieurs valeurs » : elle retourne en réalité un tuple.

```python
def min_max(nombres):
    return min(nombres), max(nombres)   # retourne un tuple

mini, maxi = min_max([4, 1, 8])   # mini=1, maxi=8
```

## Méthodes disponibles

Seulement deux (puisqu'on ne peut pas modifier) :

```python
t = (1, 2, 2, 3)
t.count(2)    # 2  -> nombre d'occurrences
t.index(3)    # 3  -> position de l'élément
```

## Liste ou tuple : lequel choisir ?

| Question | Réponse |
|---|---|
| Les données vont changer ? | → **liste** `[ ]` |
| Les données sont fixes / à protéger ? | → **tuple** `( )` |
| Besoin d'une clé de dictionnaire ? | → **tuple** (une liste ne peut pas être une clé) |

## Points clés

- Tuple = liste **immuable**, avec des `( )`.
- Tuple d'un élément : **la virgule est obligatoire** → `(x,)`.
- Le **déballage** `a, b = tuple` est l'usage star (et le secret du « retour multiple » des fonctions).

## Liens

- [[Listes]] · [[Dictionnaires]] · [[Slicing]]
- [[Fonctions]]
- [[🐍 Python (MOC)]]
