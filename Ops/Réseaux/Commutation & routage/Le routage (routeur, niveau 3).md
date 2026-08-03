---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - routage
  - routeur
---
# Le routage (routeur, niveau 3)

## Le routeur : relier des réseaux différents

Là où un [[La commutation (switch, niveau 2)|switch]] relie les machines **d'un même réseau**, un <mark style="background: #ADCCFFA6;">routeur</mark> relie des **réseaux différents** entre eux. Il travaille à la [[Les modèles en couches (OSI & TCP-IP)|couche 3]] et décide du chemin d'après l'[[IPv4, masque & sous-réseaux (CIDR)|adresse IP]] de destination.

> Sans routeur, tu ne peux parler qu'aux machines de **ton** réseau. Le routeur est la **porte** vers les autres réseaux — et vers Internet.

## La passerelle par défaut

Quand un hôte veut joindre une IP **hors de son réseau**, il envoie le paquet à sa <mark style="background: #FF5582A6;">passerelle par défaut</mark> (*default gateway*) — le routeur local (souvent `.1`). L'hôte détermine « dans mon réseau ou non ? » grâce au [[IPv4, masque & sous-réseaux (CIDR)|masque de sous-réseau]] :

```
Destination dans mon sous-réseau ?
  ├─ OUI → livraison directe (ARP → MAC → trame)
  └─ NON → j'envoie à la PASSERELLE, qui se charge de router
```

## La table de routage

Un routeur (et chaque hôte) possède une **table de routage** : une liste de règles « pour atteindre tel réseau, passer par tel chemin ».

```
Destination        Passerelle       Interface
192.168.1.0/24     directement      eth0        (mon réseau local)
0.0.0.0/0          203.0.113.1      eth1        (route par DÉFAUT = tout le reste)
```

> La route **`0.0.0.0/0`** est la **route par défaut** : « tout ce qui n'a pas de règle plus précise passe par là ». Le routeur choisit toujours la correspondance la **plus spécifique** (préfixe le plus long). On consulte la table avec `ip route` (sous-thème E).

## Le voyage d'un paquet, de saut en saut

Un paquet traverse souvent **plusieurs routeurs** (*hops*) avant d'arriver. À chaque saut :

```
- l'IP de destination reste INCHANGÉE (de bout en bout)
- la MAC change à CHAQUE saut (cf. [[Adresse MAC vs adresse IP]])
- le TTL est décrémenté ([[IP, ARP & ICMP (couche réseau)|IP]]) ; à 0 → paquet détruit
```

C'est exactement ce que révèle `traceroute` : la liste des routeurs traversés.

## Routage statique vs dynamique

| | Statique | Dynamique |
|---|---|---|
| Configuration | routes **écrites à la main** | routeurs s'**échangent** les routes via un protocole |
| Adapté à | petits réseaux, routes fixes | grands réseaux, redondance |
| Protocoles | — | **OSPF**, **BGP** (BGP = le routage **entre opérateurs**, l'épine dorsale d'Internet) |

> Internet fonctionne grâce à **BGP** : les grands réseaux (FAI, datacenters) s'annoncent mutuellement les routes pour atteindre chaque bloc d'adresses.

## NAT : le routeur traduit aussi

Le routeur de ta box fait aussi du [[Adressage privé & NAT|NAT]] : il route **et** traduit tes IP privées vers son IP publique pour sortir sur Internet.

## Switch + routeur : la synthèse

```
[PC] ──trame(MAC)──► [SWITCH] ──► [ROUTEUR/passerelle] ──paquet(IP)──► autres réseaux / Internet
   couche 2 (local)               couche 3 (inter-réseaux)
```

→ Le trajet complet bout-à-bout est détaillé dans [[Le trajet d'un paquet (synthèse)]].

## Points clés

- **Routeur** = couche **3**, relie des **réseaux différents**, décide par **IP**.
- Hors de son réseau → l'hôte passe par la **passerelle par défaut** (le routeur, souvent `.1`).
- **Table de routage** : règle la plus **spécifique** gagne ; `0.0.0.0/0` = route par **défaut**.
- De saut en saut : **IP fixe**, **MAC change**, **TTL décrémente**.
- Routage **statique** (manuel) vs **dynamique** (OSPF, **BGP** pour Internet) ; le routeur fait aussi le **NAT**.

## Liens

- [[La commutation (switch, niveau 2)]] · [[IPv4, masque & sous-réseaux (CIDR)]] · [[Adressage privé & NAT]] · [[IP, ARP & ICMP (couche réseau)]]
- [[Le trajet d'un paquet (synthèse)]]
- [[🌐 Réseaux (MOC)]]
