---
created: 23.06.2026 | 10:15
tags:
  - sql
  - base-de-donnees
  - agregation
  - group-by
---
# Fonctions & agrégations

## Deux familles de fonctions

- Les **fonctions scalaires** transforment **une valeur par ligne** (ex. mettre en majuscules).
- Les **fonctions d'agrégation** condensent **plusieurs lignes en une seule valeur** (ex. la moyenne). C'est le cœur de cette note.

## Les fonctions d'agrégation

| Fonction | Calcule |
|---|---|
| `COUNT(*)` | le nombre de lignes |
| `SUM(col)` | la somme |
| `AVG(col)` | la moyenne |
| `MIN(col)` / `MAX(col)` | le minimum / maximum |

```sql
SELECT COUNT(*) FROM utilisateurs;              -- combien d'utilisateurs
SELECT AVG(age) FROM utilisateurs;              -- âge moyen
SELECT MIN(age), MAX(age) FROM utilisateurs;    -- plus jeune et plus âgé
SELECT SUM(montant) FROM commandes;             -- chiffre d'affaires total
```

> `COUNT(*)` compte toutes les lignes ; `COUNT(email)` ne compte que les lignes où `email` n'est **pas** `NULL`. `COUNT(DISTINCT col)` compte les valeurs distinctes.

## Regrouper : `GROUP BY`

`GROUP BY` découpe les lignes en **groupes**, et l'agrégation est calculée **par groupe**. La question type : « *par* catégorie, combien / quelle moyenne… ».

```sql
-- Nombre de commandes PAR utilisateur
SELECT utilisateur_id, COUNT(*) AS nb_commandes
FROM commandes
GROUP BY utilisateur_id;
```

Résultat :

```
utilisateur_id | nb_commandes
---------------+-------------
1              | 2
2              | 1
```

> [!info] La règle du GROUP BY
> Toute colonne du `SELECT` qui n'est **pas** dans une fonction d'agrégation **doit** figurer dans le `GROUP BY`. Sinon : erreur (ou résultat ambigu). Logique : chaque ligne de résultat = un groupe.

## Filtrer les groupes : `HAVING`

`WHERE` filtre **les lignes** (avant regroupement). `HAVING` filtre **les groupes** (après agrégation).

```sql
-- Utilisateurs ayant passé plus de 1 commande
SELECT utilisateur_id, COUNT(*) AS nb
FROM commandes
GROUP BY utilisateur_id
HAVING COUNT(*) > 1;
```

> [!tip] WHERE vs HAVING
> On ne peut **pas** mettre `COUNT(*) > 1` dans un `WHERE` (l'agrégat n'existe pas encore à ce stade). `WHERE` = avant le regroupement, sur les lignes brutes ; `HAVING` = après, sur les agrégats.

## L'ordre logique d'exécution

Important pour comprendre `WHERE` vs `HAVING` :

```
FROM      → de quelles tables
WHERE     → filtre les lignes
GROUP BY  → regroupe
HAVING    → filtre les groupes
SELECT    → choisit les colonnes / agrégats
ORDER BY  → trie le résultat
LIMIT     → tronque
```

## Fonctions scalaires utiles

```sql
-- Texte
UPPER(nom)        LOWER(nom)        LENGTH(nom)
TRIM(nom)         SUBSTR(nom, 1, 3)
nom || ' ' || prenom        -- concaténation (|| en standard/SQLite/PostgreSQL)

-- Nombres
ROUND(montant, 2)   ABS(x)   

-- Dates (varie selon le SGBD)
CURRENT_DATE        CURRENT_TIMESTAMP

-- Conditionnel
COALESCE(email, 'inconnu')          -- 1re valeur non NULL
CASE WHEN age >= 18 THEN 'majeur' ELSE 'mineur' END
```

## Exemple complet

```sql
SELECT utilisateur_id,
       COUNT(*)       AS nb,
       SUM(montant)   AS total,
       ROUND(AVG(montant), 2) AS panier_moyen
FROM commandes
WHERE montant > 0
GROUP BY utilisateur_id
HAVING SUM(montant) > 100
ORDER BY total DESC;
```

## Points clés

- Agrégats : `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` — condensent plusieurs lignes en une valeur.
- `GROUP BY` calcule l'agrégat **par groupe** ; les colonnes non agrégées doivent y figurer.
- `WHERE` filtre **les lignes** (avant), `HAVING` filtre **les groupes** (après).
- Ordre logique : FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
- `CASE`, `COALESCE`, fonctions texte/date pour transformer ligne par ligne.

## Liens

- [[Syntaxe de base SQL]] · [[Jointures & sous-requêtes]] · [[SQL avancé]]
- [[🗄️ SQL (MOC)]]
