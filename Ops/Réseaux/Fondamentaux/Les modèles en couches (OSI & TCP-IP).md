---
created: 23.06.2026 | 17:15
tags:
  - reseaux
  - fondamentaux
  - osi
  - tcp-ip
---
# Les modèles en couches (OSI & TCP/IP)

## Pourquoi découper en couches

Faire communiquer deux machines est complexe : signal physique, adressage, fiabilité, application… On **découpe** ce problème en **couches**, chacune avec une responsabilité précise. Chaque couche parle à la couche équivalente de l'autre machine, et s'appuie sur celle du dessous.

> Avantage : on peut changer une couche sans toucher les autres (passer du Wi-Fi à l'Ethernet ne change rien à HTTP). C'est le même principe d'**abstraction** que les couches d'un système logiciel.

## Le modèle OSI (7 couches) — la référence théorique

De la plus haute (proche de l'utilisateur) à la plus basse (le câble) :

| # | Couche | Rôle | Exemples |
|---|---|---|---|
| **7** | Application | l'interface avec les applis | HTTP, DNS, SMTP |
| **6** | Présentation | format, chiffrement, encodage | TLS, formats (JPEG) |
| **5** | Session | ouvrir/maintenir les sessions | — |
| **4** | Transport | **bout-à-bout**, fiabilité, ports | **TCP, UDP** |
| **3** | Réseau | **adressage logique & routage** | **IP**, ICMP |
| **2** | Liaison | adressage local (MAC), trames | Ethernet, Wi-Fi, ARP |
| **1** | Physique | bits sur le support | câble, fibre, ondes |

> [!tip] Le moyen mnémotechnique
> De 1 à 7 : *« **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way »* (Physique, Données/liaison, Network, Transport, Session, Présentation, Application). Les couches **les plus utiles au quotidien** : **2 (liaison/MAC)**, **3 (réseau/IP)**, **4 (transport/TCP-UDP)**, **7 (application/HTTP)**.

## Le modèle TCP/IP (4 couches) — celui d'Internet

OSI est théorique ; **TCP/IP** est le modèle **réellement utilisé** sur Internet. Il regroupe les couches OSI en 4 :

| Couche TCP/IP | Regroupe OSI | Protocoles |
|---|---|---|
| **Application** | 7-6-5 | HTTP, DNS, DHCP, TLS |
| **Transport** | 4 | TCP, UDP |
| **Internet** | 3 | IP, ICMP |
| **Accès réseau** | 2-1 | Ethernet, Wi-Fi |

## La correspondance OSI ↔ TCP/IP

```
OSI (7)                         TCP/IP (4)
7 Application ┐
6 Présentation├──────────────►  Application      (HTTP, DNS...)
5 Session     ┘
4 Transport   ───────────────►  Transport        (TCP, UDP)
3 Réseau      ───────────────►  Internet          (IP)
2 Liaison     ┐
1 Physique    ┘──────────────►  Accès réseau      (Ethernet, Wi-Fi)
```

## À quoi ça sert concrètement

- **Situer un protocole** : « DNS, c'est la couche 7 » ; « IP, c'est la 3 » ; « TCP, la 4 ».
- **Diagnostiquer** : un problème de câble = couche 1 ; de routage = couche 3 ; d'application = couche 7. On dépanne **couche par couche**.
- **Comprendre les outils** : un **switch** travaille en couche 2, un **routeur** en couche 3, un proxy HTTP en couche 7.

> On parle souvent de problème « niveau 7 » (applicatif) vs « niveau 4 » (transport) vs « niveau 3 » (réseau) : ces numéros viennent du modèle OSI.

## Points clés

- Le réseau est découpé en **couches** : chacune une responsabilité, indépendante des autres.
- **OSI = 7 couches** (théorique, référence) ; **TCP/IP = 4 couches** (réel, Internet).
- Couches clés : **2** (liaison/MAC), **3** (réseau/IP), **4** (transport/TCP-UDP), **7** (application/HTTP).
- Sert à **situer** les protocoles, **diagnostiquer** couche par couche, comprendre les équipements (switch L2, routeur L3).

## Liens

- [[Qu'est-ce qu'un réseau]] · [[L'encapsulation des données]]
- [[🌐 Réseaux (MOC)]]
