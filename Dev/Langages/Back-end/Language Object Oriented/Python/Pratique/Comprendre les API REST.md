---
created: 23.06.2026 | 09:30
tags:
  - python
  - api
  - rest
  - pratique
---
# Comprendre les API REST

> Note **conceptuelle** : comprendre ce qu'est une API REST avant de la consommer en Python avec [[Requests (HTTP & API)]].

## Qu'est-ce qu'une API ?

Une <mark style="background: #ADCCFFA6;">API</mark> (*Application Programming Interface*) est une **porte d'entrée** qu'un service expose pour qu'un programme dialogue avec lui. Une **API REST** est un style d'API qui fonctionne au-dessus de **HTTP** (le protocole du web).

> Image : le serveur est un restaurant. L'API REST est le **menu + le serveur** : tu commandes selon des règles précises (verbes HTTP, URLs), et la cuisine te renvoie un plat (des données, en général du [[Manipuler des données JSON|JSON]]).

## Le principe : des ressources et des URLs

En REST, tout est une <mark style="background: #FF5582A6;">ressource</mark> identifiée par une URL (un *endpoint*) :

```
https://api.exemple.com/users          -> la collection des utilisateurs
https://api.exemple.com/users/42       -> l'utilisateur n°42
https://api.exemple.com/users/42/posts -> les posts de l'utilisateur 42
```

## Les verbes HTTP (les actions)

Une même URL fait des choses différentes selon le **verbe** employé :

| Verbe | Action | Exemple |
|---|---|---|
| `GET` | **lire** (ne modifie rien) | récupérer l'utilisateur 42 |
| `POST` | **créer** | ajouter un nouvel utilisateur |
| `PUT` | **remplacer** entièrement | mettre à jour tout l'utilisateur 42 |
| `PATCH` | **modifier** partiellement | changer juste l'email |
| `DELETE` | **supprimer** | supprimer l'utilisateur 42 |

## Les codes de statut (la réponse)

Le serveur répond toujours avec un **code** à 3 chiffres qui dit comment ça s'est passé. La 1ʳᵉ centaine donne la catégorie :

| Plage | Sens | Exemples courants |
|---|---|---|
| **2xx** | ✅ succès | `200 OK`, `201 Created`, `204 No Content` |
| **3xx** | redirection | `301 Moved`, `304 Not Modified` |
| **4xx** | erreur du **client** (toi) | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **5xx** | erreur du **serveur** | `500 Internal Error`, `503 Unavailable` |

> Réflexe : **4xx = c'est ta requête** qui pose problème ; **5xx = c'est le serveur** qui a planté.

## Anatomie d'une requête / réponse

```
REQUÊTE                              RÉPONSE
GET /users/42 HTTP/1.1               HTTP/1.1 200 OK
Host: api.exemple.com                Content-Type: application/json
Authorization: Bearer <token>
                                     {"id": 42, "nom": "Alice"}
```

Éléments clés :
- **Headers** (en-têtes) : métadonnées (type de contenu, authentification…).
- **Body** (corps) : les données, en général du JSON.
- **Authentification** : souvent un *token* dans le header `Authorization: Bearer ...`, ou une clé d'API.

## Points clés

- API REST = interface au-dessus de **HTTP** ; les données circulent surtout en **JSON**.
- Une **ressource** = une URL (endpoint) ; le **verbe** HTTP dit quoi en faire.
- `GET` lire · `POST` créer · `PUT`/`PATCH` modifier · `DELETE` supprimer.
- Codes : **2xx** ok, **4xx** erreur client, **5xx** erreur serveur.
- Headers = métadonnées (dont l'auth) ; body = les données.

## Liens

- [[Requests (HTTP & API)]] — consommer une API REST en Python
- [[Manipuler des données JSON]]
- [[🐍 Python (MOC)]]
