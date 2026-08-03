---
created: 22.06.2026 | 13:52
tags:
  - python
  - collections
  - liste
---
# Les listes en Python

## Définition / À quoi ça sert

Une <mark style="background: #ADCCFFA6;">liste</mark> est une structure de données qui stocke **plusieurs éléments dans une seule variable**, dans un ordre défini. C'est la collection la plus utilisée en Python.

Ses 3 caractéristiques essentielles :
- <mark style="background: #BBFABBA6;">Ordonnée</mark> : chaque élément a une position (un *index*).
- <mark style="background: #BBFABBA6;">Modifiable (mutable)</mark> : on peut ajouter, supprimer, changer des éléments après création.
- <mark style="background: #BBFABBA6;">Hétérogène</mark> : elle peut mélanger des types (entiers, chaînes, booléens, autres listes…).

On la reconnaît à ses **crochets** `[ ]`.

## Créer une liste

```python
ma_liste = []                       # liste vide
ma_liste = [10, 20, 30, 40, 50]     # avec des valeurs
ma_liste = [1, "texte", True, 3.14] # types mélangés
ma_liste = list(range(10))          # [0, 1, 2, ..., 9] via range()
```

## Accéder aux éléments (indexation)

L'index **commence à 0**. Les index négatifs partent de la fin (`-1` = dernier).

```python
ma_liste = [10, 20, 30, 40, 50]
print(ma_liste[0])    # 10  (premier)
print(ma_liste[2])    # 30
print(ma_liste[-1])   # 50  (dernier)
print(ma_liste[-2])   # 40
```

Le découpage (*slicing*) extrait une sous-liste — voir [[Slicing]] :

```python
ma_liste[1:4]     # [20, 30, 40]   -> de l'index 1 inclus à 4 exclu
ma_liste[0:5:2]   # [10, 30, 50]   -> avec un pas de 2
```

## Ajouter et supprimer des éléments

| Méthode | Effet | Exemple |
|---|---|---|
| `append(x)` | Ajoute `x` à la **fin** | `l.append(60)` |
| `insert(i, x)` | Insère `x` à l'**index** `i` | `l.insert(1, 15)` |
| `extend([...])` | Ajoute **plusieurs** éléments | `l.extend([70, 80])` |
| `remove(x)` | Supprime la **1ʳᵉ occurrence** de `x` | `l.remove(15)` |
| `pop(i)` | Supprime **et retourne** l'élément à `i` (défaut : le dernier) | `x = l.pop()` |
| `del l[i]` | Supprime par index (ou par slice : `del l[1:3]`) | `del l[0]` |

```python
ma_liste = [10, 20, 30]
ma_liste.append(40)        # [10, 20, 30, 40]
ma_liste.insert(1, 15)     # [10, 15, 20, 30, 40]
ma_liste.extend([50, 60])  # [10, 15, 20, 30, 40, 50, 60]
ma_liste.remove(15)        # [10, 20, 30, 40, 50, 60]
dernier = ma_liste.pop()   # dernier = 60
```

## Modifier des éléments

### Modifier un seul élément

On vise sa position avec l'index et on lui assigne une nouvelle valeur.

```python
ma_liste = [10, 20, 30, 40]
ma_liste[1] = 45
# ma_liste vaut maintenant [10, 45, 30, 40]
#                               ^-- l'élément d'index 1 (20) est devenu 45
```

### Modifier plusieurs éléments avec le slicing

Rappel : la tranche `[1:3]` désigne les éléments des index **1 et 2** (le `3` est **exclu**). Quand on assigne une liste à cette tranche, Python **remplace ces éléments-là** par les nouvelles valeurs.

```python
ma_liste = [10, 20, 30, 40]
ma_liste[1:3] = [35, 55]
# ma_liste vaut maintenant [10, 35, 55, 40]
```

Décortiquons :

| Index | Avant | Couvert par `[1:3]` ? | Après |
|---|---|---|---|
| 0 | 10 | non | 10 |
| 1 | 20 | **oui** → remplacé par 35 | 35 |
| 2 | 30 | **oui** → remplacé par 55 | 55 |
| 3 | 40 | non | 40 |

