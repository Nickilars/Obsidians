---
created: 24.06.2026 | 20:00
tags:
  - services
  - base-de-donnees
  - sql
  - nosql
---
# Choisir une base de données (SQL vs NoSQL)

## Le grand partage : relationnel vs NoSQL

Tu connais déjà le [[🗄️ SQL (MOC)|relationnel]] (tables, [[Découvrir SQL|clés]], SQL). Le monde des bases de données s'organise autour d'une distinction fondamentale :

| | Relationnel (SQL) | NoSQL |
|---|---|---|
| Modèle | **tables** + relations, schéma fixe | varié (clé-valeur, document, graphe…) |
| Schéma | **rigide** (défini à l'avance) | **souple** (flexible/sans schéma) |
| Langage | **SQL** standard | propre à chaque base |
| Cohérence | **forte** (ACID) | souvent privilégie disponibilité/échelle |
| Idéal pour | données **structurées** et reliées (compta, métier) | gros volumes, données variées, mise à l'échelle horizontale |

> Ce n'est pas « l'un **ou** l'autre » : les architectures réelles utilisent **les deux** (polyglot persistence). Le relationnel reste le **choix par défaut** pour des données structurées ; le NoSQL répond à des besoins spécifiques.

## Les familles NoSQL

| Famille | Modèle | Exemples | Pour |
|---|---|---|---|
| **Clé-valeur** | une clé → une valeur | **Redis**, Memcached | [[NoSQL & cache (Redis, MongoDB)|cache]], sessions, files |
| **Document** | documents JSON | **MongoDB**, CouchDB | données semi-structurées, catalogues |
| **Colonne** | colonnes larges | Cassandra, ScyllaDB | très gros volumes, écriture massive |
| **Graphe** | nœuds + relations | Neo4j | réseaux sociaux, recommandations |
| **Vectorielle** | vecteurs (embeddings) | [[Bases de données vectorielles|Qdrant, pgvector]] | recherche sémantique, [[Introduction au RAG|RAG]] |

## ACID vs BASE (le compromis de cohérence)

| | ACID (relationnel) | BASE (beaucoup de NoSQL) |
|---|---|---|
| Priorité | **cohérence** garantie ([[SQL avancé|transactions]]) | **disponibilité** & échelle |
| Exemple | un virement bancaire (tout ou rien) | un fil d'actualité (cohérence « à terme ») |

> [!tip] Le théorème CAP en une phrase
> Sur un système **distribué**, en cas de panne réseau, on doit choisir entre **Cohérence** et **Disponibilité** (on ne peut pas tout garantir). Le relationnel classique penche **cohérence** ; beaucoup de NoSQL penchent **disponibilité** pour passer à l'échelle. D'où le choix selon ce qui compte le plus pour **tes** données.

## L'arbre de décision

```
Données structurées, reliées, cohérence critique (compta, métier) ?  → RELATIONNEL ([[Bases relationnelles (PostgreSQL, MySQL, SQLite)|PostgreSQL]])
Cache / sessions / compteurs ultra-rapides ?                          → clé-valeur ([[NoSQL & cache (Redis, MongoDB)|Redis]])
Documents JSON au schéma variable ?                                   → document (MongoDB)
Recherche sémantique / IA ?                                           → [[Bases de données vectorielles|vectorielle]]
Relations complexes (graphe social) ?                                 → graphe (Neo4j)
```

> [!warning] Ne pas choisir NoSQL « parce que c'est moderne »
> Le relationnel ([[Bases relationnelles (PostgreSQL, MySQL, SQLite)|PostgreSQL]]) couvre l'immense majorité des besoins, gère même le JSON et le [[Bases de données vectorielles|vectoriel]] (pgvector). Choisis NoSQL pour un **besoin réel** (échelle, modèle de données, performance d'un cas précis), pas par effet de mode.

## Considérations d'exploitation (transverses)

Quelle que soit la base, en tant que [[Les services d'infrastructure (self-hosting)|service]] :
- **Persistance** : [[Les volumes (persister les données)|volumes]] (jamais une base sans volume !).
- **Sauvegardes** testées (dump réguliers, restauration vérifiée).
- **Sécurité** : [[Gérer les secrets|secrets]] pour les identifiants, accès restreint au réseau interne.
- **Performance** : [[SQL avancé|index]], monitoring.

## Points clés

- **Relationnel** (SQL, schéma rigide, ACID) = défaut pour données structurées/reliées ; **NoSQL** = familles variées pour besoins spécifiques.
- Familles NoSQL : **clé-valeur** (Redis/cache), **document** (MongoDB), colonne, graphe, **vectorielle** (RAG).
- **ACID** (cohérence) vs **BASE** (dispo/échelle) ; **CAP** : en distribué, choisir cohérence **ou** disponibilité.
- Choisir selon le **besoin réel** (PostgreSQL couvre énormément, JSON et vectoriel inclus), pas la mode.
- Exploitation : volumes, **sauvegardes testées**, secrets, index.

## Liens

- [[Bases relationnelles (PostgreSQL, MySQL, SQLite)]] · [[NoSQL & cache (Redis, MongoDB)]] · [[Bases de données vectorielles]]
- [[🗄️ SQL (MOC)]] · [[Les volumes (persister les données)]]
- [[🧩 Services (MOC)]]
