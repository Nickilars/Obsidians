---
created: 24.06.2026 | 20:00
tags:
  - services
  - nosql
  - redis
  - mongodb
---
# NoSQL & cache (Redis, MongoDB)

Les bases [[Choisir une base de données (SQL vs NoSQL)|NoSQL]] répondent à des besoins que le [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|relationnel]] couvre mal : vitesse extrême (cache), schéma souple, mise à l'échelle. Les deux plus courantes : **Redis** (clé-valeur) et **MongoDB** (document).

## Redis — la clé-valeur ultra-rapide (en mémoire)

<mark style="background: #ADCCFFA6;">Redis</mark> stocke des paires **clé → valeur** **en mémoire (RAM)** → des opérations en **microsecondes**. Ce n'est pas une base « principale » mais un **accélérateur** posé à côté.

| Cas d'usage | Pourquoi Redis |
|---|---|
| **Cache** | mettre en cache des résultats coûteux (requêtes [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|SQL]], appels d'API) → soulager la base |
| **Sessions** | stocker les sessions web (rapide, partagé entre instances) |
| **Compteurs / rate limiting** | incréments atomiques très rapides |
| **Files / pub-sub** | files de tâches (Celery), messages temps réel |

```bash
SET user:42:nom "Alice"        # écrire une clé
GET user:42:nom                # lire
SET session:abc "..." EX 3600  # avec expiration (TTL 1h) ⭐
INCR compteur_vues             # incrément atomique
```

> [!tip] Le pattern cache (cache-aside)
> 1. l'app cherche dans **Redis** ; 2. **trouvé** → réponse immédiate ; 3. **absent** → requête à la [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|base SQL]], puis on **stocke dans Redis** (avec un TTL). Les requêtes suivantes sont servies en mémoire. C'est l'usage n°1 de Redis et un énorme gain de performance.

> Redis est **en mémoire** → rapide mais limité par la RAM, et volatil par défaut (persistance optionnelle via snapshots/AOF). On y met du **cache et de l'éphémère**, pas la donnée de référence.

## MongoDB — la base documentaire

<mark style="background: #FF5582A6;">MongoDB</mark> stocke des **documents JSON** (BSON) au schéma **flexible**. Pratique quand la structure des données varie ou évolue souvent.

```javascript
db.users.insertOne({ nom: "Alice", roles: ["admin"], adresse: { ville: "Genève" } })
db.users.find({ "adresse.ville": "Genève" })
```

| Atout | Limite |
|---|---|
| schéma souple (pas de migration rigide) | pas de [[Jointures & sous-requêtes|jointures]] riches comme SQL |
| documents imbriqués naturels (≈ [[Dictionnaires|dict]]/JSON) | cohérence/transactions historiquement plus faibles |
| mise à l'échelle horizontale (sharding) | risque de données incohérentes si mal modélisé |

> [!warning] « Schéma flexible » ≠ « pas de modèle »
> L'absence de schéma imposé est pratique, mais sans discipline, on se retrouve avec des documents incohérents (champs présents ici, absents là). Et souvent, des données **structurées et reliées** sont **mieux** dans du [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|relationnel]] (qui gère d'ailleurs le JSON avec PostgreSQL/JSONB).

## Les bases vectorielles (rappel)

La famille NoSQL inclut les [[Bases de données vectorielles|bases vectorielles]] (Qdrant, Chroma, pgvector…), centrales pour le [[Introduction au RAG|RAG]] — déjà traitées côté IA. Elles stockent des **embeddings** et font de la recherche par similarité.

## Quand utiliser quoi (récap)

```
Donnée de référence, structurée, reliée  → [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|PostgreSQL]]
Cache / sessions / compteurs / files      → Redis (en mémoire, TTL)
Documents JSON au schéma variable         → MongoDB
Recherche sémantique / IA                 → [[Bases de données vectorielles|vectorielle]]
```

> Architecture typique : **PostgreSQL** (vérité) **+ Redis** (cache/sessions) côte à côte. C'est le combo le plus courant.

## Exploitation

Mêmes préoccupations que toute [[Choisir une base de données (SQL vs NoSQL)|base]] : [[Les volumes (persister les données)|persistance]] (même Redis si on veut garder le cache), **sauvegardes**, [[Gérer les secrets|secrets]], accès réseau interne, monitoring.

## Points clés

- **Redis** : clé-valeur **en mémoire**, ultra-rapide → **cache** (pattern cache-aside + TTL), sessions, compteurs, files. Éphémère (pas la donnée de référence).
- **MongoDB** : base **documentaire** (JSON, schéma souple) → données variables ; mais « flexible ≠ sans modèle ».
- **Vectorielles** = famille NoSQL pour le RAG ([[Bases de données vectorielles|déjà vu]]).
- Combo courant : **PostgreSQL (vérité) + Redis (cache)**.
- Données structurées/reliées → préférer le relationnel (gère aussi le JSON).

## Liens

- [[Choisir une base de données (SQL vs NoSQL)]] · [[Bases relationnelles (PostgreSQL, MySQL, SQLite)]] · [[Bases de données vectorielles]]
- [[Introduction au RAG]] · [[Les volumes (persister les données)]]
- [[🧩 Services (MOC)]]
