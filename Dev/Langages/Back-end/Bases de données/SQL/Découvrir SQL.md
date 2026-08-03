---
created: 23.06.2026 | 10:15
tags:
  - sql
  - base-de-donnees
  - introduction
---
# Découvrir SQL

## Qu'est-ce que SQL ?

<mark style="background: #ADCCFFA6;">SQL</mark> (*Structured Query Language*) est le langage standard pour **dialoguer avec une base de données relationnelle** : créer des tables, y insérer des données, les interroger, les modifier. C'est un langage **déclaratif** : tu décris *ce que tu veux*, pas *comment* l'obtenir — le moteur s'occupe du reste.

> Présent partout : applications web, analyse de données, reporting, DevOps. Une des compétences les plus durables de l'informatique (SQL existe depuis les années 1970 et reste incontournable).

## Le modèle relationnel : tout est table

Une base relationnelle organise les données en <mark style="background: #FF5582A6;">tables</mark> (comme des feuilles de tableur) :

- une **table** représente un type d'entité (ex. `utilisateurs`) ;
- une **colonne** = un attribut (ex. `nom`, `email`), avec un **type** ;
- une **ligne** (ou *enregistrement*) = une entité concrète (un utilisateur précis).

```
Table "utilisateurs"
┌────┬─────────┬──────────────────┬───────┐
│ id │ nom     │ email            │ actif │   ← colonnes
├────┼─────────┼──────────────────┼───────┤
│ 1  │ Alice   │ alice@mail.ch    │ true  │   ← une ligne
│ 2  │ Bob     │ bob@site.com     │ false │
└────┴─────────┴──────────────────┴───────┘
```

## Deux notions de clés

| Clé | Rôle |
|---|---|
| **Clé primaire** (*primary key*) | identifie de façon **unique** chaque ligne (souvent `id`) |
| **Clé étrangère** (*foreign key*) | référence la clé primaire d'une **autre** table → crée les relations |

Exemple : une table `commandes` avec une colonne `utilisateur_id` qui pointe vers `utilisateurs.id`. C'est ce qui permet de **relier** les tables (voir [[Jointures & sous-requêtes]]).

## SGBD : qui exécute le SQL ?

Un <mark style="background: #ADCCFFA6;">SGBD</mark> (Système de Gestion de Base de Données, en anglais *RDBMS*) est le logiciel qui stocke les données et exécute tes requêtes SQL. Les principaux :

| SGBD | Particularité |
|---|---|
| **SQLite** | une simple base dans un fichier, zéro serveur → idéal pour apprendre |
| **PostgreSQL** | très complet, open source, référence en production |
| **MySQL / MariaDB** | très répandu, notamment sur le web |
| **SQL Server / Oracle** | mondes entreprise |

> [!info] SQL standard vs « dialectes »
> SQL est normalisé, mais chaque SGBD ajoute ses variantes (types, fonctions). 90 % de ce que tu écris est **portable** ; les détails (auto-incrément, fonctions de date) diffèrent un peu. Les exemples de ce guide visent SQLite/PostgreSQL.

## Les grandes familles de commandes

| Famille | Sigle | Commandes | Pour |
|---|---|---|---|
| Définition | DDL | `CREATE`, `ALTER`, `DROP` | structurer (tables) → [[Syntaxe de base SQL]] |
| Manipulation | DML | `INSERT`, `UPDATE`, `DELETE` | modifier les données → [[Manipuler les données]] |
| Interrogation | DQL | `SELECT` | lire les données → [[Syntaxe de base SQL]] |
| Contrôle | DCL/TCL | `GRANT`, `COMMIT`, `ROLLBACK` | droits & transactions → [[SQL avancé]] |

## Points clés

- SQL = langage **déclaratif** pour les bases **relationnelles** (tables, colonnes, lignes).
- **Clé primaire** = identifiant unique d'une ligne ; **clé étrangère** = relie deux tables.
- Le **SGBD** (SQLite, PostgreSQL, MySQL…) exécute le SQL ; petites variantes de dialecte.
- Familles : DDL (structure), DML (données), DQL (`SELECT`), TCL (transactions).

## Liens

- [[Syntaxe de base SQL]] · [[Manipuler les données]] · [[Jointures & sous-requêtes]]
- [[Bases de données (SQLAlchemy)]] (utiliser SQL depuis Python)
- [[🗄️ SQL (MOC)]]
