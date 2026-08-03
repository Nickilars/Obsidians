---
created: 23.06.2026 | 17:45
tags:
  - reseaux
  - adressage
  - ipv6
---
# IPv6 (aperçu)

## Pourquoi IPv6

L'[[IPv4, masque & sous-réseaux (CIDR)|IPv4]] (32 bits) est **épuisé** : ~4,3 milliards d'adresses, insuffisant pour le monde connecté. Le [[Adressage privé & NAT|NAT]] a repoussé le problème, pas résolu. <mark style="background: #ADCCFFA6;">IPv6</mark> le règle à la racine avec des adresses sur **128 bits**.

> 128 bits = **3,4 × 10³⁸** adresses : assez pour que **chaque appareil** ait une adresse publique unique — le NAT redevient inutile.

## Le format d'une adresse IPv6

8 groupes de 4 chiffres **hexadécimaux**, séparés par des `:` :

```
2001:0db8:0000:0000:0000:ff00:0042:8329
```

Deux règles de **simplification** :

| Règle | Avant | Après |
|---|---|---|
| Retirer les zéros de tête | `0db8` | `db8` |
| Remplacer **une** suite de groupes nuls par `::` | `...0000:0000:0000...` | `::` |

```
2001:0db8:0000:0000:0000:ff00:0042:8329
→ 2001:db8::ff00:42:8329
```

> ⚠️ Le `::` ne peut apparaître **qu'une seule fois** dans une adresse (sinon on ne saurait pas combien de groupes nuls il remplace).

## Ce qui change par rapport à IPv4

| | IPv4 | IPv6 |
|---|---|---|
| Taille | 32 bits | **128 bits** |
| Notation | décimale pointée `192.168.1.1` | hexa `2001:db8::1` |
| Nombre d'adresses | ~4,3 milliards | ~3,4 × 10³⁸ |
| NAT | nécessaire | en principe inutile |
| Préfixe (≈ masque) | CIDR `/24` | CIDR `/64` (typique pour un réseau) |
| Configuration auto | DHCP | **SLAAC** (autoconfiguration) en plus de DHCPv6 |

## Quelques adresses à reconnaître

| Adresse | Équivalent IPv4 | Rôle |
|---|---|---|
| `::1` | `127.0.0.1` | **loopback** (la machine elle-même) |
| `::` | `0.0.0.0` | adresse indéterminée / « toutes » |
| `fe80::/10` | — | **link-local** (auto, valable sur le LAN seulement) |
| `fc00::/7` | plages privées | adresses locales uniques (ULA) |

## En pratique aujourd'hui

- IPv4 et IPv6 **coexistent** (*dual-stack*) : la plupart des machines parlent les deux.
- L'adoption progresse mais IPv4 + NAT reste **omniprésent** → on doit maîtriser les deux.
- Les concepts de fond (couches, routage, ports, DNS) sont **identiques** : seul l'adressage change.

> [!tip] Ce qu'il faut retenir pour l'instant
> Sache **reconnaître** une adresse IPv6, comprendre le `::` et `::1`, et savoir **pourquoi** IPv6 existe (épuisement IPv4). Le subnetting IPv6 et les détails viennent plus tard ; au quotidien tu manipuleras surtout de l'IPv4.

## Points clés

- IPv6 = **128 bits** → résout l'épuisement d'IPv4 (NAT en principe inutile).
- Notation hexa en 8 groupes ; simplifications : zéros de tête retirés, **`::`** pour une suite de groupes nuls (une seule fois).
- `::1` = loopback, `fe80::/10` = link-local, préfixe typique `/64`, autoconfig **SLAAC**.
- IPv4/IPv6 **coexistent** (dual-stack) ; les concepts réseau sous-jacents sont les mêmes.

## Liens

- [[IPv4, masque & sous-réseaux (CIDR)]] · [[Adressage privé & NAT]] · [[Adresse MAC vs adresse IP]]
- [[🌐 Réseaux (MOC)]]
