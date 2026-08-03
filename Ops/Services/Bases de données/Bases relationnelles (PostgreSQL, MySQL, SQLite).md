---
created: 24.06.2026 | 20:00
tags:
  - services
  - postgresql
  - mysql
  - sqlite
---
# Bases relationnelles (PostgreSQL, MySQL, SQLite)

Les [[Choisir une base de données (SQL vs NoSQL)|bases relationnelles]] (le [[🗄️ SQL (MOC)|monde SQL]]) sont le choix par défaut. Voici les trois principales **en tant que services** à exploiter, et quand choisir laquelle.

## Les trois grandes (et leur place)

| SGBD | Profil | Idéal pour |
|---|---|---|
| **SQLite** | un simple **fichier**, zéro serveur | apps locales, mobile, tests, petits sites, [[Bases de données (SQLAlchemy)|prototypage]] |
| **PostgreSQL** | le plus **complet**, open source | **le défaut** en production : fiable, riche, extensible |
| **MySQL / MariaDB** | très répandu, simple | web (LAMP), CMS (WordPress) |

> [!tip] Lequel choisir en 2026
> - **SQLite** quand tu n'as **pas besoin** d'un serveur (un fichier suffit) — sous-estimé, parfait pour beaucoup de cas.
> - **PostgreSQL** comme **défaut** dès qu'il faut un vrai serveur : robuste, fonctionnalités avancées (JSON, [[Bases de données vectorielles|pgvector]], partitionnement), extensible.
> - **MySQL/MariaDB** surtout par héritage (écosystème web existant).

## SQLite — la base « sans serveur »

```python
import sqlite3                          # intégré à Python, rien à installer
con = sqlite3.connect("app.db")         # un fichier = la base
con.execute("CREATE TABLE users(id INTEGER PRIMARY KEY, nom TEXT)")
```

> Pas de service à faire tourner, pas de réseau, pas d'identifiants : **un fichier**. Limite : un seul écrivain à la fois → pas pour de la forte concurrence. Mais imbattable de simplicité pour le local/embarqué.

## PostgreSQL — le défaut en production

Déployé comme un **[[Les services d'infrastructure (self-hosting)|service]]** (souvent en [[Docker Compose|conteneur]]) :

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}        # via un [[Gérer les secrets|secret]], pas en clair
    volumes:
      - pgdata:/var/lib/postgresql/data        # [[Les volumes (persister les données)|persistance obligatoire]]
volumes:
  pgdata:
```

Atouts PostgreSQL : transactions [[SQL avancé|ACID]] solides, types riches (JSON/JSONB, géospatial), **extensions** (pgvector pour le [[Introduction au RAG|RAG]], PostGIS…), réplication, performances.

> On s'y connecte avec une chaîne `postgresql://user:pwd@db:5432/app` (le `db` = nom du [[Le réseau Docker|service]]/[[Services (réseau)|Service K8s]]), ou via un ORM comme [[Bases de données (SQLAlchemy)|SQLAlchemy]].

## L'exploitation : ce qui compte vraiment

| Préoccupation | Détail |
|---|---|
| **Persistance** | un **[[Les volumes (persister les données)|volume]]** — sinon perte des données à la recréation du conteneur ! |
| **Sauvegardes** | `pg_dump` / `mysqldump` réguliers + **restauration testée** |
| **Identifiants** | dans un [[Gérer les secrets|coffre/secret]], jamais en clair |
| **Accès** | écouter sur le **réseau interne** seulement (`127.0.0.1` / réseau Docker), [[Pare-feu (firewall & UFW)|pas exposé]] |
| **Performance** | [[SQL avancé|index]], monitoring ([[Prometheus (collecter les métriques)|exporters]]) |
| **Migrations de schéma** | outils (Alembic pour SQLAlchemy, Flyway…) versionnés |

> [!danger] Le piège classique : la base sans volume ni sauvegarde
> Lancer PostgreSQL sans [[Les volumes (persister les données)|volume]] → un `docker compose down` **détruit la base**. Et un volume **n'est pas** une sauvegarde (disque mort = données perdues). Les deux sont nécessaires : volume (persistance) **+** dumps externes testés (résilience).

## Managé vs self-hosted

Rappel du [[Les services d'infrastructure (self-hosting)|choix structurant]] : une base **managée** (RDS, Cloud SQL…) délègue sauvegardes, réplication, MAJ et patchs de sécurité — souvent le bon choix en prod pour une donnée critique, car opérer une base correctement (sauvegardes, HA) demande de l'expertise.

## Points clés

- **SQLite** (un fichier, sans serveur) · **PostgreSQL** (le **défaut** prod, riche/extensible) · **MySQL/MariaDB** (web/héritage).
- PostgreSQL gère JSON, **pgvector** (RAG), extensions → couvre la plupart des besoins.
- Connexion via chaîne `postgresql://...@service:5432/db` ou [[Bases de données (SQLAlchemy)|ORM]].
- Exploitation : **volume** (persistance) **+ sauvegardes testées** (résilience), secrets, accès réseau interne, index, migrations.
- **Managé** souvent préférable en prod pour une donnée critique (sauvegardes/HA délégués).

## Liens

- [[Choisir une base de données (SQL vs NoSQL)]] · [[NoSQL & cache (Redis, MongoDB)]] · [[🗄️ SQL (MOC)]]
- [[Bases de données (SQLAlchemy)]] · [[Les volumes (persister les données)]] · [[Docker Compose]]
- [[🧩 Services (MOC)]]
