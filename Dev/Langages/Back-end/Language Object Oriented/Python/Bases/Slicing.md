---
created: 22.06.2026 | 13:52
tags:
  - python
  - slicing
  - liste
---
# Le slicing (découpage)

## Définition / À quoi ça sert

Le <mark style="background: #ADCCFFA6;">slicing</mark> (« découpage en tranches ») permet d'extraire une **partie** d'une séquence ([[Listes|liste]], [[Tuples|tuple]] ou chaîne de caractères) en une seule expression.

La syntaxe est : `sequence[début:fin:pas]`

- `début` : index où la tranche **commence** (inclus). Défaut : 0.
- `fin` : index où la tranche **s'arrête** (⚠️ **exclu**). Défaut : la fin.
- `pas` : de combien on avance à chaque fois. Défaut : 1.

> **La règle d'or :** `début` est inclus, `fin` est exclu. `[2:5]` prend les index 2, 3, 4 — **pas** le 5.

## Exemples pas à pas

Prenons `lettres = ['a', 'b', 'c', 'd', 'e', 'f']` (index 0 à 5) :

```python
lettres[1:4]    # ['b', 'c', 'd']   index 1,2,3 (4 exclu)
lettres[:3]     # ['a', 'b', 'c']   du début à l'index 3 exclu
lettres[3:]     # ['d', 'e', 'f']   de l'index 3 jusqu'à la fin
lettres[:]      # copie complète de la liste
```

### Avec un pas

```python
lettres[0:6:2]  # ['a', 'c', 'e']   un élément sur deux
lettres[::2]    # ['a', 'c', 'e']   pareil, début/fin par défaut
```

### Index négatifs et inversion

Un index négatif compte **depuis la fin** (`-1` = dernier).

```python
lettres[-2:]    # ['e', 'f']        les deux derniers
lettres[:-1]    # ['a','b','c','d','e']  tout sauf le dernier
lettres[::-1]   # ['f','e','d','c','b','a']  ⭐ inverse la séquence !
```

> [!tip] L'astuce à retenir
> `[::-1]` est l'idiome Python pour **inverser** une liste ou une chaîne :
> ```python
> "Bonjour"[::-1]   # "ruojnoB"
> ```

## Le slicing fonctionne aussi sur les chaînes

```python
mot = "Python"
mot[0:3]     # "Pyt"
mot[-3:]     # "hon"
```

## Slicing en assignation (listes uniquement)

Sur une **liste** (modifiable), on peut aussi *écrire* sur une tranche pour remplacer, insérer ou supprimer. C'est détaillé dans [[Listes#Modifier des éléments]] :

```python
nums = [10, 20, 30, 40]
nums[1:3] = [99]     # remplace les index 1 et 2 par un seul élément -> [10, 99, 40]
nums[1:1] = [5]      # tranche vide -> insère sans rien écraser -> [10, 5, 99, 40]
```

## Points clés

- `[début:fin:pas]` — **début inclus, fin exclue**.
- Valeurs par défaut : `début=0`, `fin=len`, `pas=1`.
- Index négatifs = depuis la fin.
- `[::-1]` inverse la séquence ; `[:]` la copie.

## Liens

- [[Listes]] · [[Tuples]]
- [[🐍 Python (MOC)]]