> Donc oui : `ma_liste[1:3] = [35, 55]` remplace les valeurs aux index 1 et 2 (ici `20` et `30`) par `35` et `55`. Ce ne sont **pas** les « 2ᵉ et 3ᵉ valeurs au sens humain » mais bien les **index 1 et 2** (souviens-toi : on compte à partir de 0).

> [!info] La tranche et la nouvelle liste peuvent avoir des tailles différentes
> Contrairement à `ma_liste[1] = ...` (un pour un), le slicing n'oblige pas à remplacer autant d'éléments qu'on en fournit. Si on donne plus de valeurs que la tranche n'en couvre, la liste **s'agrandit** ; si on en donne moins, elle **rétrécit**.
> ```python
> ma_liste = [10, 20, 30, 40]
> ma_liste[1:3] = [99]          # 2 éléments remplacés par 1 seul
> # -> [10, 99, 40]   (la liste a rétréci)
> ```

### Insérer sans rien remplacer : une tranche « vide »

Quand la tranche est vide — début et fin **identiques**, comme `[2:2]` — elle ne couvre **aucun** élément. L'assignation **insère** alors les nouvelles valeurs à cette position, sans rien écraser.

```python
ma_liste = [10, 20, 30, 40]
ma_liste[2:2] = [88, 99]
# ma_liste vaut maintenant [10, 20, 88, 99, 30, 40]
#                                  ^^^^^^-- insérés AVANT l'index 2, rien n'est supprimé
```

## Fonctions et méthodes utiles

```python
len(ma_liste)            # nombre d'éléments
ma_liste.index(30)       # position de 30 (ValueError si absent)
20 in ma_liste           # True / False : présence d'un élément
ma_liste.count(20)       # nombre d'occurrences de 20
ma_liste.sort()          # trie EN PLACE (croissant)
ma_liste.sort(reverse=True)  # décroissant
ma_liste.reverse()       # inverse l'ordre
sorted(ma_liste)         # renvoie une NOUVELLE liste triée (n'altère pas l'originale)
```

## Parcourir une liste

```python
# Le plus courant : boucle for
for element in ma_liste:
    print(element)

# Avec l'index ET la valeur : enumerate()
for index, element in enumerate(ma_liste):
    print(f"Index {index} : {element}")
```

## Listes imbriquées (listes de listes)

Utile pour des matrices ou tableaux à 2 dimensions. On indexe sur deux niveaux.

```python
matrice = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
print(matrice[0])      # [1, 2, 3]
print(matrice[0][1])   # 2

for ligne in matrice:
    for valeur in ligne:
        print(valeur)
```

## Les compréhensions de liste

Une façon **concise et rapide** de créer une liste à partir d'une autre. Syntaxe : `[expression for élément in itérable if condition]`.

```python
carres = [x ** 2 for x in range(5)]          # [0, 1, 4, 9, 16]
pairs  = [x for x in ma_liste if x % 2 == 0] # filtrage

# Aplatir une liste imbriquée
plat = [v for ligne in matrice for v in ligne]
```

> [!tip] À privilégier
> Les compréhensions de liste sont plus lisibles et souvent plus performantes qu'une boucle `for` classique pour créer/transformer une liste.

## Copier une liste (piège classique)

En Python, une liste est passée **par référence** : `b = a` ne crée pas une copie, les deux pointent vers la même liste.

```python
copie = ma_liste.copy()      # ou ma_liste[:]  -> copie de surface (shallow)

# Listes imbriquées -> il faut une copie PROFONDE
import copy
copie_profonde = copy.deepcopy(matrice)
```

## Points clés

- Index à partir de **0**, index négatifs depuis la fin.
- `sort()`/`reverse()` modifient **en place** ; `sorted()`/`reversed()` renvoient une **nouvelle** liste.
- **Ne pas modifier** une liste pendant qu'on la parcourt → créer une nouvelle liste à la place.
- `b = a` ≠ copie. Utiliser `.copy()` (surface) ou `copy.deepcopy()` (imbriquée).
- `" ".join(liste_de_chaines)` pour assembler des chaînes (plus rapide que `+`).

## Liens

- [[Structures de données (collections)]]
- [[Tuples]] · [[Dictionnaires]] · [[Slicing]]
- [[Fonctions]]
- [[🐍 Python (MOC)]]
