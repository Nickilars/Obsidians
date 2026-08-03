---
created: 22.06.2026 | 13:52
tags:
  - python
  - generateur
  - avance
---
# Les générateurs

## Définition / À quoi ça sert

Un <mark style="background: #ADCCFFA6;">générateur</mark> produit ses valeurs **une à une, à la demande**, au lieu de toutes les construire d'un coup en mémoire. C'est la clé pour traiter de **gros volumes** (fichiers énormes, flux de données) sans saturer la RAM.

La différence avec une liste : une liste **contient** toutes ses valeurs ; un générateur **sait les fabriquer** au fur et à mesure.

## Le mot-clé `yield`

Une fonction qui contient `yield` (au lieu de `return`) devient un générateur. Elle **suspend** son exécution à chaque `yield` et reprend là où elle s'était arrêtée au tour suivant.

```python
def compter_jusqua(n):
    i = 1
    while i <= n:
        yield i        # « renvoie » i puis se met en pause ici
        i += 1

for x in compter_jusqua(3):
    print(x)           # 1, puis 2, puis 3
```

> `return` termine et renvoie **une** valeur. `yield` en renvoie une **puis garde la main** pour la suivante.

## Comparaison mémoire : liste vs générateur

```python
# Liste : construit 10 millions d'entiers EN MÉMOIRE d'un coup
carres_liste = [x**2 for x in range(10_000_000)]   # lourd

# Générateur : ne fabrique chaque carré qu'au moment où on le demande
carres_gen = (x**2 for x in range(10_000_000))     # quasi rien en mémoire
```

> [!tip] Compréhension de liste vs générateur
> Crochets `[ ]` → **liste** (tout en mémoire). Parenthèses `( )` → **générateur** (à la demande). Pour juste parcourir une fois, le générateur est plus économe.

## Consommer un générateur

Un générateur se parcourt avec `for`, ou élément par élément avec `next()`. ⚠️ Il est **à usage unique** : une fois parcouru, il est épuisé.

```python
gen = compter_jusqua(2)
next(gen)    # 1
next(gen)    # 2
next(gen)    # ❌ StopIteration : épuisé
```

## Cas d'usage concret : lire un gros fichier

```python
def lire_lignes(chemin):
    with open(chemin, encoding="utf-8") as f:
        for ligne in f:
            yield ligne.strip()

# On traite un fichier de plusieurs Go sans le charger entièrement
for ligne in lire_lignes("enorme.log"):
    if "ERROR" in ligne:
        print(ligne)
```

## Points clés

- `yield` = renvoyer une valeur **puis se mettre en pause** (reprend ensuite).
- Le générateur produit **à la demande** → économe en mémoire pour les gros volumes.
- `( ... for ... )` = générateur ; `[ ... for ... ]` = liste.
- Un générateur est **à usage unique** (épuisé après un parcours).

## Liens

- [[Listes]] · [[Fonctions]] · [[Décorateurs]]
- [[Fichiers]]
- [[🐍 Python (MOC)]]
