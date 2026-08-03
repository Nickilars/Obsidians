---
created: 22.06.2026 | 13:52
tags:
  - python
  - fonction
---
# Écrire des fonctions

## Définition / À quoi ça sert

Une <mark style="background: #ADCCFFA6;">fonction</mark> est un bloc de code **nommé et réutilisable**. On l'écrit une fois, on l'appelle autant de fois qu'on veut. Cela évite la répétition et rend le code plus lisible et organisé.

On la définit avec le mot-clé `def`.

```python
def dire_bonjour(nom):
    return f"Bonjour, {nom} !"

message = dire_bonjour("Alice")   # appel de la fonction
print(message)                    # Bonjour, Alice !
```

Vocabulaire :
- <mark style="background: #FF5582A6;">Paramètre</mark> : la variable dans la définition (`nom`).
- <mark style="background: #BBFABBA6;">Argument</mark> : la valeur passée à l'appel (`"Alice"`).
- `return` : la valeur **renvoyée**. Sans `return`, la fonction renvoie `None`.

## Paramètres : les différentes formes

### Valeurs par défaut

Si l'argument n'est pas fourni à l'appel, la valeur par défaut est utilisée.

```python
def saluer(nom, salutation="Bonjour"):
    return f"{salutation}, {nom} !"

saluer("Alice")               # "Bonjour, Alice !"
saluer("Bob", "Salut")        # "Salut, Bob !"
```

### Arguments positionnels vs nommés

```python
saluer("Bob", "Salut")              # positionnel (l'ordre compte)
saluer(nom="Bob", salutation="Hey") # nommé (l'ordre n'importe plus, plus lisible)
```

### `*args` et `**kwargs` : un nombre variable d'arguments

```python
def additionner(*nombres):       # *args : reçoit un TUPLE de tous les arguments
    return sum(nombres)
additionner(1, 2, 3, 4)          # 10

def config(**options):           # **kwargs : reçoit un DICT des arguments nommés
    for cle, val in options.items():
        print(f"{cle} = {val}")
config(debug=True, niveau=3)
```

## Retourner plusieurs valeurs

La fonction renvoie un [[Tuples|tuple]], qu'on déballe à l'appel :

```python
def min_max(nombres):
    return min(nombres), max(nombres)

mini, maxi = min_max([4, 1, 8])   # mini=1, maxi=8
```

## La portée des variables (scope)

Une variable créée **dans** une fonction est **locale** : elle n'existe pas à l'extérieur.

```python
def f():
    x = 10        # locale à f
    return x

f()
print(x)          # ❌ NameError : x n'existe pas ici
```

> [!warning] Piège : argument par défaut mutable
> Ne **jamais** mettre une liste/dict comme valeur par défaut : elle est partagée entre tous les appels.
> ```python
> def ajouter(x, liste=[]):   # ❌ piège
>     liste.append(x)
>     return liste
> ```
> Utiliser `None` à la place :
> ```python
> def ajouter(x, liste=None):
>     if liste is None:
>         liste = []
>     liste.append(x)
>     return liste
> ```

## Documenter une fonction (docstring)

Une chaîne juste sous le `def` décrit ce que fait la fonction.

```python
def aire_cercle(rayon):
    """Calcule l'aire d'un cercle à partir de son rayon."""
    return 3.14159 * rayon ** 2
```

## Les fonctions lambda (anonymes)

Une fonction courte, sur une ligne, sans nom. Utile avec `map`, `filter`, `sorted`.

```python
carre = lambda x: x ** 2
carre(5)    # 25

# typiquement comme clé de tri :
mots = ["python", "go", "rust"]
mots.sort(key=lambda m: len(m))   # trie par longueur
```

## Points clés

- `def nom(params):` … `return valeur`. Sans `return` → renvoie `None`.
- **Paramètre** (définition) vs **argument** (appel).
- Valeurs par défaut, arguments nommés, `*args` (tuple), `**kwargs` (dict).
- Une variable locale n'existe pas hors de la fonction.
- Jamais de liste/dict comme valeur par défaut → utiliser `None`.

## Liens

- [[Tuples]] · [[Décorateurs]]
- [[POO - Les bases]]
- [[🐍 Python (MOC)]]
