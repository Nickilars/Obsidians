---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - outils
  - ip
  - ss
---
# Inspecter sa configuration (ip, ss)

Pour répondre à « quelle est **ma** config réseau ? » et « quelles connexions/ports sont **ouverts** ? ». Outils Linux modernes : `ip` (config) et `ss` (sockets).

## `ip` — la configuration réseau (Linux)

La commande `ip` (du paquet *iproute2*) remplace les anciennes `ifconfig` / `route` / `arp`.

```bash
ip addr            # (= ip a) adresses IP des interfaces  -> "ai-je une IP ?"
ip link            # état des interfaces (up/down, MAC)
ip route           # (= ip r) table de [[Le routage (routeur, niveau 3)|routage]] -> "quelle passerelle ?"
ip neigh           # (= ip n) cache [[IP, ARP & ICMP (couche réseau)|ARP]] (IP ↔ MAC connues)
```

Lecture rapide de `ip addr` :

```
2: eth0: <UP> ...
    inet 192.168.1.10/24 ...      ← mon IP + masque ([[IPv4, masque & sous-réseaux (CIDR)|CIDR]])
    link/ether a4:83:e7:2c:1b:9f  ← ma [[Adresse MAC vs adresse IP|MAC]]
```

`ip route` montre la **passerelle par défaut** :

```
default via 192.168.1.1 dev eth0   ← la route 0.0.0.0/0 vers la box
192.168.1.0/24 dev eth0            ← mon réseau local (livraison directe)
```

| Question | Commande |
|---|---|
| Ai-je une IP (et laquelle) ? | `ip addr` |
| Quelle est ma passerelle ? | `ip route` |
| L'interface est-elle active ? | `ip link` |
| Équivalents Windows | `ipconfig /all`, `route print` |

## `ss` — les sockets et ports ouverts

`ss` (*socket statistics*, remplace `netstat`) liste les **[[TCP, UDP & les ports|connexions et ports]]** : « qu'est-ce qui écoute sur ma machine ? qui est connecté ? »

```bash
ss -tuln           # ports en ÉCOUTE (t=TCP, u=UDP, l=listening, n=numérique)
ss -tunp           # + le PROCESSUS (programme) qui tient le port (root requis)
ss -t state established   # connexions TCP établies
```

```
Netid State    Local Address:Port    Process
tcp   LISTEN   0.0.0.0:22             sshd        ← SSH écoute sur le port 22
tcp   LISTEN   127.0.0.1:5432         postgres    ← Postgres, local seulement
```

> [!tip] L'usage qui sauve : « quel port écoute, tenu par qui ? »
> `ss -tulnp` répond à « pourquoi le port 8080 est déjà pris ? » ou « mon service écoute-t-il bien ? ». Une adresse `0.0.0.0:port` = écoute sur **toutes** les interfaces (exposé) ; `127.0.0.1:port` = **local seulement** (pont avec la [[🌐 Réseaux (MOC)|sécurité]] : exposer le moins possible).

## Modifier (temporairement)

```bash
ip addr add 192.168.1.50/24 dev eth0     # ajouter une IP
ip link set eth0 up                       # activer une interface
ip route add default via 192.168.1.1      # ajouter la route par défaut
```

> Ces changements sont **temporaires** (perdus au redémarrage). La config persistante se fait via le gestionnaire réseau (NetworkManager, netplan, systemd-networkd) — du ressort de l'administration **Systèmes/Linux**.

## Points clés

- **`ip`** (iproute2) : `ip addr` (mon IP+masque), `ip route` (passerelle), `ip link` (interfaces), `ip neigh` (ARP). Remplace `ifconfig`/`route`/`arp`.
- **`ss -tulnp`** : ports en écoute + processus ; remplace `netstat`.
- `0.0.0.0:port` = exposé sur toutes les interfaces ; `127.0.0.1:port` = local uniquement.
- `ip ... add/set` modifie **temporairement** (config persistante = côté Systèmes/Linux).

## Liens

- [[Le routage (routeur, niveau 3)]] · [[TCP, UDP & les ports]] · [[IPv4, masque & sous-réseaux (CIDR)]]
- [[Tester la connectivité (ping, traceroute)]] · [[🌐 Réseaux (MOC)]]
