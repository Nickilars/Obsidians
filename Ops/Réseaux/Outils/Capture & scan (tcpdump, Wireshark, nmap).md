---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - outils
  - tcpdump
  - wireshark
  - nmap
---
# Capture & scan (tcpdump, Wireshark, nmap)

Les outils d'**analyse approfondie** : observer le trafic réel (tcpdump/Wireshark) et découvrir ce qui tourne sur le réseau (nmap). Très utilisés aussi en [[🌐 Réseaux (MOC)|sécurité]] (cf. `Security/TryHackMe`).

## tcpdump — capturer le trafic en CLI

`tcpdump` capture les [[L'encapsulation des données|paquets]] qui passent sur une interface. Idéal sur un serveur (sans interface graphique).

```bash
tcpdump -i eth0                       # capturer sur eth0
tcpdump -i eth0 port 443              # filtrer un port
tcpdump -i eth0 host 203.0.113.5      # filtrer un hôte
tcpdump -i eth0 'tcp and port 80' -n  # -n : ne pas résoudre les noms (plus rapide)
tcpdump -i eth0 -w capture.pcap       # ENREGISTRER dans un fichier (à ouvrir dans Wireshark)
```

> Tu **vois** alors l'[[L'encapsulation des données|encapsulation]] en direct : trame Ethernet › paquet IP › segment TCP › données. Les **filtres** (BPF) sont essentiels : sans eux, le flot est illisible.

## Wireshark — l'analyse graphique

**Wireshark** est l'analyseur de paquets de référence, en **interface graphique** : il décode chaque couche, suit une conversation TCP, colore les anomalies. On l'utilise pour lire un `.pcap` (capturé par tcpdump) ou capturer en direct.

| Fonction clé | Usage |
|---|---|
| **Filtres d'affichage** | `http`, `tcp.port == 443`, `ip.addr == 203.0.113.5` |
| **Follow TCP stream** | reconstituer un échange complet |
| **Décodage par couche** | voir Ethernet/IP/TCP/HTTP dépliés |

> [!warning] Tu ne verras que ce qui passe par toi
> Un [[La commutation (switch, niveau 2)|switch]] n'envoie à ta machine que **son** trafic. Pour capturer celui des autres, il faut un *port mirroring* sur le switch (ou être sur le chemin). Et le trafic [[HTTP & HTTPS (le web)|HTTPS]] est **chiffré** : tu vois les paquets, pas leur contenu. (D'où l'intérêt sécurité du chiffrement.)

## nmap — découverte & scan de ports

`nmap` explore un réseau : quels hôtes sont **actifs**, quels [[TCP, UDP & les ports|ports]] sont **ouverts**, quels services tournent. Outil pivot de l'audit réseau et du pentest.

```bash
nmap 192.168.1.0/24            # quels hôtes sont vivants sur le réseau (host discovery)
nmap 192.168.1.10              # ports ouverts d'un hôte
nmap -sV 192.168.1.10          # + version des services (sshd 9.x, nginx 1.27…)
nmap -p 22,80,443 192.168.1.10 # ports précis
nmap -sn 192.168.1.0/24        # ping scan seul (juste qui est en ligne)
```

> `nmap` s'appuie sur le [[TCP, UDP & les ports|handshake TCP]] : selon la réponse (SYN-ACK, RST, rien), il déduit *ouvert*/*fermé*/*filtré*.

> [!danger] N'analyse/ne scanne que ce qui t'appartient
> Capturer le trafic d'autrui ou scanner des réseaux/hôtes sans autorisation est **illégal** dans la plupart des contextes. Réserve ces outils à **tes** machines, un **lab** (cf. `Security/TryHackMe`), ou un mandat explicite (pentest autorisé).

## Quel outil pour quoi

| Outil | Pour |
|---|---|
| **tcpdump** | capturer du trafic en CLI (serveur), produire un `.pcap` |
| **Wireshark** | analyser finement (GUI), lire un `.pcap` |
| **nmap** | découvrir hôtes/ports/services (inventaire, audit) |

## Points clés

- **tcpdump** : capture CLI avec **filtres** (port/host), `-w` pour enregistrer un `.pcap`.
- **Wireshark** : analyse **graphique**, décodage par couche, *follow stream* ; lit les `.pcap`.
- On ne capture que le trafic qui **passe par soi** ; **HTTPS reste chiffré**.
- **nmap** : découverte d'hôtes et **scan de ports/services** (basé sur les réponses TCP).
- ⚠️ **Uniquement sur ce qui t'appartient / en lab / sur mandat** — sinon illégal.

## Liens

- [[L'encapsulation des données]] · [[TCP, UDP & les ports]] · [[La commutation (switch, niveau 2)]]
- [[Tester la connectivité (ping, traceroute)]] · [[🌐 Réseaux (MOC)]]
