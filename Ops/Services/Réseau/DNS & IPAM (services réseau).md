---
created: 24.06.2026 | 20:00
tags:
  - services
  - dns
  - ipam
  - reseau
---
# DNS & IPAM (services réseau)

Deux services d'infrastructure réseau essentiels : le **DNS** (résoudre les noms) et l'**IPAM** (gérer les adresses). On les **héberge** pour maîtriser le nommage et l'adressage de son infra.

## Héberger son DNS

Tu connais le [[DNS (résolution de noms)|DNS]] (nom → IP). Côté **service**, on peut faire tourner son propre serveur DNS pour : un **DNS interne** (nommer ses machines/services privés), un **resolver** local (cache, performance), ou du **filtrage** (publicité, domaines malveillants).

| Outil | Usage |
|---|---|
| **BIND9** | le serveur DNS historique, complet (zones faisant autorité) |
| **dnsmasq** | léger : DNS + DHCP pour petits réseaux/homelab |
| **Pi-hole** | DNS filtrant (bloque pubs/trackers à l'échelle du réseau) |
| **Technitium / CoreDNS** | modernes ; **CoreDNS** = le DNS interne de [[Services (réseau)|Kubernetes]] |

> [!tip] Le DNS interne = « communiquer par nom » à l'échelle de l'infra
> C'est exactement ce que font [[Le réseau Docker|Docker]] et [[Services (réseau)|Kubernetes]] en interne (joindre un service par son nom). Un DNS interne (BIND/dnsmasq) étend ce principe à tout ton réseau : `db.interne.lan` au lieu d'une IP. Plus lisible, et l'IP peut changer sans rien casser.

### Notions DNS côté serveur

- **Zone** : un domaine que le serveur gère (`interne.lan`).
- **Enregistrements** : [[DNS (résolution de noms)|A, CNAME, MX…]] définis dans la zone.
- **Autoritaire** (répond pour ses zones) vs **resolver/cache** (interroge les autres et met en cache).
- **Split-horizon** : répondre différemment en interne et en externe (même nom, IP privée dedans / publique dehors).

## IPAM — gérer le plan d'adressage

L'<mark style="background: #ADCCFFA6;">IPAM</mark> (*IP Address Management*) consiste à **suivre et organiser** les [[IPv4, masque & sous-réseaux (CIDR)|adresses IP]] et [[IPv4, masque & sous-réseaux (CIDR)|sous-réseaux]] de son infra : qui a quelle IP, quels [[IPv4, masque & sous-réseaux (CIDR)|sous-réseaux/VLAN]] existent, quelles plages sont libres.

> Sur un petit réseau, un tableur suffit. Mais dès que ça grandit (dizaines de sous-réseaux, [[La commutation (switch, niveau 2)|VLAN]], plusieurs sites), on a besoin d'un outil pour éviter les **conflits d'adresses** et garder une vue claire.

| Outil | Note |
|---|---|
| **NetBox** | la référence : IPAM **+** inventaire/documentation réseau (DCIM), API |
| **phpIPAM** | IPAM simple et efficace |

> **NetBox** sert souvent de **source de vérité** du réseau : on y documente sous-réseaux, VLAN, équipements, et on l'utilise comme base pour automatiser ([[🛠️ Ops (MOC)|Infra as Code]] peut lire NetBox pour générer la config).

## DHCP : l'attribution automatique

Rappel : le [[DHCP (attribution d'adresses)|DHCP]] **distribue** les adresses automatiquement. Côté service, on héberge un serveur DHCP (souvent **dnsmasq** ou ISC Kea) pour son réseau — couplé au DNS interne pour que chaque machine soit à la fois adressée **et** nommée.

```
DHCP attribue l'IP  +  DNS interne nomme la machine
→ une machine qui rejoint le réseau est joignable par son NOM, automatiquement
```

## Points clés

- **DNS auto-hébergé** : DNS **interne** (nommer ses services privés), resolver/cache, ou **filtrage** (Pi-hole). Outils : BIND9, dnsmasq, CoreDNS (K8s).
- Notions serveur : **zone**, enregistrements, autoritaire vs resolver, split-horizon.
- **IPAM** = suivre IP/sous-réseaux pour éviter les **conflits** et documenter (NetBox = source de vérité réseau).
- **DHCP** (dnsmasq/Kea) + DNS interne → machines adressées **et** nommées automatiquement.

## Liens

- [[DNS (résolution de noms)]] · [[DHCP (attribution d'adresses)]] · [[IPv4, masque & sous-réseaux (CIDR)]]
- [[Le réseau Docker]] · [[Services (réseau)]] · [[La commutation (switch, niveau 2)]]
- [[🧩 Services (MOC)]]
