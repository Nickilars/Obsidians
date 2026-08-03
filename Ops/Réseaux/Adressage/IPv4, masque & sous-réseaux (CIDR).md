---
created: 23.06.2026 | 17:45
tags:
  - reseaux
  - adressage
  - ipv4
  - subnetting
---
# IPv4, masque & sous-réseaux (CIDR)

## Une adresse IPv4 = 32 bits

Une <mark style="background: #ADCCFFA6;">adresse IPv4</mark> s'écrit en **4 octets** séparés par des points (notation décimale pointée), chaque octet de 0 à 255 :

```
192.168.1.10
└┬┘ └┬┘ └┬┘ └┬┘
 8b  8b  8b  8b   = 32 bits au total  →  ~4,3 milliards d'adresses
```

## Partie réseau + partie hôte (le rôle du masque)

Une adresse IP se coupe en deux : une **partie réseau** (quel réseau) et une **partie hôte** (quelle machine sur ce réseau). C'est le <mark style="background: #FF5582A6;">masque de sous-réseau</mark> qui dit **où** se fait la coupure.

```
IP      : 192.168.1.   10
Masque  : 255.255.255.  0
          └─ réseau ─┘ └hôte┘
→ réseau = 192.168.1.0   ·   hôte = .10
```

- Les bits du masque à **1** = partie **réseau** ; les bits à **0** = partie **hôte**.
- `255.255.255.0` = 24 bits à 1 → 24 bits de réseau, 8 bits d'hôtes.

## La notation CIDR (la moderne)

Plutôt qu'écrire le masque en entier, on note le **nombre de bits réseau** après un `/` : c'est le <mark style="background: #ADCCFFA6;">CIDR</mark>.

| CIDR | Masque | Bits hôte | Hôtes utilisables |
|---|---|---|---|
| `/24` | 255.255.255.0 | 8 | 254 |
| `/16` | 255.255.0.0 | 16 | 65 534 |
| `/8` | 255.0.0.0 | 24 | 16 777 214 |
| `/30` | 255.255.255.252 | 2 | 2 (liaisons point-à-point) |

```
192.168.1.0/24   ≡   192.168.1.0  masque 255.255.255.0
```

## Les deux adresses « réservées » de chaque réseau

Dans un réseau, **2 adresses ne sont pas attribuables** à des hôtes :

| Adresse | Rôle |
|---|---|
| **Adresse réseau** (tous les bits hôte à 0) | identifie le réseau lui-même (`192.168.1.0`) |
| **Adresse de diffusion** (broadcast, tous les bits hôte à 1) | parle à **tous** les hôtes (`192.168.1.255`) |

> D'où la formule : **hôtes utilisables = 2^(bits hôte) − 2**. Pour un `/24` : 2⁸ − 2 = **254**.

## Découper en sous-réseaux (subnetting)

Le <mark style="background: #ADCCFFA6;">subnetting</mark> consiste à **emprunter des bits à la partie hôte** pour créer plusieurs sous-réseaux plus petits. Utile pour segmenter (par service, par étage…) et limiter la diffusion.

> Exemple : partir d'un `/24` (254 hôtes) et le découper en **deux** `/25` (126 hôtes chacun) :
> ```
> 192.168.1.0/25   → hôtes .1 à .126   (réseau .0, broadcast .127)
> 192.168.1.128/25 → hôtes .129 à .254 (réseau .128, broadcast .255)
> ```
> On a « pris » 1 bit à l'hôte (le 25ᵉ) pour distinguer 2 sous-réseaux.

> [!tip] La règle de calcul rapide
> - **+1 bit de réseau** = **2× plus** de sous-réseaux, **2× moins** d'hôtes chacun.
> - Hôtes utilisables = `2^(32 − CIDR) − 2`.
> - L'adresse réseau est le **début** du bloc ; le **broadcast** est juste avant le réseau suivant.

## La passerelle par défaut

Pour sortir de son réseau (vers Internet ou un autre sous-réseau), un hôte envoie ses paquets à la <mark style="background: #FF5582A6;">passerelle</mark> (*default gateway*) — généralement le **routeur** local (souvent `.1`, ex. `192.168.1.1`). Sans passerelle, on ne peut joindre que son propre réseau. (Routage détaillé en sous-thème D.)

## Points clés

- IPv4 = **32 bits** (4 octets 0-255) ; ~4,3 milliards d'adresses (d'où IPv6).
- Le **masque** sépare **partie réseau** / **partie hôte** ; noté en **CIDR** (`/24`).
- Chaque réseau réserve l'**adresse réseau** (.0) et le **broadcast** (.255) → **hôtes = 2^(bits hôte) − 2**.
- **Subnetting** = emprunter des bits hôte pour créer des sous-réseaux (segmentation).
- La **passerelle par défaut** (le routeur, souvent `.1`) permet de sortir du réseau.

## Liens

- [[Adresse MAC vs adresse IP]] · [[Adressage privé & NAT]] · [[IPv6 (aperçu)]]
- [[Les modèles en couches (OSI & TCP-IP)]]
- [[🌐 Réseaux (MOC)]]
