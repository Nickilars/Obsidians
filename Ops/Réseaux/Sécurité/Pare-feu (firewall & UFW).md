---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - securite
  - firewall
  - ufw
---
# Pare-feu (firewall & UFW)

## À quoi sert un pare-feu

Un <mark style="background: #ADCCFFA6;">pare-feu</mark> (*firewall*) filtre le trafic réseau selon des **règles** : il décide quels paquets passent et lesquels sont bloqués, en fonction de l'[[IPv4, masque & sous-réseaux (CIDR)|IP]], du [[TCP, UDP & les ports|port]] et du protocole. C'est la première barrière de protection d'une machine ou d'un réseau.

> Principe directeur (issu de la [[🌐 Réseaux (MOC)|sécurité]]) : **tout interdire par défaut, n'ouvrir que le nécessaire** (*default deny*). On n'autorise que les ports des services réellement exposés (ex. 22, 443).

## Filtrage avec/sans état

| Type | Décide selon | |
|---|---|---|
| **Sans état** (stateless) | chaque paquet isolément | rapide, basique |
| **Avec état** (stateful) ⭐ | le **contexte** de la connexion (suit le [[TCP, UDP & les ports|handshake]]) | autorise automatiquement les réponses aux connexions sortantes |

> Un pare-feu **stateful** sait qu'un paquet entrant est la **réponse** à une requête que tu as initiée → il l'autorise sans règle explicite. C'est le comportement standard aujourd'hui.

## La pile Linux : netfilter → iptables/nftables → UFW

Sous Linux, le filtrage est dans le noyau (**netfilter**). On le configure via des outils, du plus bas au plus simple :

| Niveau | Outil | Public |
|---|---|---|
| Bas niveau | **iptables** (ancien), **nftables** (moderne) | syntaxe puissante mais verbeuse |
| **Surcouche simple** | **UFW** (*Uncomplicated Firewall*) | la voie facile sur Ubuntu/Debian |

## UFW — l'essentiel

UFW rend la gestion du pare-feu **lisible**. Le réflexe de mise en place sécurisée :

```bash
sudo ufw default deny incoming     # tout bloquer en entrée (default deny)
sudo ufw default allow outgoing    # autoriser les sorties
sudo ufw allow 22/tcp              # autoriser SSH (sinon tu te coupes l'accès !)
sudo ufw allow 443/tcp             # autoriser HTTPS
sudo ufw enable                    # activer le pare-feu
sudo ufw status verbose            # voir les règles actives
```

Autres règles utiles :

```bash
sudo ufw allow from 192.168.1.0/24 to any port 5432   # Postgres : seulement depuis le LAN
sudo ufw deny 23                                       # bloquer un port (Telnet)
sudo ufw delete allow 80/tcp                           # retirer une règle
sudo ufw limit 22/tcp                                  # limiter (anti brute-force SSH)
```

> [!danger] Toujours autoriser SSH AVANT d'activer
> Sur un serveur distant, `ufw enable` avec un `default deny incoming` **sans** avoir autorisé le port 22 te **coupe ta propre connexion SSH**. Réflexe : `ufw allow 22/tcp` **d'abord**, puis `enable`.

## Lien avec les conteneurs

> [!warning] Docker contourne UFW
> Le démon [[Le réseau Docker|Docker]] manipule directement netfilter et **publie les ports (`-p`) en passant par-dessus les règles UFW**. Un port publié peut donc être exposé **malgré** UFW. Sur un serveur, en tenir compte (limiter le bind à `127.0.0.1`, configurer le réseau Docker, ou des règles dédiées).

## Pare-feu d'hôte vs de réseau

- **D'hôte** : sur la machine (UFW, Windows Firewall) — protège **une** machine.
- **De réseau** : un équipement/box en bordure (la box, un pare-feu d'entreprise) — protège **tout** le réseau. Le [[Adressage privé & NAT|NAT]] joue déjà un rôle de barrière naturelle.

## Points clés

- Pare-feu = filtre le trafic par **IP/port/protocole** ; principe **default deny** (tout fermer, ouvrir le minimum).
- **Stateful** (suit les connexions) > stateless → autorise automatiquement les réponses.
- Linux : **netfilter** (noyau) ⇐ **nftables/iptables** ⇐ **UFW** (surcouche simple).
- UFW : `default deny incoming` + `allow 22/tcp` + `allow 443/tcp` + `enable` (⚠️ SSH **avant** enable).
- ⚠️ **Docker publie ses ports par-dessus UFW** ; pare-feu d'**hôte** vs de **réseau**.

## Liens

- [[TCP, UDP & les ports]] · [[Adressage privé & NAT]] · [[Le réseau Docker]]
- [[Sécuriser un réseau (segmentation & bonnes pratiques)]] · [[🌐 Réseaux (MOC)]]
