---
created: 22.06.2026 | 13:52
tags:
  - python
  - bases
  - variable
---
# Premiers pas & variables

## Pourquoi Python ?

Python est l'un des langages les plus **accessibles** pour débuter : sa syntaxe est lisible, proche de l'anglais. C'est aussi un atout pro majeur en **automatisation, DevOps, SRE, data science et sécurité**. Créé en 1991 par Guido van Rossum.

Deux particularités à retenir d'emblée :
- <mark style="background: #ADCCFFA6;">Indentation stricte</mark> : Python n'utilise pas d'accolades `{}`. Ce sont les **espaces en début de ligne** qui délimitent les blocs. Une mauvaise indentation = une erreur.
- <mark style="background: #ADCCFFA6;">Typage dynamique</mark> : on ne déclare pas le type d'une variable, Python le devine à partir de la valeur.

```python
if 5 > 3:
    print("5 est plus grand que 3")   # ce bloc appartient au if grâce à l'indentation
```

## Premier programme

Crée un fichier `hello.py` :

```python
print("Hello, World!")
```

Puis exécute-le depuis un terminal :

```bash
python hello.py        # ou python3 hello.py selon le système
python --version       # vérifier la version installée (ex: Python 3.12.1)
```

## Déclarer une variable

Une <mark style="background: #ADCCFFA6;">variable</mark> est un nom qui pointe vers une valeur. En Python, on l'écrit `nom = valeur` — pas besoin d'indiquer le type.

```python
nom = "Alice"       # str  (chaîne de caractères)
age = 30            # int  (entier)
taille = 1.75       # float (nombre à virgule)
est_majeur = True   # bool (booléen : True ou False)
```

> [!info] Règles de nommage
> - Sensible à la casse : `nom` et `Nom` sont **deux** variables différentes.
> - Lettres, chiffres, `_` autorisés ; **ne peut pas commencer par un chiffre**.
> - Choisis des noms **parlants** (`age_utilisateur` plutôt que `a`).

## Les types de base

| Type | Sert à | Exemple |
|---|---|---|
| `int` | nombres entiers | `42`, `-7` |
| `float` | nombres décimaux | `3.14` |
| `str` | texte (entre `"` ou `'`) | `"Bonjour"` |
| `bool` | vrai / faux | `True`, `False` |

### Convertir un type en un autre (*casting*)

Très fréquent : une saisie utilisateur est toujours du texte (`str`), il faut souvent la convertir.

```python
texte = "123"
nombre = int(texte)     # texte "123" -> entier 123
decimal = float(texte)  # -> 123.0
age_texte = str(30)     # entier 30 -> texte "30"
```

## Commentaires

Tout ce qui suit `#` est ignoré à l'exécution. Sert à expliquer le code.

```python
# Ceci est un commentaire
nom = "Alice"  # commentaire en fin de ligne
```

## Opérations de base

### Mathématiques

```python
a, b = 10, 3
a + b     # 13   addition
a - b     # 7    soustraction
a * b     # 30   multiplication
a / b     # 3.333...  division (donne TOUJOURS un float)
a // b    # 3    division entière (sans le reste)
a % b     # 1    modulo (le reste de la division)
a ** b    # 1000 puissance (10^3)
```

### Chaînes de caractères

```python
"Bonjour" + ", " + "Python"   # "Bonjour, Python"  (concaténation)
len("Bonjour")                # 7   (longueur)
"Bonjour"[0]                  # "B" (indexation, commence à 0)
"Python"[0:3]                 # "Pyt" (découpage / slicing)
```

### Logiques

```python
True and False   # False  -> vrai si LES DEUX sont vrais
True or False    # True   -> vrai si AU MOINS UN est vrai
not True         # False  -> inverse
```

### Priorité des opérations

Comme en maths : `*` et `/` avant `+` et `-`. Les **parenthèses** changent l'ordre.

```python
5 + 2 * 3      # 11  (le * d'abord)
(5 + 2) * 3    # 21  (les parenthèses d'abord)
```

## Bonnes pratiques pour un script

- **Shebang** (Linux/macOS) en 1ʳᵉ ligne pour lancer le script directement :
  ```python
  #!/usr/bin/env python3
  ```
  puis `chmod +x mon_script.py` et on l'exécute via `./mon_script.py`.
- Un petit **en-tête** (auteur, date, but) en haut des scripts importants.

## Points clés

- L'**indentation définit les blocs** — pas d'accolades.
- Typage **dynamique** : `x = 10` suffit, pas de déclaration de type.
- `/` donne toujours un `float` ; `//` pour la division entière.
- Toujours **convertir** une saisie utilisateur (`int(...)`, `float(...)`) avant de calculer.

## Liens

- [[Structures de données (collections)]]
- [[Formatage de chaînes (f-strings)]]
- [[Fonctions]]
- [[🐍 Python (MOC)]]
