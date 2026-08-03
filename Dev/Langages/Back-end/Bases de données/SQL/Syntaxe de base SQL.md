---
created: 23.06.2026 | 10:15
tags:
  - sql
  - base-de-donnees
  - select
  - syntaxe
---
# Syntaxe de base SQL

## Créer une table : `CREATE TABLE`

On définit chaque colonne avec un **nom**, un **type** et d'éventuelles **contraintes**.

```sql
CREATE TABLE utilisateurs (
    id       INTEGER PRIMARY KEY,
    nom      TEXT NOT NULL,
    email    TEXT UNIQUE,
    age      INTEGER,
    actif    BOOLEAN DEFAULT TRUE
);
```

### Les types courants

| Type | Pour |
|---|---|
| `INTEGER` | nombres entiers |
| `REAL` / `NUMERIC` | nombres décimaux |
| `TEXT` / `VARCHAR(n)` | texte |
| `BOOLEAN` | vrai/faux |
| `DATE` / `TIMESTAMP` | dates et heures |

### Les contraintes (règles sur les colonnes)

| Contrainte | Effet |
|---|---|
| `PRIMARY KEY` | identifiant unique de la ligne |
| `NOT NULL` | valeur obligatoire |
| `UNIQUE` | pas de doublon sur cette colonne |
| `DEFAULT x` | valeur par défaut si non fournie |
| `FOREIGN KEY` | référence une autre table |

## Lire des données : `SELECT`

La commande la plus utilisée. Structure de base :

```sql
SELECT colonnes
FROM table
WHERE condition
ORDER BY colonne
LIMIT n;
```

```sql
SELECT * FROM utilisateurs;                 -- toutes les colonnes, toutes les lignes
SELECT nom, email FROM utilisateurs;        -- seulement 2 colonnes
SELECT nom AS nom_complet FROM utilisateurs; -- renommer la colonne en sortie (alias)
SELECT DISTINCT age FROM utilisateurs;      -- valeurs uniques (sans doublons)
```

> [!tip] Évite `SELECT *` en production
> `SELECT *` est pratique pour explorer, mais en vrai code on **nomme les colonnes** voulues : plus lisible, plus stable (insensible aux changements de table), et plus performant.

## Filtrer : `WHERE`

```sql
SELECT * FROM utilisateurs WHERE age >= 18;
SELECT * FROM utilisateurs WHERE actif = TRUE;
SELECT * FROM utilisateurs WHERE nom = 'Alice';   -- texte entre apostrophes simples
```

### Les opérateurs de condition

| Opérateur | Sens | Exemple |
|---|---|---|
| `=` `<>` (ou `!=`) | égal / différent | `age = 30` |
| `<` `>` `<=` `>=` | comparaison | `age >= 18` |
| `AND` `OR` `NOT` | combiner | `age >= 18 AND actif = TRUE` |
| `BETWEEN a AND b` | dans un intervalle | `age BETWEEN 18 AND 65` |
| `IN (...)` | dans une liste | `age IN (18, 21, 30)` |
| `LIKE` | motif texte | `nom LIKE 'A%'` (commence par A) |
| `IS NULL` / `IS NOT NULL` | valeur absente | `email IS NULL` |

> [!warning] La comparaison à `NULL`
> `NULL` signifie « valeur inconnue ». On ne teste **jamais** `= NULL` (toujours faux) mais `IS NULL` / `IS NOT NULL`.

### `LIKE` et les jokers

```sql
WHERE nom LIKE 'A%'      -- commence par A
WHERE nom LIKE '%son'    -- finit par son
WHERE nom LIKE '%ali%'   -- contient ali
WHERE nom LIKE '_lice'   -- _ = exactement un caractère
```

## Trier et limiter : `ORDER BY`, `LIMIT`

```sql
SELECT * FROM utilisateurs ORDER BY age;            -- croissant (ASC par défaut)
SELECT * FROM utilisateurs ORDER BY age DESC;       -- décroissant
SELECT * FROM utilisateurs ORDER BY actif, nom;     -- plusieurs critères
SELECT * FROM utilisateurs ORDER BY age DESC LIMIT 5;  -- les 5 plus âgés
```

## Modifier la structure : `ALTER` / `DROP`

```sql
ALTER TABLE utilisateurs ADD COLUMN telephone TEXT;   -- ajouter une colonne
ALTER TABLE utilisateurs RENAME COLUMN nom TO nom_complet;
DROP TABLE utilisateurs;        -- ⚠️ supprime la table ET ses données
```

## Points clés

- `CREATE TABLE` : colonnes = nom + type + contraintes (`PRIMARY KEY`, `NOT NULL`, `UNIQUE`…).
- `SELECT colonnes FROM table WHERE ... ORDER BY ... LIMIT ...`.
- Texte entre **apostrophes simples** `'...'` ; `NULL` se teste avec `IS NULL`.
- `LIKE` + `%` (plusieurs car.) / `_` (un car.) pour les motifs.
- `ALTER` modifie la structure, `DROP TABLE` supprime tout.

## Liens

- [[Découvrir SQL]] · [[Manipuler les données]] · [[Fonctions & agrégations]]
- [[🗄️ SQL (MOC)]]
