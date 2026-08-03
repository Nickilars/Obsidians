---
created: 23.06.2026 | 10:15
tags:
  - sql
  - cheatsheet
---
# 📋 SQL — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🗄️ SQL (MOC)]].

## Créer / modifier la structure → [[Syntaxe de base SQL]]

```sql
CREATE TABLE utilisateurs (
    id    INTEGER PRIMARY KEY,
    nom   TEXT NOT NULL,
    email TEXT UNIQUE,
    actif BOOLEAN DEFAULT TRUE
);
ALTER TABLE t ADD COLUMN x TEXT;
DROP TABLE t;
-- contraintes : PRIMARY KEY · NOT NULL · UNIQUE · DEFAULT · FOREIGN KEY · CHECK
-- types : INTEGER · REAL · TEXT · BOOLEAN · DATE · TIMESTAMP
```

## Lire → [[Syntaxe de base SQL]]

```sql
SELECT nom, email FROM t
WHERE age >= 18 AND actif = TRUE
ORDER BY age DESC
LIMIT 5;

SELECT DISTINCT age FROM t;
SELECT nom AS n FROM t;            -- alias
```

```sql
-- WHERE
=  <>  <  >  <=  >=
BETWEEN a AND b      IN (1,2,3)
LIKE 'A%'  (%=plusieurs, _=un)
IS NULL    IS NOT NULL
```

## Modifier les données → [[Manipuler les données]]

```sql
INSERT INTO t (nom, age) VALUES ('Alice', 30), ('Bob', 25);
UPDATE t SET email = 'x@y.ch' WHERE id = 1;     -- ⚠️ toujours un WHERE
DELETE FROM t WHERE id = 5;                       -- ⚠️ toujours un WHERE
```

## Jointures → [[Jointures & sous-requêtes]]

```sql
SELECT u.nom, c.montant
FROM utilisateurs u
JOIN commandes c ON c.utilisateur_id = u.id;     -- INNER (intersection)

LEFT JOIN   -- tout à gauche (+ NULL)
RIGHT JOIN  -- tout à droite
FULL JOIN   -- union

-- sous-requête
SELECT nom FROM t WHERE age > (SELECT AVG(age) FROM t);
WHERE id IN (SELECT utilisateur_id FROM commandes);
```

## Agrégations → [[Fonctions & agrégations]]

```sql
COUNT(*)  SUM(c)  AVG(c)  MIN(c)  MAX(c)
COUNT(DISTINCT c)

SELECT utilisateur_id, COUNT(*) AS nb
FROM commandes
GROUP BY utilisateur_id
HAVING COUNT(*) > 1;
-- WHERE = filtre lignes (avant) · HAVING = filtre groupes (après)
-- ordre : FROM > WHERE > GROUP BY > HAVING > SELECT > ORDER BY > LIMIT
```

```sql
-- scalaires
UPPER  LOWER  LENGTH  TRIM  SUBSTR  ROUND
a || b                              -- concaténation
COALESCE(x, 'défaut')
CASE WHEN cond THEN ... ELSE ... END
```

## Avancé → [[SQL avancé]]

```sql
CREATE INDEX idx ON t (col);        -- accélère WHERE/JOIN/ORDER BY

BEGIN;
  UPDATE ...;
  UPDATE ...;
COMMIT;        -- ou ROLLBACK;       -- transaction (tout ou rien, ACID)

CREATE VIEW v AS SELECT ...;        -- requête nommée

RANK() OVER (ORDER BY c DESC)       -- window function (agrège sans regrouper)
SUM(c) OVER ()
```
