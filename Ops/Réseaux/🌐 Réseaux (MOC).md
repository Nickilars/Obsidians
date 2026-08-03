---
created: 23.06.2026 | 17:15
tags:
  - reseaux
  - moc
  - index
---
# 🌐 Réseaux — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [Réseaux — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/reseaux/).
> Section construite par **sous-thèmes** successifs (A → F). On part des concepts jusqu'aux outils et à la sécurité.

## ✅ A. Fondamentaux — *comprendre comment un réseau fonctionne*

1. [[Qu'est-ce qu'un réseau]] — hôtes, LAN/WAN, topologies, débit & latence
2. [[Les modèles en couches (OSI & TCP-IP)]] — les 7 couches OSI, le modèle TCP/IP
3. [[L'encapsulation des données]] — comment une donnée voyage (trame, paquet, segment)

## ✅ B. Adressage — *identifier les machines*

4. [[Adresse MAC vs adresse IP]] — physique (L2) vs logique (L3), ARP
5. [[IPv4, masque & sous-réseaux (CIDR)]] — 32 bits, masque, CIDR, subnetting
6. [[Adressage privé & NAT]] — plages privées, IP publique, NAT/PAT
7. [[IPv6 (aperçu)]] — 128 bits, notation, `::`, dual-stack

## ✅ C. Protocoles essentiels — *les langages du réseau*

8. [[IP, ARP & ICMP (couche réseau)]] — acheminement, TTL, IP→MAC, ping/traceroute
9. [[TCP, UDP & les ports]] — fiable vs rapide, handshake, ports & sockets
10. [[DNS (résolution de noms)]] — nom ↔ IP, hiérarchie, records, cache
11. [[DHCP (attribution d'adresses)]] — config auto, processus DORA, bail
12. [[HTTP & HTTPS (le web)]] — requête/réponse, HTTP/2-3, TLS & certificats

## ✅ D. Commutation & routage — *acheminer les données*

13. [[La commutation (switch, niveau 2)]] — switch, table MAC, VLAN
14. [[Le routage (routeur, niveau 3)]] — routeur, passerelle, table de routage
15. [[Le trajet d'un paquet (synthèse)]] — tout s'enchaîne, de bout en bout

## ✅ E. Outils réseau — *diagnostiquer & analyser*

16. [[Tester la connectivité (ping, traceroute)]] — joignabilité, latence, chemin
17. [[Inspecter sa configuration (ip, ss)]] — IP, passerelle, ports en écoute
18. [[DNS & HTTP en ligne de commande (dig, curl)]] — interroger DNS & API
19. [[Capture & scan (tcpdump, Wireshark, nmap)]] — capture de trafic, scan de ports

## ✅ F. Sécurité réseau — *protéger*

20. [[Pare-feu (firewall & UFW)]] — filtrage, default deny, UFW
21. [[Sécuriser un réseau (segmentation & bonnes pratiques)]] — menaces, segmentation, chiffrement

## 📋 Mémo

- [[📋 Réseaux - Cheat Sheet]] — couches, adressage, protocoles, outils, sécurité

## 🔗 Déjà dans le vault

- [[Le réseau Docker]] — réseaux virtuels de conteneurs (application concrète)
- [[Services (réseau)]] — réseau dans Kubernetes
- [[Comprendre les API REST]] — HTTP au-dessus du réseau
- Voir aussi le module **Network Fundamentals** dans `Security/TryHackMe`

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] · [[🗺️ Carte du savoir]]
