---
created: 22.06.2026 | 13:52
tags:
  - regex
  - outils
  - python
---
# Les expressions régulières (regex)

## Définition / À quoi ça sert

Une <mark style="background: #ADCCFFA6;">expression régulière</mark> (regex) est un **motif** qui décrit une forme de texte. Elle sert à **rechercher, valider, extraire ou remplacer** du texte selon une règle.

Exemples concrets : vérifier qu'un email est bien formé, extraire toutes les dates d'un document, trouver les adresses IP dans un log.

> Les regex sont **universelles** : on les retrouve en Python, JavaScript, dans `grep`, dans VS Code… La syntaxe est quasi identique partout. (Ici, les exemples sont en Python avec le module `re`.)

## Les briques de base

| Motif | Correspond à | Exemple |
|---|---|---|
| `.` | n'importe quel caractère | `a.c` → `abc`, `a7c` |
| `\d` | un chiffre (0-9) | `\d\d` → `42` |
| `\w` | lettre, chiffre ou `_` | `\w+` → `mot_1` |
| `\s` | une espace, tab, retour ligne | |
| `\D` `\W` `\S` | l'inverse (majuscule = négation) | `\D` = non-chiffre |

## Les quantificateurs (combien de fois)

| Motif | Signifie |
|---|---|
| `*` | 0 fois ou plus |
| `+` | 1 fois ou plus |
| `?` | 0 ou 1 fois (optionnel) |
| `{3}` | exactement 3 fois |
| `{2,5}` | entre 2 et 5 fois |
| `{2,}` | au moins 2 fois |

```
\d{4}      -> exactement 4 chiffres (ex : une année 2026)
\d{2,4}    -> entre 2 et 4 chiffres
```

## Ancres et classes

| Motif | Signifie |
|---|---|
| `^` | début de la chaîne |
| `$` | fin de la chaîne |
| `[abc]` | un caractère parmi a, b ou c |
| `[a-z]` | une lettre minuscule |
| `[^abc]` | tout SAUF a, b, c (négation) |
| `(...)` | un groupe (pour capturer ou regrouper) |
| `a|b` | a **ou** b |

## En Python : le module `re`

```python
import re

texte = "Contact : alice@mail.ch et bob@site.com"

# Chercher la 1re occurrence
m = re.search(r"\w+@\w+\.\w+", texte)
if m:
    print(m.group())        # alice@mail.ch

# Trouver TOUTES les occurrences
emails = re.findall(r"\w+@\w+\.\w+", texte)
print(emails)               # ['alice@mail.ch', 'bob@site.com']

# Remplacer
re.sub(r"\d", "*", "Tel 079")    # "Tel ***"

# Vérifier qu'une chaîne entière correspond
re.fullmatch(r"\d{4}", "2026")   # match (année valide)
```

> [!tip] Toujours préfixer par `r"..."`
> Le `r` crée une *raw string* : Python n'interprète pas les `\`. Sans lui, `"\d"` poserait problème. **Toujours** écrire les regex avec `r"..."`.

## Les groupes de capture

Les parenthèses `( )` **capturent** une partie du motif pour la récupérer.

```python
date = "2026-06-22"
m = re.search(r"(\d{4})-(\d{2})-(\d{2})", date)
m.group(1)    # "2026"  (1er groupe)
m.group(2)    # "06"
m.group(3)    # "22"

# Groupes nommés (plus lisible)
m = re.search(r"(?P<annee>\d{4})-(?P<mois>\d{2})", date)
m.group("annee")   # "2026"
```

## Exemples utiles

```python
r"^\d{4}-\d{2}-\d{2}$"                 # date AAAA-MM-JJ
r"^[\w.+-]+@[\w-]+\.[\w.-]+$"          # email (simplifié)
r"\b\d{1,3}(\.\d{1,3}){3}\b"           # adresse IPv4
r"^(\+41|0)\d{9}$"                     # numéro de tél. suisse (simplifié)
```

> [!warning] Greedy vs lazy
> Par défaut les quantificateurs sont **gourmands** (greedy) : ils prennent le plus possible. Ajouter `?` les rend **paresseux** (lazy) : `.*?` prend le moins possible. Utile pour ne pas « déborder » sur du HTML par exemple.

## Points clés

- Une regex décrit un **motif** de texte : rechercher / valider / extraire / remplacer.
- Briques : `\d \w \s`, quantificateurs `* + ? {n}`, ancres `^ $`, classes `[...]`.
- En Python : `re.search`, `re.findall`, `re.sub`, `re.fullmatch`.
- **Toujours** `r"..."` (raw string).
- `( )` capture des groupes ; `(?P<nom>...)` les nomme.

## Liens

- [[📋 Regex - Cheat Sheet]]
- [[Modules]] (module `re`)
- [[⚙️ Outils (MOC)]]
