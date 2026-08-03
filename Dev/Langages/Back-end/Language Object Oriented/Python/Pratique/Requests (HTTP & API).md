---
created: 23.06.2026 | 09:30
tags:
  - python
  - requests
  - http
  - api
  - pratique
---
# Requests : HTTP & API

## À quoi ça sert

<mark style="background: #ADCCFFA6;">requests</mark> est LA bibliothèque pour faire des **appels HTTP** en Python : interroger une [[Comprendre les API REST|API REST]], télécharger une page, envoyer des données à un service. Elle est simple et lisible, d'où sa popularité.

Ce n'est pas dans la stdlib :

```bash
pip install requests        # ou : uv add requests
```

## Une requête GET (lire)

```python
import requests

reponse = requests.get("https://api.github.com/users/torvalds")

print(reponse.status_code)   # 200  -> le code de statut
data = reponse.json()        # convertit la réponse JSON en dict Python
print(data["name"])          # Linus Torvalds
```

> `reponse.json()` fait le `json.loads` pour toi → tu récupères directement un [[Dictionnaires|dict]].

## L'objet réponse

```python
reponse.status_code   # 200, 404, 500...  (voir [[Comprendre les API REST]])
reponse.json()        # corps interprété comme JSON -> dict/list
reponse.text          # corps brut en texte
reponse.headers       # en-têtes de la réponse (dict)
reponse.ok            # True si le code est < 400
```

## Passer des paramètres d'URL (`params`)

Plutôt que de construire l'URL à la main avec des `?` et `&`, on passe un dict :

```python
params = {"q": "python", "page": 2}
r = requests.get("https://api.exemple.com/search", params=params)
# URL réellement appelée : .../search?q=python&page=2
```

## Envoyer des données : POST

```python
# Envoyer du JSON (cas le plus courant avec les APIs)
nouveau = {"nom": "Alice", "role": "admin"}
r = requests.post("https://api.exemple.com/users", json=nouveau)

# Envoyer un formulaire (form-urlencoded)
r = requests.post("https://exemple.com/login", data={"user": "x", "pwd": "y"})
```

> `json=...` sérialise le dict en JSON **et** pose le header `Content-Type: application/json`. `data=...` envoie un formulaire classique.

## Headers et authentification

```python
headers = {"Authorization": "Bearer MON_TOKEN"}
r = requests.get("https://api.exemple.com/me", headers=headers)

# Authentification basique (user/mot de passe)
r = requests.get("https://api.exemple.com", auth=("user", "motdepasse"))
```

## Les autres verbes

```python
requests.put("https://api.exemple.com/users/42", json={...})    # remplacer
requests.patch("https://api.exemple.com/users/42", json={...})  # modifier
requests.delete("https://api.exemple.com/users/42")             # supprimer
```

## Gérer les erreurs (important !)

> [!warning] Toujours un timeout, toujours vérifier le statut
> Sans `timeout`, un appel peut **bloquer indéfiniment**. Et un code 404/500 ne lève **pas** d'exception tout seul : il faut le provoquer avec `raise_for_status()`.

```python
import requests

try:
    r = requests.get("https://api.exemple.com/data", timeout=10)
    r.raise_for_status()          # lève une exception si code >= 400
    data = r.json()
except requests.exceptions.Timeout:
    print("Le serveur n'a pas répondu à temps")
except requests.exceptions.HTTPError as e:
    print(f"Erreur HTTP : {e}")
except requests.exceptions.RequestException as e:
    print(f"Erreur réseau : {e}")    # exception parente : attrape tout
```

## Réutiliser une session

Pour plusieurs appels au même service (mêmes headers/auth, connexion réutilisée = plus rapide) :

```python
session = requests.Session()
session.headers.update({"Authorization": "Bearer TOKEN"})

session.get("https://api.exemple.com/users")
session.get("https://api.exemple.com/posts")   # réutilise headers + connexion
```

## Points clés

- `pip install requests` ; `requests.get/post/put/patch/delete`.
- `r.json()` → dict Python ; `r.status_code`, `r.text`, `r.headers`.
- `params=` (query string), `json=` (corps JSON), `headers=` (dont l'auth).
- **Toujours** `timeout=` + `r.raise_for_status()` + un `try/except`.
- `requests.Session()` pour enchaîner des appels au même service.

## Liens

- [[Comprendre les API REST]] · [[Manipuler des données JSON]] · [[Exceptions]]
- [[🐍 Python (MOC)]]
