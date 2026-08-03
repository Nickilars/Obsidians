---
created: 23.06.2026 | 18:15
tags:
  - reseaux
  - protocoles
  - http
  - https
  - tls
---
# HTTP & HTTPS (le web)

## HTTP : le protocole du web

<mark style="background: #ADCCFFA6;">HTTP</mark> (*HyperText Transfer Protocol*) est le protocole applicatif ([[Les modèles en couches (OSI & TCP-IP)|couche 7]]) qui régit les échanges du web : un **client** (navigateur) envoie une **requête**, un **serveur** renvoie une **réponse**. Il s'appuie sur [[TCP, UDP & les ports|TCP]] (port **80**).

> Tu as déjà vu HTTP côté applicatif dans [[Comprendre les API REST]] et [[Requests (HTTP & API)]] — ici on le situe dans la **pile réseau**. Les concepts (verbes, codes) sont les mêmes ; on ne les ré-explique pas en détail, on renvoie aux notes existantes.

## Requête / réponse (rappel situé réseau)

```
REQUÊTE                             RÉPONSE
GET /page HTTP/1.1                  HTTP/1.1 200 OK
Host: exemple.com                   Content-Type: text/html
User-Agent: ...
(corps éventuel)                    (corps : le HTML / JSON)
```

- **Verbes** : `GET` (lire), `POST` (créer), `PUT`/`PATCH` (modifier), `DELETE` → détaillés dans [[Comprendre les API REST]].
- **Codes** : `2xx` succès, `3xx` redirection, `4xx` erreur client, `5xx` erreur serveur.
- **Sans état** (*stateless*) : chaque requête est indépendante → d'où les **cookies**/sessions/tokens pour « se souvenir » de l'utilisateur.

## HTTP/1.1 → HTTP/2 → HTTP/3

| Version | Apport | Transport |
|---|---|---|
| **HTTP/1.1** | une requête à la fois par connexion (lent) | TCP |
| **HTTP/2** | **multiplexage** (plusieurs requêtes en parallèle sur une connexion), compression des en-têtes | TCP |
| **HTTP/3** | encore plus rapide, supprime le blocage de tête de ligne | **QUIC** (sur **UDP**) |

> Évolution notable : **HTTP/3 abandonne TCP pour QUIC (sur UDP)** afin de réduire la latence — un cas où l'on préfère [[TCP, UDP & les ports|UDP]] avec fiabilité gérée au-dessus.

## HTTPS : HTTP + chiffrement (TLS)

<mark style="background: #FF5582A6;">HTTPS</mark> = HTTP **dans un tunnel chiffré TLS** (port **443**). Il garantit trois choses :

| Garantie | Signifie |
|---|---|
| **Confidentialité** | le trafic est **chiffré** (un espion ne lit rien) |
| **Intégrité** | les données ne peuvent pas être **modifiées** en transit |
| **Authenticité** | le **certificat** prouve que le serveur est bien celui qu'il prétend |

### Le certificat & l'autorité de certification

Le serveur présente un **certificat** signé par une **autorité de certification (CA)** de confiance. Le navigateur le vérifie → le cadenas 🔒. Les certificats gratuits **Let's Encrypt** ont généralisé HTTPS (et s'automatisent, ex. cert-manager côté [[Ingress (exposer ses services)|Kubernetes]]).

### La poignde de main TLS (simplifiée)

```
1. handshake TCP ([[TCP, UDP & les ports|SYN/SYN-ACK/ACK]])
2. handshake TLS : le serveur envoie son certificat ; client et serveur
   négocient les clés de chiffrement
3. échange HTTP désormais CHIFFRÉ
```

> [!tip] Aujourd'hui, HTTPS partout
> HTTP simple expose tout en clair (mots de passe inclus). HTTPS est devenu le **standard** : les navigateurs marquent un site HTTP comme « non sécurisé ». Pour une API ou un site, c'est non négociable.

## Lien avec le reste du vault

- Applicatif : [[Comprendre les API REST]], [[Requests (HTTP & API)]] (verbes, statuts, headers, auth).
- Exposition : [[Ingress (exposer ses services)]] route le HTTP(S) vers des services ; [[Le réseau Docker|`-p`]] publie le port.

## Points clés

- **HTTP** (couche 7, sur **TCP/80**) : requête/réponse, **sans état** (→ cookies/tokens).
- Évolutions : **HTTP/2** (multiplexage), **HTTP/3** (sur **QUIC/UDP**, plus rapide).
- **HTTPS** = HTTP + **TLS** (port **443**) → **confidentialité + intégrité + authenticité**.
- **Certificat** signé par une **CA** (Let's Encrypt = HTTPS gratuit/automatisable) ; handshake TCP puis TLS.
- Verbes/codes détaillés dans [[Comprendre les API REST]].

## Liens

- [[TCP, UDP & les ports]] · [[DNS (résolution de noms)]]
- [[Comprendre les API REST]] · [[Requests (HTTP & API)]] · [[Ingress (exposer ses services)]]
- [[🌐 Réseaux (MOC)]]
