---
created: 22.06.2026 | 13:52
tags:
  - python
  - decorateur
  - avance
---
# Les décorateurs

## Définition / À quoi ça sert

Un <mark style="background: #ADCCFFA6;">décorateur</mark> est une fonction qui **enveloppe une autre fonction** pour lui ajouter un comportement, **sans modifier son code**. On le reconnaît au symbole `@` placé au-dessus d'une fonction.

Usages typiques : mesurer un temps d'exécution, journaliser (log), vérifier des droits, mettre en cache… On l'« accroche » à plein de fonctions sans dupliquer la logique.

## Le prérequis : une fonction peut en recevoir une autre

En Python, une fonction est une valeur comme une autre : on peut la passer en argument et en renvoyer une.

```python
def dire_bonjour():
    print("Bonjour")

f = dire_bonjour    # f pointe vers la fonction (sans parenthèses !)
f()                 # Bonjour
```

## Un décorateur, pas à pas

Le décorateur reçoit une fonction et en renvoie une nouvelle qui l'« emballe ».

```python
def mon_decorateur(fonction):
    def wrapper():
        print("Avant l'appel")
        fonction()                 # on exécute la fonction d'origine
        print("Après l'appel")
    return wrapper

@mon_decorateur
def dire_bonjour():
    print("Bonjour")

dire_bonjour()
# Affiche :
# Avant l'appel
# Bonjour
# Après l'appel
```

> `@mon_decorateur` au-dessus de `dire_bonjour` est juste un raccourci pour :
> `dire_bonjour = mon_decorateur(dire_bonjour)`.

## Gérer les arguments avec `*args, **kwargs`

Pour décorer **n'importe quelle** fonction (quels que soient ses arguments), le wrapper doit accepter et transmettre tous les arguments.

```python
import functools

def chronometre(fonction):
    @functools.wraps(fonction)          # préserve nom/docstring de l'originale
    def wrapper(*args, **kwargs):
        import time
        debut = time.perf_counter()
        resultat = fonction(*args, **kwargs)   # transmet les arguments
        duree = time.perf_counter() - debut
        print(f"{fonction.__name__} a pris {duree:.4f}s")
        return resultat                  # n'oublie pas de renvoyer le résultat
    return wrapper

@chronometre
def calcul_lourd(n):
    return sum(range(n))

calcul_lourd(1_000_000)
```

> [!tip] `@functools.wraps`
> Sans lui, la fonction décorée perd son nom et sa docstring (elle devient « wrapper »). Mets-le **toujours** sur tes décorateurs.

## Décorateurs intégrés courants

| Décorateur | Effet |
|---|---|
| `@property` | transforme une méthode en attribut (lecture) |
| `@staticmethod` | méthode sans `self` (ne dépend pas de l'objet) |
| `@classmethod` | méthode liée à la classe, reçoit `cls` |
| `@functools.cache` | met en cache les résultats (mémoïsation) |

## Points clés

- `@decorateur` = `fonction = decorateur(fonction)`.
- Un décorateur **enveloppe** une fonction pour ajouter un comportement avant/après.
- Le wrapper doit utiliser `*args, **kwargs` et **renvoyer** le résultat.
- Toujours `@functools.wraps(fonction)` pour préserver l'identité de l'originale.

## Liens

- [[Fonctions]] · [[Générateurs]]
- [[🐍 Python (MOC)]]
