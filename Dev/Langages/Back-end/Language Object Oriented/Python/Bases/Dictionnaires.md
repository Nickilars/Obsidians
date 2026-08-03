---
created: 22.06.2026 | 13:52
tags:
  - python
  - collections
  - dictionnaire
---
# Les dictionnaires en Python

## Définition / À quoi ça sert

Un <mark style="background: #ADCCFFA6;">dictionnaire</mark> stocke des paires <mark style="background: #FF5582A6;">clé</mark> → <mark style="background: #BBFABBA6;">valeur</mark>. Au lieu d'accéder à une donnée par sa **position** (comme dans une liste), on y accède par sa **clé** (un nom parlant).

C'est l'outil idéal pour représenter un « objet » du monde réel : une personne, une config, une réponse d'API… On le reconnaît à ses **accolades** `{ }`.

```python
personne = {
    "nom": "Alice",
    "age": 30,
    "ville": "Genève",
}
```

> Les **clés** sont uniques et immuables (souvent des chaînes). Les **valeurs** peuvent être de n'importe quel type.

## Accéder aux valeurs

```python
personne["nom"]        # "Alice"
personne["email"]      # ❌ KeyError : la clé n'existe pas

personne.get("email")             # None (pas d'erreur)
personne.get("email", "inconnu")  # "inconnu" (valeur par défaut)
```

> [!tip] Préfère `.get()` quand la clé peut manquer
> `dict["clé"]` plante si la clé n'existe pas. `dict.get("clé", défaut)` renvoie une valeur de repli, plus sûr.

## Ajouter / modifier / supprimer

```python
personne["email"] = "alice@mail.ch"   # ajoute la clé si absente, sinon la modifie
personne["age"] = 31                  # modifie une clé existante

del personne["ville"]                 # supprime une clé
age = personne.pop("age")             # supprime ET retourne la valeur
personne.update({"age": 32, "pays": "CH"})  # ajoute/modifie plusieurs clés d'un coup
```

## Parcourir un dictionnaire

```python
# Les clés (comportement par défaut)
for cle in personne:
    print(cle)

# Les valeurs
for valeur in personne.values():
    print(valeur)

# Les deux ensemble -> la méthode la plus utile
for cle, valeur in personne.items():
    print(f"{cle} : {valeur}")
```

## Les méthodes essentielles

| Méthode | Renvoie |
|---|---|
| `d.keys()` | les clés |
| `d.values()` | les valeurs |
| `d.items()` | les paires `(clé, valeur)` |
| `d.get(c, défaut)` | la valeur, ou `défaut` si absente |
| `d.pop(c)` | supprime et retourne la valeur |
| `d.update({...})` | fusionne un autre dict |
| `"clé" in d` | `True`/`False` : la **clé** existe-t-elle |

## Dictionnaires imbriqués

Très courant pour des données structurées (ex. JSON → voir plus tard) :

```python
utilisateurs = {
    "u1": {"nom": "Alice", "age": 30},
    "u2": {"nom": "Bob", "age": 25},
}
utilisateurs["u1"]["nom"]   # "Alice"  -> deux niveaux d'accès
```

## Compréhension de dictionnaire

Comme pour les listes, en version concise :

```python
carres = {x: x**2 for x in range(5)}   # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

## Points clés

- Accès par **clé**, pas par position.
- `dict["clé"]` plante si absente → préférer `.get("clé", défaut)`.
- `.items()` pour parcourir clés **et** valeurs en même temps.
- `"x" in d` teste la présence d'une **clé** (pas d'une valeur).
- Assigner une clé inexistante la **crée** ; assigner une clé existante la **modifie**.

## Liens

- [[Listes]] · [[Tuples]]
- [[Manipuler des données JSON]]
- [[🐍 Python (MOC)]]
