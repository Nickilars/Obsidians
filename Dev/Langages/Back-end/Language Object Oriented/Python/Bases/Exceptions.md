---
created: 22.06.2026 | 13:52
tags:
  - python
  - exceptions
  - erreurs
---
# Gérer les exceptions

## Définition / À quoi ça sert

Une <mark style="background: #FF5582A6;">exception</mark> est une **erreur qui survient pendant l'exécution** : diviser par zéro, ouvrir un fichier inexistant, convertir `"abc"` en nombre… Par défaut, l'exception **arrête** le programme.

La gestion des exceptions permet d'**anticiper** ces erreurs pour que le script continue proprement au lieu de planter.

```python
nombre = int("abc")   # ❌ ValueError : le programme s'arrête net
```

## Le bloc `try / except`

On place le code « à risque » dans `try`, et la réaction à l'erreur dans `except`.

```python
try:
    age = int(input("Votre âge : "))
    print(f"L'an prochain vous aurez {age + 1} ans")
except ValueError:
    print("Ce n'est pas un nombre valide.")
```

> Si une erreur survient dans `try`, Python saute directement au `except` correspondant. S'il n'y a pas d'erreur, le `except` est ignoré.

## Attraper plusieurs types d'erreurs

Chaque type d'erreur a un nom (`ValueError`, `ZeroDivisionError`, `FileNotFoundError`, `KeyError`…). On les traite séparément.

```python
try:
    resultat = 10 / diviseur
except ZeroDivisionError:
    print("Division par zéro impossible.")
except TypeError:
    print("Type incorrect.")
```

> [!warning] Évite le `except` nu
> ```python
> except:          # ❌ attrape TOUT, même Ctrl+C, masque les vrais bugs
> except Exception as e:   # ✅ acceptable, et on garde le message
>     print(f"Erreur : {e}")
> ```
> Mieux vaut **cibler** l'erreur attendue (`except ValueError`) que tout attraper aveuglément.

## `else` et `finally`

```python
try:
    fichier = open("data.txt")
except FileNotFoundError:
    print("Fichier introuvable")
else:
    print("Ouverture réussie")   # exécuté SEULEMENT si aucune erreur
finally:
    print("Toujours exécuté")    # exécuté DANS TOUS LES CAS (nettoyage)
```

| Bloc | Quand il s'exécute |
|---|---|
| `try` | toujours (le code à risque) |
| `except` | seulement si l'erreur correspondante survient |
| `else` | seulement si **aucune** erreur |
| `finally` | **toujours**, erreur ou non (ex. fermer un fichier) |

## Déclencher une exception : `raise`

Pour signaler soi-même une erreur (ex. argument invalide) :

```python
def racine(x):
    if x < 0:
        raise ValueError("x doit être positif")
    return x ** 0.5
```

## Récupérer le message d'erreur

```python
try:
    1 / 0
except ZeroDivisionError as e:
    print(f"Détail : {e}")   # Détail : division by zero
```

## Points clés

- `try` = code risqué, `except` = réaction à l'erreur.
- **Cibler** le type d'erreur (`except ValueError`) plutôt qu'un `except` nu.
- `finally` s'exécute **toujours** → idéal pour le nettoyage (fermer fichier/connexion).
- `raise` pour lever sa propre exception.
- `except ... as e` pour récupérer le message.

## Liens

- [[Fichiers]]
- [[🐍 Python (MOC)]]
