---
created: 22.06.2026 | 13:52
tags:
  - python
  - poo
  - classe
---
# Les bases de la P.O.O

## Définition / À quoi ça sert

La <mark style="background: #ADCCFFA6;">Programmation Orientée Objet</mark> (POO) consiste à regrouper des **données** et les **fonctions qui les manipulent** dans une même structure : l'objet.

- Une <mark style="background: #ADCCFFA6;">classe</mark> = un **plan de construction** (le moule).
- Un <mark style="background: #FF5582A6;">objet (instance)</mark> = un exemplaire concret créé à partir de la classe.

Analogie : la classe `Voiture` est le plan ; ta voiture et la mienne sont deux **objets** de cette classe.

## Définir une classe

```python
class Chien:
    def __init__(self, nom, age):   # le constructeur
        self.nom = nom              # attribut (donnée de l'objet)
        self.age = age

    def aboyer(self):               # méthode (fonction de l'objet)
        return f"{self.nom} fait Wouf !"
```

Deux mots-clés à comprendre :
- `__init__` : le <mark style="background: #BBFABBA6;">constructeur</mark>, appelé automatiquement à la création. Il initialise les attributs.
- `self` : référence à **l'objet courant**. Toujours le 1ᵉʳ paramètre des méthodes. C'est par lui qu'on accède aux attributs (`self.nom`).

## Créer et utiliser un objet

```python
rex = Chien("Rex", 3)       # crée un objet (appelle __init__)
print(rex.nom)              # "Rex"        -> accès à un attribut
print(rex.aboyer())         # "Rex fait Wouf !"  -> appel d'une méthode

medor = Chien("Médor", 5)   # un autre objet, indépendant
```

> Chaque objet a ses **propres** valeurs d'attributs. `rex.nom` et `medor.nom` sont distincts.

## Les 4 grands principes (vue d'ensemble)

| Principe | Idée |
|---|---|
| **Encapsulation** | regrouper données + méthodes, et cacher les détails internes |
| **Héritage** | une classe peut hériter d'une autre pour réutiliser son code |
| **Polymorphisme** | des classes différentes peuvent partager la même méthode |
| **Abstraction** | exposer l'essentiel, masquer la complexité |

## L'héritage

Une classe « enfant » récupère les attributs et méthodes du « parent », et peut les **compléter ou remplacer**.

```python
class Animal:
    def __init__(self, nom):
        self.nom = nom
    def parler(self):
        return "..."

class Chat(Animal):             # Chat hérite d'Animal
    def parler(self):           # on redéfinit (override) la méthode
        return f"{self.nom} fait Miaou"

felix = Chat("Félix")
felix.parler()                  # "Félix fait Miaou"
```

## Encapsulation : attributs « privés »

Par convention, un attribut préfixé par `_` est « interne » (à ne pas toucher de l'extérieur).

```python
class CompteBancaire:
    def __init__(self):
        self._solde = 0          # « privé » par convention
    def deposer(self, montant):
        self._solde += montant
    def solde(self):
        return self._solde
```

## La méthode `__str__` : un affichage lisible

Définit ce que `print(objet)` affiche.

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __str__(self):
        return f"Point({self.x}, {self.y})"

print(Point(2, 3))    # Point(2, 3)  (sans __str__ : <__main__.Point object at 0x...>)
```

## Points clés

- **Classe** = plan ; **objet** = exemplaire concret.
- `__init__` = constructeur ; `self` = l'objet courant (1ᵉʳ paramètre des méthodes).
- **Attribut** = donnée (`self.nom`) ; **méthode** = fonction de l'objet.
- Héritage : `class Enfant(Parent)` réutilise et peut redéfinir.
- `__str__` pour un affichage lisible avec `print()`.

## Liens

- [[Fonctions]] · [[Décorateurs]]
- [[Modules]]
- [[🐍 Python (MOC)]]
