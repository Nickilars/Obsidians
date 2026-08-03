---
created: 24.06.2026 | 21:00
tags:
  - cloud
  - reseau
  - vpc
---
# Le réseau cloud (VPC)

## Ton réseau privé dans le cloud

Un <mark style="background: #ADCCFFA6;">VPC</mark> (*Virtual Private Cloud*) est un **réseau virtuel isolé** que tu définis dans le cloud : tes [[Le compute (VM, conteneurs, serverless)|instances]] y vivent, avec **ton** plan d'[[IPv4, masque & sous-réseaux (CIDR)|adressage]], **tes** sous-réseaux et **tes** règles de filtrage. C'est l'application des concepts [[🌐 Réseaux (MOC)|réseau]] (sous-réseaux, routage, pare-feu) à l'échelle cloud.

> Le VPC te donne l'**isolation** : tes ressources ne sont pas mélangées à celles des autres clients, et tu contrôles qui parle à quoi.

## Les briques d'un VPC

| Brique | Rôle (rappel réseau) |
|---|---|
| **VPC** | le réseau virtuel global (un [[IPv4, masque & sous-réseaux (CIDR)|CIDR]], ex. `10.0.0.0/16`) |
| **Sous-réseaux** | découpage par zone, **public** (exposé) ou **privé** ([[IPv4, masque & sous-réseaux (CIDR)|subnetting]]) |
| **Security groups** | **[[Pare-feu (firewall & UFW)|pare-feu]]** par instance (autoriser des ports/sources) |
| **Table de routage** | où vont les paquets ([[Le routage (routeur, niveau 3)|routage]]) |
| **Internet/NAT Gateway** | sortie vers Internet ([[Adressage privé & NAT|NAT]] pour les sous-réseaux privés) |
| **Load balancer** | répartir le trafic ([[Reverse proxy & load balancer|LB]]) |

## Le pattern public/privé (architecture de base)

```
Internet ─► [LB / public subnet] ─► [instances en sous-réseau PRIVÉ] ─► [base de données, privée]
            (seul l'indispensable        (pas d'IP publique,              (jamais exposée)
             est exposé)                  sortie via NAT)
```

> [!tip] Le réflexe : exposer le minimum
> Bonne architecture : les serveurs **front** dans un sous-réseau **public** (derrière un [[Reverse proxy & load balancer|load balancer]]), les **applis** et surtout les **[[Bases relationnelles (PostgreSQL, MySQL, SQLite)|bases de données]]** dans des sous-réseaux **privés** (pas d'IP publique, joignables seulement depuis l'intérieur). C'est la [[Sécuriser un réseau (segmentation & bonnes pratiques)|segmentation]] + [[Les principes de la sécurité|moindre privilège]] appliqués au cloud.

## Security groups = pare-feu cloud

Les **security groups** filtrent le trafic au niveau de chaque ressource (équivalent [[Pare-feu (firewall & UFW)|UFW]], en mode `default deny`) :

```
Security group "web"  : autoriser 443 depuis 0.0.0.0/0 (Internet)
Security group "db"   : autoriser 5432 UNIQUEMENT depuis le security group "web"
```

> Puissant : on autorise par **groupe** plutôt que par IP (« la base accepte le port 5432 *depuis les serveurs web* »). Tout le reste est bloqué par défaut.

## Connecter & exposer

| Besoin | Service |
|---|---|
| Exposer un service au public | **Load balancer** + sous-réseau public |
| Sortie Internet d'un sous-réseau privé | **NAT Gateway** |
| Relier le VPC à ton réseau on-premise | **VPN** / interconnexion dédiée (cloud hybride) |
| Accès privé à un service du cloud (sans Internet) | **endpoint privé** |

## Le coût caché : l'egress

> [!warning] Les données qui SORTENT coûtent cher
> Faire **entrer** des données dans le cloud est souvent gratuit ; les faire **sortir** (egress) — vers Internet, ou même entre régions/zones — est **facturé**, parfois lourdement. C'est un piège [[FinOps (maîtriser les coûts)|FinOps]] majeur : une architecture qui transfère beaucoup de données peut exploser la facture. À penser **dès la conception** du réseau.

## Points clés

- **VPC** = ton réseau **virtuel isolé** dans le cloud (CIDR, sous-réseaux, filtrage) — les concepts réseau à l'échelle cloud.
- Briques : sous-réseaux **public/privé**, **security groups** (pare-feu), routage, **NAT/Internet Gateway**, LB.
- Pattern : front en **public** (derrière LB), app/**BDD en privé** (pas d'IP publique) → segmentation + moindre privilège.
- **Security groups** : autoriser par **groupe** (ex. db ouvert seulement depuis web), default deny.
- ⚠️ **Egress** (données sortantes) **facturé** → piège de coût à anticiper.

## Liens

- [[Le compute (VM, conteneurs, serverless)]] · [[Le stockage cloud (objet, bloc, fichier)]] · [[FinOps (maîtriser les coûts)]]
- [[IPv4, masque & sous-réseaux (CIDR)]] · [[Pare-feu (firewall & UFW)]] · [[Reverse proxy & load balancer]] · [[Sécuriser un réseau (segmentation & bonnes pratiques)]]
- [[☁️ Cloud (MOC)]]
