---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - cheatsheet
---
# 📋 Réseaux — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🌐 Réseaux (MOC)]].

## Modèles & couches → [[Les modèles en couches (OSI & TCP-IP)]]

```
OSI : 7 Application · 6 Présentation · 5 Session · 4 Transport · 3 Réseau · 2 Liaison · 1 Physique
clés : L2 MAC (switch) · L3 IP (routeur) · L4 TCP/UDP (ports) · L7 HTTP/DNS
PDU : données → segment(4) → paquet(3) → trame(2) → bits(1)
```

## Adressage → [[IPv4, masque & sous-réseaux (CIDR)]] · [[Adressage privé & NAT]]

```
IPv4 = 32 bits (4 octets) · masque sépare réseau/hôte · CIDR /24 = 255.255.255.0
hôtes utilisables = 2^(bits hôte) − 2  (réseau .0 + broadcast .255 réservés)
privées : 10.0.0.0/8 · 172.16.0.0/12 (Docker) · 192.168.0.0/16 (maison)
NAT/PAT : privé ↔ public · port forwarding pour exposer (= -p Docker)
MAC (L2, physique, ARP) ≠ IP (L3, logique, routée) · IPv6 = 128 bits, ::1 loopback
```

## Protocoles & ports → [[TCP, UDP & les ports]] · [[DNS (résolution de noms)]]

```
TCP = fiable, ordonné, handshake SYN/SYN-ACK/ACK  (web, SSH, BDD)
UDP = rapide, sans garantie                        (DNS, streaming, VoIP)
ports connus : 22 SSH · 53 DNS · 80 HTTP · 443 HTTPS · 3306 MySQL · 5432 PostgreSQL
DNS : nom→IP (UDP/53) · records A/AAAA/CNAME/MX/NS/TXT/PTR · cache+TTL
DHCP : config auto (IP+masque+passerelle+DNS) · DORA (Discover/Offer/Request/Ack)
HTTP(S) : sur TCP 80/443 · HTTPS = HTTP+TLS (cert signé par CA) · HTTP/3 sur QUIC(UDP)
IP : best-effort, TTL-- par routeur · ARP : IP→MAC (LAN) · ICMP : ping/traceroute
```

## Commutation & routage → [[La commutation (switch, niveau 2)]] · [[Le routage (routeur, niveau 3)]]

```
SWITCH (L2) : relie le LAN, table MAC, VLAN = réseaux logiques isolés
ROUTEUR (L3): relie des réseaux, passerelle par défaut (souvent .1)
table de routage : règle la + spécifique gagne · 0.0.0.0/0 = défaut
de saut en saut : IP FIXE, MAC CHANGE, TTL--  · BGP = routage d'Internet
```

## Outils → [[Tester la connectivité (ping, traceroute)]] · [[Inspecter sa configuration (ip, ss)]] · [[DNS & HTTP en ligne de commande (dig, curl)]] · [[Capture & scan (tcpdump, Wireshark, nmap)]]

```bash
ping -c4 host        traceroute host     mtr host         # connectivité / chemin
ip addr   ip route   ip link   ip neigh                   # ma config (IP/passerelle/MAC)
ss -tulnp                                                  # ports en écoute + processus
dig nom +short    dig nom MX    dig -x IP   nslookup nom   # DNS
curl -I URL    curl -L -v URL    curl -X POST -H .. -d .. URL   # HTTP/API
tcpdump -i eth0 port 443 -w cap.pcap                       # capture (→ Wireshark)
nmap -sV 192.168.1.0/24                                    # scan hôtes/ports (⚠️ autorisé only)
```

```
Diagnostic en couches : ip addr → ping passerelle → ping 1.1.1.1 → dig nom → curl URL
ping IP ✅ mais ping nom ❌ = DNS
```

## Sécurité → [[Pare-feu (firewall & UFW)]] · [[Sécuriser un réseau (segmentation & bonnes pratiques)]]

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp            # ⚠️ SSH AVANT enable !
sudo ufw allow 443/tcp
sudo ufw enable ; sudo ufw status verbose
sudo ufw allow from 192.168.1.0/24 to any port 5432    # restreindre à un réseau
```
```
menaces : ARP/DHCP/DNS spoofing · MITM · sniffing · DoS · scan
parades : default deny · segmentation (VLAN/DMZ) · chiffrer (TLS/VPN/SSH) · MFA · IDS/IPS
⚠️ Docker publie ses ports PAR-DESSUS UFW
```
