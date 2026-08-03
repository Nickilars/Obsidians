---
created: 23.06.2026 | 10:15
tags:
  - sql
  - base-de-donnees
  - jointures
  - join
---
# Jointures & sous-requêtes

## Le problème : des données réparties sur plusieurs tables

En relationnel, on **évite de tout dupliquer**. Les utilisateurs sont dans une table, leurs commandes dans une autre, reliées par une [[Découvrir SQL|clé étrangère]]. Pour afficher « le nom de l'utilisateur **et** le montant de sa commande », il faut **recombiner** les tables : c'est le rôle des jointures.

Tables d'exemple :

```
utilisateurs                  commandes
┌────┬────────┐               ┌────┬───────────────┬─────────┐
│ id │ nom    │               │ id │ utilisateur_id │ montant │
├────┼────────┤               ├────┼───────────────┼─────────┤
│ 1  │ Alice  │               │ 10 │ 1              │ 50      │
│ 2  │ Bob    │               │ 11 │ 1              │ 30      │
│ 3  │ Chloé  │               │ 12 │ 2              │ 80      │
└────┴────────┘               └────┴───────────────┴─────────┘
```

(`commandes.utilisateur_id` pointe vers `utilisateurs.id`.)

## La jointure interne : `INNER JOIN`

Combine les lignes des deux tables **là où la condition correspond**. Les lignes sans correspondance sont **exclues**.

```sql
SELECT u.nom, c.montant
FROM utilisateurs AS u
INNER JOIN commandes AS c ON c.utilisateur_id = u.id;
```

Résultat (Chloé n'a aucune commande → absente) :

```
nom    | montant
-------+--------
Alice  | 50
Alice  | 30
Bob    | 80
```

> Les **alias** (`u`, `c`) raccourcissent l'écriture. `ON` indique **comment** relier les tables.

## Les types de jointures

| Jointure | Garde… |
|---|---|
| `INNER JOIN` | seulement les lignes qui **correspondent des deux côtés** |
| `LEFT JOIN` | **toutes** celles de gauche + les correspondances de droite (`NULL` sinon) |
| `RIGHT JOIN` | toutes celles de droite + correspondances de gauche |
| `FULL JOIN` | toutes les lignes des deux tables |

```sql
-- LEFT JOIN : tous les utilisateurs, même sans commande
SELECT u.nom, c.montant
FROM utilisateurs AS u
LEFT JOIN commandes AS c ON c.utilisateur_id = u.id;
```

Résultat (Chloé apparaît, avec `NULL`) :

```
nom    | montant
-------+--------
Alice  | 50
Alice  | 30
Bob    | 80
Chloé  | NULL
```

> [!tip] Visualiser les jointures
> Pense aux ensembles : `INNER` = l'**intersection**, `LEFT` = **tout l'ensemble de gauche**, `FULL` = l'**union**. Le choix dépend de « est-ce que je veux garder les lignes sans correspondance ? ».

## Jointure sur plusieurs tables

On enchaîne les `JOIN` :

```sql
SELECT u.nom, c.montant, p.libelle
FROM utilisateurs u
JOIN commandes c ON c.utilisateur_id = u.id
JOIN produits  p ON p.id = c.produit_id;
```

## Les sous-requêtes

Une <mark style="background: #ADCCFFA6;">sous-requête</mark> est une requête **imbriquée** dans une autre, entre parenthèses. Utile quand le critère dépend d'un autre calcul.

```sql
-- Utilisateurs plus âgés que la moyenne
SELECT nom, age
FROM utilisateurs
WHERE age > (SELECT AVG(age) FROM utilisateurs);

-- Utilisateurs qui ont au moins une commande (avec IN)
SELECT nom FROM utilisateurs
WHERE id IN (SELECT utilisateur_id FROM commandes);
```

> Souvent, une **jointure** et une **sous-requête** peuvent donner le même résultat. La jointure est généralement plus lisible et plus performante pour combiner des colonnes ; la sous-requête brille pour un test (« existe-t-il… », « supérieur à la moyenne »).

## Points clés

- Une **jointure** recombine des tables reliées par une clé, via `JOIN ... ON ...`.
- `INNER` = intersection ; `LEFT` = tout à gauche (+`NULL`) ; `FULL` = union.
- Les **alias** (`u`, `c`) rendent les requêtes lisibles.
- Une **sous-requête** (entre parenthèses) sert de critère/valeur calculée (`AVG`, `IN`, `EXISTS`).

## Liens

- [[Découvrir SQL]] (clés étrangères) · [[Syntaxe de base SQL]] · [[Fonctions & agrégations]]
- [[🗄️ SQL (MOC)]]
