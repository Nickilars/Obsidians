---
created: 23.06.2026 | 18:15
tags:
  - reseaux
  - protocoles
  - ip
  - icmp
  - arp
---
# IP, ARP & ICMP (couche réseau)

Les protocoles de la [[Les modèles en couches (OSI & TCP-IP)|couche 3]] (réseau) : **IP** achemine, **ARP** fait le lien avec la couche 2, **ICMP** signale et diagnostique.

## IP — l'acheminement des paquets

Le protocole <mark style="background: #ADCCFFA6;">IP</mark> (*Internet Protocol*) transporte les [[L'encapsulation des données|paquets]] d'une source à une destination, en se basant sur les [[IPv4, masque & sous-réseaux (CIDR)|adresses IP]]. Deux caractéristiques clés :

| Caractéristique | Conséquence |
|---|---|
| **Sans connexion** | chaque paquet voyage indépendamment, sans « session » préalable |
| **Non fiable** (*best effort*) | IP ne garantit ni la livraison, ni l'ordre, ni l'absence de doublons |

> IP fait « de son mieux » pour livrer, mais ne promet rien. C'est volontaire : la **fiabilité** est gérée au-dessus, par [[TCP, UDP & les ports|TCP]] (couche 4). IP s'occupe juste de l'**adressage et du routage**.

### Le champ TTL (Time To Live)

Chaque paquet IP a un **TTL** : un compteur décrémenté à **chaque routeur** traversé. À 0, le paquet est **détruit** (et un message ICMP est renvoyé). Cela évite qu'un paquet tourne à l'infini en cas de boucle de routage — et c'est ce qui fait fonctionner `traceroute`.

## ARP — traduire IP → MAC (le pont L3 ↔ L2)

Rappel de [[Adresse MAC vs adresse IP|MAC vs IP]] : pour livrer une trame sur le LAN, il faut la **MAC** correspondant à l'IP de destination. <mark style="background: #FF5582A6;">ARP</mark> (*Address Resolution Protocol*) fait cette résolution :

```
"Qui a 192.168.1.10 ? Dis-moi ta MAC."   (requête ARP, diffusée à tout le LAN)
"Moi : A4:83:E7:2C:1B:9F."                (réponse ARP)
```

Le résultat est mis en **cache** (table ARP) pour éviter de redemander. (Consultable avec `ip neigh` / `arp -a`.)

> [!warning] ARP spoofing
> ARP n'a **aucune authentification** : un attaquant sur le LAN peut répondre à la place d'une autre machine (« c'est moi cette IP ») pour intercepter le trafic (*man-in-the-middle*). C'est une attaque classique vue côté [[🌐 Réseaux (MOC)|sécurité]] / TryHackMe.

## ICMP — signaler et diagnostiquer

<mark style="background: #ADCCFFA6;">ICMP</mark> (*Internet Control Message Protocol*) transporte des **messages de contrôle** : erreurs et diagnostics. Il ne transporte **pas** de données applicatives. Messages typiques : « destination injoignable », « TTL expiré », « echo request/reply ».

C'est le protocole derrière deux outils essentiels (détaillés au sous-thème E) :

| Outil | Utilise ICMP pour… |
|---|---|
| **ping** | envoyer un *echo request* et mesurer le temps de réponse (*echo reply*) → la machine répond-elle, et en combien de temps ([[Qu'est-ce qu'un réseau|latence]]) |
| **traceroute** | envoyer des paquets à **TTL croissant** (1, 2, 3…) ; chaque routeur qui détruit le paquet (TTL=0) se signale → on reconstitue le **chemin** |

> [!tip] Pourquoi un `ping` échoue parfois alors que le site marche
> Beaucoup de serveurs/pare-feu **bloquent ICMP** par sécurité. Un `ping` sans réponse ne signifie donc pas forcément que la machine est éteinte — juste qu'elle ne répond pas à ICMP.

## Comment ces trois s'articulent

```
Application veut joindre 142.250.x.x
  └─ IP : crée un paquet (adresse dest), décide de la route (passerelle si hors LAN)
       └─ ARP : trouve la MAC du prochain saut (routeur ou destination locale)
            └─ trame envoyée ; TTL décrémenté à chaque routeur
  ICMP : signale en cas de souci (injoignable, TTL expiré)
```

## Points clés

- **IP** (couche 3) achemine les paquets : **sans connexion** et **non fiable** (la fiabilité est à TCP).
- **TTL** : compteur décrémenté par routeur ; à 0 le paquet meurt → base de `traceroute`, anti-boucle.
- **ARP** traduit **IP → MAC** sur le LAN (mis en cache) ; non authentifié → **ARP spoofing**.
- **ICMP** = messages de contrôle/diagnostic (pas de données) → **ping** (echo) et **traceroute** (TTL croissant) ; souvent bloqué par les pare-feu.

## Liens

- [[Les modèles en couches (OSI & TCP-IP)]] · [[Adresse MAC vs adresse IP]] · [[TCP, UDP & les ports]]
- [[IPv4, masque & sous-réseaux (CIDR)]]
- [[🌐 Réseaux (MOC)]]
