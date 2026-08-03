---
created: 23.06.2026 | 10:15
tags:
  - sql
  - base-de-donnees
  - avance
  - transactions
---
# SQL avancé

Les notions qui font passer de « savoir requêter » à « gérer une vraie base » : performances, intégrité, fiabilité.

## Les index : accélérer les recherches

Un <mark style="background: #ADCCFFA6;">index</mark> est une structure annexe qui permet au SGBD de **retrouver des lignes sans tout parcourir** — comme l'index d'un livre évite de lire toutes les pages.

```sql
CREATE INDEX idx_utilisateurs_email ON utilisateurs (email);
CREATE UNIQUE INDEX idx_email_unique ON utilisateurs (email);
DROP INDEX idx_utilisateurs_email;
```

> [!tip] Quand créer un index ?
> Sur les colonnes souvent utilisées dans `WHERE`, les `JOIN` et `ORDER BY`. Une clé primaire est indexée automatiquement.
> ⚠️ Un index **accélère les lectures** mais **ralentit les écritures** (il faut le maintenir) et occupe de l'espace. N'en mets pas partout — seulement là où c'est utile.

## Les transactions : tout ou rien

Une <mark style="background: #FF5582A6;">transaction</mark> regroupe plusieurs opérations en une **unité atomique** : soit **tout** réussit, soit **rien** n'est appliqué. Indispensable dès que plusieurs modifications doivent rester cohérentes ensemble.

```sql
BEGIN;
UPDATE comptes SET solde = solde - 100 WHERE id = 1;   -- débit
UPDATE comptes SET solde = solde + 100 WHERE id = 2;   -- crédit
COMMIT;     -- valide les deux d'un coup
```

Si un problème survient avant le `COMMIT` :

```sql
ROLLBACK;   -- annule TOUT depuis le BEGIN (aucune des deux n'est appliquée)
```

> L'exemple du virement bancaire est canonique : débiter sans créditer (ou l'inverse) corromprait les comptes. La transaction garantit que les deux vont ensemble.

### Les propriétés ACID

Les transactions garantissent 4 propriétés (à connaître de nom) :

| Lettre | Propriété | Idée |
|---|---|---|
| **A** | Atomicité | tout ou rien |
| **C** | Cohérence | la base reste dans un état valide |
| **I** | Isolation | les transactions concurrentes ne se mélangent pas |
| **D** | Durabilité | une fois validé, c'est persistant (même en cas de panne) |

## Les vues : une requête enregistrée

Une <mark style="background: #ADCCFFA6;">vue</mark> est une requête `SELECT` à laquelle on donne un nom, et qu'on interroge ensuite **comme une table**. Pratique pour simplifier des requêtes complexes ou exposer une partie des données.

```sql
CREATE VIEW utilisateurs_actifs AS
SELECT id, nom, email FROM utilisateurs WHERE actif = TRUE;

SELECT * FROM utilisateurs_actifs;   -- on l'utilise comme une table
DROP VIEW utilisateurs_actifs;
```

> Une vue ne **stocke pas** de données : elle ré-exécute sa requête à chaque appel. C'est un raccourci, pas une copie.

## Les contraintes d'intégrité

Au-delà de la création de table (voir [[Syntaxe de base SQL]]), la clé étrangère garantit la **cohérence des relations** :

```sql
CREATE TABLE commandes (
    id INTEGER PRIMARY KEY,
    utilisateur_id INTEGER,
    montant REAL CHECK (montant >= 0),         -- CHECK : règle de validation
    FOREIGN KEY (utilisateur_id) REFERENCES utilisateurs (id)
);
```

> La clé étrangère **empêche** d'insérer une commande pour un `utilisateur_id` inexistant, et peut bloquer la suppression d'un utilisateur encore référencé.

## Les fonctions de fenêtrage (window functions)

Elles calculent un agrégat **sans regrouper** les lignes (chaque ligne est conservée) — par ex. un classement, un cumul.

```sql
SELECT nom, montant,
       RANK() OVER (ORDER BY montant DESC) AS rang,
       SUM(montant) OVER () AS total
FROM commandes;
```

> `OVER (...)` définit la « fenêtre ». Contrairement à `GROUP BY` (qui réduit le nombre de lignes), une window function garde toutes les lignes et ajoute la colonne calculée. Notion avancée, à approfondir au besoin.

## Points clés

- **Index** : accélère les lectures (WHERE/JOIN/ORDER BY), ralentit les écritures → cibler.
- **Transaction** `BEGIN … COMMIT/ROLLBACK` : tout ou rien (propriétés **ACID**).
- **Vue** : une requête nommée, interrogée comme une table (ne stocke rien).
- **Clé étrangère** + `CHECK` : garantissent l'intégrité des données.
- **Window functions** (`OVER`) : agréger sans perdre les lignes (classements, cumuls).

## Liens

- [[Syntaxe de base SQL]] · [[Manipuler les données]] · [[Fonctions & agrégations]]
- [[Bases de données (SQLAlchemy)]]
- [[🗄️ SQL (MOC)]]
