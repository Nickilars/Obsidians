---
created: 23.06.2026 | 10:15
tags:
  - sql
  - base-de-donnees
  - insert
  - update
  - delete
---
# Manipuler les données (INSERT, UPDATE, DELETE)

Là où [[Syntaxe de base SQL|SELECT]] **lit** les données, ces trois commandes les **modifient**. On les appelle le DML (*Data Manipulation Language*).

## Ajouter des lignes : `INSERT`

```sql
-- En nommant les colonnes (recommandé)
INSERT INTO utilisateurs (nom, email, age)
VALUES ('Alice', 'alice@mail.ch', 30);

-- Plusieurs lignes d'un coup
INSERT INTO utilisateurs (nom, age) VALUES
    ('Bob', 25),
    ('Chloé', 42),
    ('David', 19);
```

> [!tip] Toujours nommer les colonnes
> `INSERT INTO utilisateurs VALUES ('Alice', 30)` (sans nommer) dépend de l'**ordre** des colonnes de la table : fragile si la table change. En les nommant, ton `INSERT` reste valide et lisible.

Les colonnes non fournies prennent leur valeur `DEFAULT` (ou `NULL`). Une colonne `PRIMARY KEY` en auto-incrément se remplit toute seule.

## Modifier des lignes : `UPDATE`

```sql
UPDATE utilisateurs
SET email = 'nouvel@mail.ch'
WHERE id = 1;

-- Modifier plusieurs colonnes
UPDATE utilisateurs
SET actif = FALSE, age = age + 1
WHERE nom = 'Bob';
```

> [!danger] Le piège n°1 du SQL : oublier le `WHERE`
> ```sql
> UPDATE utilisateurs SET actif = FALSE;   -- ⚠️ met TOUTES les lignes à FALSE !
> ```
> Sans `WHERE`, `UPDATE` (et `DELETE`) s'applique à **toute la table**. Réflexe de sécurité : écris d'abord un `SELECT ... WHERE ...` pour vérifier **quelles lignes** sont visées, puis remplace `SELECT *` par `UPDATE ... SET`.

## Supprimer des lignes : `DELETE`

```sql
DELETE FROM utilisateurs WHERE id = 5;
DELETE FROM utilisateurs WHERE actif = FALSE;   -- tous les inactifs
```

Comme pour `UPDATE`, **toujours** un `WHERE` (sinon toute la table est vidée).

### `DELETE` vs `TRUNCATE` vs `DROP`

| Commande | Effet |
|---|---|
| `DELETE FROM t WHERE ...` | supprime des **lignes** ciblées |
| `DELETE FROM t` | supprime **toutes** les lignes (table vide, structure gardée) |
| `TRUNCATE TABLE t` | vide la table, plus rapide (mais non filtrable, et souvent non annulable) |
| `DROP TABLE t` | supprime la **table entière** (structure incluse) |

## Vérifier avant de valider (transactions)

Pour les modifications sensibles, on peut les **encadrer** par une transaction : rien n'est définitif tant qu'on n'a pas validé.

```sql
BEGIN;
UPDATE comptes SET solde = solde - 100 WHERE id = 1;
UPDATE comptes SET solde = solde + 100 WHERE id = 2;
-- tout vérifier...
COMMIT;     -- valider  (ou ROLLBACK; pour tout annuler)
```

→ détaillé dans [[SQL avancé]].

## Insérer le résultat d'une requête

```sql
INSERT INTO archive_utilisateurs (nom, email)
SELECT nom, email FROM utilisateurs WHERE actif = FALSE;
```

## Points clés

- `INSERT INTO table (colonnes) VALUES (...)` — **nommer** les colonnes.
- `UPDATE table SET col = val WHERE ...` — modifier.
- `DELETE FROM table WHERE ...` — supprimer.
- ⚠️ **Sans `WHERE`, UPDATE/DELETE touchent TOUTE la table** → vérifier d'abord avec un `SELECT`.
- `BEGIN ... COMMIT/ROLLBACK` pour sécuriser les modifications sensibles.

## Liens

- [[Syntaxe de base SQL]] · [[SQL avancé]] · [[Jointures & sous-requêtes]]
- [[Bases de données (SQLAlchemy)]]
- [[🗄️ SQL (MOC)]]
