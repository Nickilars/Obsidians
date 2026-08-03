---
created: 22.06.2026 | 13:52
tags:
  - python
  - chaines
  - f-string
---
# Formater les chaînes de caractères

## À quoi ça sert

Le formatage consiste à **insérer des variables dans du texte** et à contrôler leur affichage (nombre de décimales, alignement…). En Python moderne, on utilise les <mark style="background: #ADCCFFA6;">f-strings</mark> : c'est la méthode recommandée, la plus lisible.

## Les f-strings (à privilégier)

On préfixe la chaîne par `f` et on met les variables entre `{ }`.

```python
nom = "Alice"
age = 30
print(f"{nom} a {age} ans.")     # Alice a 30 ans.
```

On peut mettre **n'importe quelle expression** dans les accolades :

```python
prix = 19.99
quantite = 3
print(f"Total : {prix * quantite} €")   # Total : 59.97 €
```

### Astuce debug : `{variable = }`

Affiche le nom **et** la valeur — parfait pour déboguer.

```python
x = 42
print(f"{x = }")     # x = 42
```

## Le mini-langage de format

On ajoute `:` après la variable pour contrôler l'affichage.

| Format | Effet | Exemple → résultat |
|---|---|---|
| `:.2f` | 2 décimales | `f"{3.14159:.2f}"` → `3.14` |
| `:,` | séparateur de milliers | `f"{1000000:,}"` → `1,000,000` |
| `:>10` | aligner à droite sur 10 caractères | `f"{'x':>10}"` → `'         x'` |
| `:<10` | aligner à gauche | `f"{'x':<10}"` → `'x         '` |
| `:^10` | centrer | `f"{'x':^10}"` → `'    x     '` |
| `:05d` | compléter avec des zéros | `f"{42:05d}"` → `00042` |
| `:.1%` | pourcentage | `f"{0.85:.1%}"` → `85.0%` |

```python
montant = 1234.5
print(f"{montant:,.2f} €")    # 1,234.50 €
```

## Les autres méthodes (à connaître, mais éviter)

Tu les croiseras dans du vieux code :

```python
# .format() — avant les f-strings
"{} a {} ans".format(nom, age)

# % — le plus ancien (style C)
"%s a %d ans" % (nom, age)
```

> [!tip] Lequel utiliser ?
> **Toujours les f-strings** dans du nouveau code : plus court, plus lisible, on voit la variable directement dans le texte.

## Chaînes sur plusieurs lignes

```python
texte = f"""Bonjour {nom},
Bienvenue sur la plateforme.
Vous avez {age} ans."""
```

## Points clés

- `f"...{variable}..."` : la méthode moderne et recommandée.
- `{expression}` accepte des calculs, appels de fonction, etc.
- `{valeur:.2f}` pour 2 décimales, `{x = }` pour déboguer.
- Triples guillemets `"""..."""` pour du texte multi-lignes.

## Liens

- [[Premiers pas & variables]]
- [[🐍 Python (MOC)]]
