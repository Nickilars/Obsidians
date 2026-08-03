---
created: 23.06.2026 | 17:45
tags:
  - reseaux
  - adressage
  - mac
  - ip
---
# Adresse MAC vs adresse IP

Deux adresses coexistent pour identifier une machine, à **deux couches** différentes. Les confondre est l'erreur classique.

## La distinction fondamentale

| | Adresse MAC | Adresse IP |
|---|---|---|
| [[Les modèles en couches (OSI & TCP-IP)|Couche]] | **2** (liaison) | **3** (réseau) |
| Nature | **physique**, gravée dans la carte réseau | **logique**, attribuée par le réseau |
| Portée | le **réseau local** (LAN) | de bout en bout, **à travers Internet** |
| Change ? | fixe (liée au matériel) | change selon le réseau où tu te connectes |
| Format | `A4:83:E7:2C:1B:9F` (48 bits, hexa) | `192.168.1.10` (IPv4) |

> Analogie : l'**IP** est comme ton **adresse postale** (où te livrer, peut changer si tu déménages). La **MAC** est comme ton **numéro de carte d'identité** (fixe, propre à toi). Le réseau a besoin des deux.

## Pourquoi DEUX adresses ?

- L'**IP** permet d'**acheminer** un paquet à travers le monde, de réseau en réseau (le routage se fait sur l'IP).
- La **MAC** permet la **livraison finale** sur le dernier segment local : une fois le paquet arrivé sur ton LAN, c'est la MAC qui désigne la **carte réseau** exacte.

```
Internet ──(routage sur IP)──► ton routeur ──(livraison locale sur MAC)──► ta machine
```

> L'IP voyage **inchangée** de bout en bout (l'identité logique de la destination). La MAC, elle, **change à chaque saut** : elle ne désigne que l'étape locale suivante.

## Le pont entre les deux : ARP

Sur un LAN, une machine connaît l'IP de destination mais a besoin de la **MAC** correspondante pour lui livrer la [[L'encapsulation des données|trame]]. Le protocole <mark style="background: #FF5582A6;">ARP</mark> (*Address Resolution Protocol*) fait cette traduction **IP → MAC** :

```
"Qui a l'IP 192.168.1.10 ? Donne-moi ta MAC."  (diffusion sur le LAN)
"C'est moi, ma MAC est A4:83:E7:2C:1B:9F."       (réponse)
```

Le résultat est gardé dans une **table ARP** (cache) pour ne pas redemander à chaque fois. (ARP est détaillé avec les protocoles, sous-thème C.)

## L'adresse MAC en détail

- **48 bits**, notés en hexadécimal : `A4:83:E7:2C:1B:9F`.
- Les **3 premiers octets** = le **fabricant** (OUI, ex. constructeur de la carte).
- Théoriquement unique au monde (mais **falsifiable** logiciellement → *MAC spoofing*, un sujet de [[🌐 Réseaux (MOC)|sécurité]]).

## L'adresse IP en détail

- Identifie un hôte **sur un réseau** ; détaillée pour IPv4 dans [[IPv4, masque & sous-réseaux (CIDR)]].
- Composée d'une **partie réseau** + une **partie hôte** (déterminées par le masque).
- Attribuée manuellement (statique) ou automatiquement (par **DHCP**, sous-thème C).

## Points clés

- **MAC** = adresse **physique** (couche 2), fixe, **locale** ; **IP** = adresse **logique** (couche 3), modifiable, **mondiale**.
- L'**IP achemine** de bout en bout (inchangée) ; la **MAC livre** localement (change à chaque saut).
- **ARP** traduit **IP → MAC** sur le LAN (puis met en cache).
- MAC : 48 bits hexa, 3 premiers octets = fabricant (falsifiable).

## Liens

- [[Les modèles en couches (OSI & TCP-IP)]] · [[L'encapsulation des données]] · [[IPv4, masque & sous-réseaux (CIDR)]]
- [[🌐 Réseaux (MOC)]]
