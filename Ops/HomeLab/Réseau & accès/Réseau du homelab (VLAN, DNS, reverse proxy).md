---
created: 25.06.2026 | 10:30
tags:
  - homelab
  - reseau
  - vlan
  - dns
---
# Réseau du homelab (VLAN, DNS, reverse proxy)

Le réseau est ce qui transforme un tas de [[La stack logicielle (Proxmox, Docker, k3s)|services]] en un homelab **utilisable et propre**. On applique ici, en petit, les concepts [[🌐 Réseaux (MOC)|réseau]] déjà vus.

## Adresses fixes pour les services

Un service doit être joignable à une **adresse stable**. Deux approches (cf. [[DHCP (attribution d'adresses)|DHCP]]) :

| Méthode | Détail |
|---|---|
| **Réservation DHCP** | la box/routeur attribue toujours la **même IP** à une [[Adresse MAC vs adresse IP|MAC]] (recommandé) |
| **IP statique** | configurée en dur sur la machine |

> Sans adresse fixe, l'IP d'un service peut changer au redémarrage → tout casse. Réserver les IP des machines/services importants est un premier réflexe.

## DNS interne : joindre par nom

Plutôt que retenir des IP, on monte un [[DNS & IPAM (services réseau)|DNS interne]] pour joindre les services par **nom** : `nas.lan`, `proxmox.lan`, `grafana.lan`.

| Outil | Bonus |
|---|---|
| **Pi-hole** / **AdGuard Home** | DNS interne **+ blocage de pub/trackers** pour tout le réseau ⭐ |
| **dnsmasq** | DNS + [[DHCP (attribution d'adresses)|DHCP]] léger |

> [!tip] Pi-hole : le service homelab « 2-en-1 »
> Pi-hole est un grand classique : il fait office de **résolveur DNS interne** (nommer tes services) **et** bloque les publicités/trackers à l'échelle du **réseau entier** (tous les appareils en profitent). Souvent l'un des premiers services qu'on installe.

## Segmentation : les VLAN

Si tu héberges des choses sensibles à côté d'objets connectés douteux, **segmente** avec des [[La commutation (switch, niveau 2)|VLAN]] :

```
VLAN 10 "perso"     → tes machines de confiance
VLAN 20 "homelab"   → serveurs/services
VLAN 30 "IoT"       → objets connectés (isolés du reste)
VLAN 40 "invités"   → Wi-Fi invité
```

> [!tip] Isoler l'IoT et les invités
> Les objets connectés (caméras, ampoules…) sont souvent peu sécurisés. Les mettre dans un **VLAN isolé** (qui ne peut pas atteindre tes serveurs) limite les dégâts si l'un est compromis — application directe de la [[Sécuriser un réseau (segmentation & bonnes pratiques)|segmentation]] et du [[Les principes de la sécurité|moindre privilège]]. Nécessite un switch/routeur gérant les VLAN.

## Le reverse proxy : une porte d'entrée unique en HTTPS

Plutôt que retenir `ip:port` pour chaque service, un [[Reverse proxy & load balancer|reverse proxy]] route par **nom de domaine** et gère le **[[HTTP & HTTPS (le web)|HTTPS]]** :

```
https://grafana.mondomaine.fr  ─► [Traefik] ─► conteneur Grafana
https://nextcloud.mondomaine.fr ─►          ─► conteneur Nextcloud
```

> [[Traefik & Caddy (reverse proxy modernes)|Traefik]] est très apprécié en homelab : il **découvre** automatiquement les conteneurs (via labels) et génère les certificats [[HTTP & HTTPS (le web)|Let's Encrypt]] tout seul. Résultat : chaque service en `https://nom.domaine` propre, sans config manuelle de certificat.

## Le schéma réseau type

```
Internet ─► Box/routeur (DHCP, VLAN) ─► Switch
                                          ├─ nœud Proxmox (services)
                                          ├─ NAS
                                          └─ IoT (VLAN isolé)
   DNS interne (Pi-hole) : noms → IP        Reverse proxy (Traefik) : https://nom → service
```

## Points clés

- **Adresse fixe** par service (réservation DHCP ou IP statique) → joignabilité stable.
- **DNS interne** (Pi-hole/dnsmasq) pour joindre par **nom** ; Pi-hole = DNS + **blocage pub** réseau.
- **VLAN** pour segmenter (perso / homelab / **IoT isolé** / invités) → sécurité.
- **Reverse proxy** ([[Traefik & Caddy (reverse proxy modernes)|Traefik]]) = porte d'entrée unique, routage par nom + **HTTPS automatique**.
- Ce sont les concepts [[🌐 Réseaux (MOC)|réseau]] appliqués à petite échelle.

## Liens

- [[DNS & IPAM (services réseau)]] · [[Reverse proxy & load balancer]] · [[Traefik & Caddy (reverse proxy modernes)]]
- [[La commutation (switch, niveau 2)]] · [[Adresse MAC vs adresse IP]] · [[Sécuriser un réseau (segmentation & bonnes pratiques)]]
- [[Accès distant sécurisé (VPN, tunnels)]] · [[🏠 HomeLab (MOC)]]
