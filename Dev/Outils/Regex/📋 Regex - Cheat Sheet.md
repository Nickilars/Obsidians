---
created: 22.06.2026 | 13:52
tags:
  - regex
  - cheatsheet
---
# 📋 Regex — Cheat Sheet

> Mémo des motifs. Détails et explications : [[Expressions régulières]].

## Caractères

```
.       n'importe quel caractère (sauf saut de ligne)
\d \D   chiffre / non-chiffre
\w \W   mot (lettre/chiffre/_) / non-mot
\s \S   espace / non-espace
\b      frontière de mot
\       échapper un caractère spécial : \.  \(  \$
```

## Quantificateurs

```
*       0 ou plus
+       1 ou plus
?       0 ou 1 (optionnel)
{3}     exactement 3
{2,5}   entre 2 et 5
{2,}    au moins 2
*?  +?  ??   versions LAZY (le moins possible)
```

## Ancres & classes

```
^       début de chaîne
$       fin de chaîne
[abc]   un de ces caractères
[a-z]   intervalle
[^abc]  négation (tout sauf)
(...)   groupe de capture
(?:...) groupe NON capturant
(?P<nom>...)  groupe nommé
a|b     a ou b
```

## Python — module `re`

```python
import re

re.search(r"motif", texte)     # 1re occurrence -> objet match ou None
re.findall(r"motif", texte)    # liste de toutes les occurrences
re.fullmatch(r"motif", texte)  # toute la chaîne doit correspondre
re.sub(r"motif", "rempl", texte)        # remplacer
re.split(r"motif", texte)               # découper

m = re.search(r"(\d{4})-(\d{2})", "2026-06")
m.group()    # "2026-06"   (tout)
m.group(1)   # "2026"      (1er groupe)
m.group("nom")              # groupe nommé

# Compiler si réutilisé souvent
motif = re.compile(r"\d+")
motif.findall(texte)

# Drapeaux (flags)
re.search(r"abc", t, re.IGNORECASE)   # insensible à la casse
re.MULTILINE   # ^ et $ par ligne
re.DOTALL      # . inclut les sauts de ligne
```

## Motifs prêts à l'emploi

```
Email      ^[\w.+-]+@[\w-]+\.[\w.-]+$
Date ISO   ^\d{4}-\d{2}-\d{2}$
URL        ^https?://[\w./-]+$
IPv4       \b\d{1,3}(\.\d{1,3}){3}\b
Hex color  ^#[0-9a-fA-F]{6}$
Tél. CH    ^(\+41|0)\d{9}$
```

> ⚠️ Toujours préfixer par `r"..."`. Tester ses motifs sur [regex101.com](https://regex101.com).
