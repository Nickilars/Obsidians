---
created: 23.06.2026 | 18:15
tags:
  - reseaux
  - protocoles
  - tcp
  - udp
  - ports
---
# TCP, UDP & les ports

La [[Les modèles en couches (OSI & TCP-IP)|couche 4 (transport)]] gère la communication **de bout en bout** entre applications. Deux protocoles, deux philosophies opposées : **TCP** (fiable) et **UDP** (rapide).

## Les ports : distinguer les applications

Une [[IPv4, masque & sous-réseaux (CIDR)|adresse IP]] identifie une **machine** ; un <mark style="background: #ADCCFFA6;">port</mark> identifie une **application** sur cette machine. C'est ce qui permet à un serveur de faire tourner un site web **et** une base de données en même temps : ports différents.

```
142.250.1.5 : 443
└── IP : la machine ┘ └ port : l'appli (ici HTTPS) ┘
```

Un couple **IP + port** = un **socket** (un point de communication). Une connexion est définie par deux sockets (source et destination).

### Les ports « bien connus » (à mémoriser)

| Port | Service |
|---|---|
| **22** | SSH |
| **53** | DNS |
| **80** | HTTP |
| **443** | HTTPS |
| **25 / 587** | SMTP (mail) |
| **3306** | MySQL · **5432** PostgreSQL |

> Ports **0-1023** = « bien connus » (réservés aux services standards, nécessitent des privilèges). **1024-49151** = enregistrés. **49152+** = éphémères (attribués dynamiquement au client). Liste vue sur la machine avec `ss`/`netstat` (sous-thème E).

## TCP — fiable et ordonné

<mark style="background: #FF5582A6;">TCP</mark> (*Transmission Control Protocol*) établit une **connexion** et **garantit** la livraison : tout arrive, dans l'ordre, sans doublon. Il corrige ce qu'[[IP, ARP & ICMP (couche réseau)|IP]] ne garantit pas.

### Le *three-way handshake* (établir la connexion)

```
Client ──── SYN ────►  Serveur     "je veux me connecter"
Client ◄── SYN-ACK ──  Serveur     "ok, et toi ?"
Client ──── ACK ────►  Serveur     "ok, c'est parti"
→ connexion établie, les données peuvent circuler
```

Mécanismes de fiabilité de TCP : **accusés de réception** (ACK), **retransmission** des paquets perdus, **remise en ordre**, **contrôle de flux** et **de congestion** (adapter le débit).

> [!tip] Pourquoi le handshake compte
> Cet échange en 3 temps est ce que `nmap` détecte pour savoir si un port est ouvert. C'est aussi pourquoi TCP a une **latence de démarrage** (un aller-retour avant d'envoyer la moindre donnée).

## UDP — rapide et sans garantie

<mark style="background: #FF5582A6;">UDP</mark> (*User Datagram Protocol*) envoie les données **sans connexion ni garantie** : pas de handshake, pas d'ACK, pas de remise en ordre. C'est « j'envoie et tant pis ». En échange : **rapide**, **léger**, faible latence.

## TCP vs UDP : le comparatif

| | TCP | UDP |
|---|---|---|
| Connexion | oui (handshake) | non |
| Fiabilité | garantie (ACK, retransmission) | aucune |
| Ordre | préservé | non garanti |
| Vitesse / overhead | plus lent, plus lourd | **rapide, léger** |
| Usage | web, mail, SSH, transferts, **bases de données** | **DNS**, streaming, voix/vidéo (VoIP), jeux, [[IP, ARP & ICMP (couche réseau)|ICMP]]-like |

> Règle : **TCP** quand il ne faut **rien perdre** (une page web, un fichier). **UDP** quand la **vitesse** prime et qu'une perte est tolérable (une trame de visio perdue, on continue).

## Comment ça relie à ce que tu connais

- [[Comprendre les API REST|HTTP/REST]] et [[Requests (HTTP & API)|requests]] s'appuient sur **TCP** (port 80/443).
- [[Le réseau Docker|`-p 8080:80`]] et [[Services (réseau)|les Services K8s]] manipulent ces **ports**.
- [[DNS (résolution de noms)|DNS]] utilise surtout **UDP** (port 53) pour sa rapidité.

## Points clés

- **Port** = identifie une **application** ; **IP + port = socket**. Ports connus : 22 SSH, 53 DNS, 80 HTTP, 443 HTTPS.
- **TCP** : connexion (**handshake SYN/SYN-ACK/ACK**), **fiable et ordonné** → web, fichiers, BDD.
- **UDP** : sans connexion, **rapide mais sans garantie** → DNS, streaming, voix, jeux.
- Choisir : **TCP** = ne rien perdre ; **UDP** = vitesse, perte tolérable.

## Liens

- [[IP, ARP & ICMP (couche réseau)]] · [[DNS (résolution de noms)]] · [[HTTP & HTTPS (le web)]]
- [[Comprendre les API REST]] · [[Requests (HTTP & API)]] · [[Le réseau Docker]]
- [[🌐 Réseaux (MOC)]]
