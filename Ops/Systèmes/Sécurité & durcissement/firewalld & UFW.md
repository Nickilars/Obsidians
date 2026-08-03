---
created: 03.08.2026 | 10:18
tags:
  - linux
  - securite
  - durcissement
  - reseau
  - firewall
  - firewalld
  - ufw
---

# firewalld & UFW

**firewalld** (monde RHEL/Fedora) et **UFW** (monde Debian/Ubuntu) sont les deux frontends de pare-feu hôte au-dessus de [[nftables]] : le premier organise le filtrage en zones dynamiques, le second mise sur une syntaxe minimale. Cette note complète [[Introduction aux pare-feux Linux (netfilter)]] et la note réseau [[Pare-feu (firewall & UFW)]].

> [!warning] Un seul gestionnaire à la fois
> Ne jamais faire tourner UFW et firewalld ensemble, ni ajouter des règles iptables/nft manuelles à côté : conflits silencieux garantis. Sur Debian avec firewalld : `sudo systemctl disable --now ufw`.

## UFW (Debian / Ubuntu)

### Installation et politique par défaut

```bash
sudo apt update && sudo apt install -y ufw
sudo ufw status          # Status: inactive
```

Politique par défaut : entrant refusé, sortant autorisé. UFW n'est **pas** recommandé sur RHEL/Fedora/Rocky (firewalld y est natif).

### SSH avant tout, puis activation

```bash
sudo ufw allow 22/tcp                       # ouverture simple
sudo ufw limit 22/tcp                       # avec anti-brute-force
sudo ufw allow 2222/tcp comment 'SSH admin' # port non standard
sudo ufw show added                         # vérifier AVANT d'activer
sudo ufw enable
sudo ufw status verbose
```

> [!tip] allow vs limit
> `limit` ouvre le port mais bloque une source après **6 connexions en 30 secondes** : à préférer pour SSH exposé à Internet (avec l'authentification par clé, cf. [[Durcir SSH]]). `allow` suffit en réseau interne/VPN.

### Règles courantes

```bash
sudo ufw allow http                          # par nom de service
sudo ufw allow 443/tcp                       # par port
sudo ufw allow 587/tcp comment 'SMTP submission'
sudo ufw allow from 192.168.10.0/24 to any port 3306 proto tcp comment 'MySQL LAN only'
sudo ufw deny from 203.0.113.42 to any port 80 proto tcp   # blocage d'une IP
sudo ufw allow in on eth0 to any port 22 proto tcp         # par interface
```

### Gestion, logs, rollback

```bash
sudo ufw status numbered        # règles numérotées
sudo ufw delete 3               # suppression par numéro
sudo ufw delete allow 80/tcp    # suppression par spécification
sudo ufw logging medium         # off|low|medium|high|full
sudo tail -f /var/log/ufw.log   # entrées [UFW BLOCK]
sudo ufw app list               # profils applicatifs (/etc/ufw/applications.d/)
sudo ufw disable                # désactivation
sudo ufw reset                  # remise à zéro totale (règles effacées)
```

- IPv6 est géré automatiquement (règles dupliquées en `(v6)`).
- Règles persistées dans `/etc/ufw/user.rules` et `user6.rules` ; `systemctl enable ufw` pour le boot.
- Les règles UFW n'apparaissent pas lisiblement dans `iptables -L` : rester sur `ufw status`.

## firewalld (RHEL / Fedora / Alma / Rocky / openSUSE)

### Installation

```bash
sudo dnf install -y firewalld           # (zypper sur openSUSE, apt sur Debian)
sudo systemctl enable --now firewalld
sudo firewall-cmd --state
```

### Zones

Chaque interface est rattachée à une **zone** qui porte ses règles — idéal pour une machine multi-interfaces (Wi-Fi public en `public`, LAN bureau en `work`...).

| Zone | Usage |
|---|---|
| `drop` | Tout jeté sans réponse (le plus strict) |
| `block` | Rejet explicite ICMP |
| `public` | Internet / Wi-Fi public (SSH autorisé par défaut) |
| `external` | Sortie Internet avec masquerade (NAT) |
| `work` / `home` / `internal` | LAN plus ou moins de confiance |
| `trusted` | Aucun filtrage |

```bash
sudo firewall-cmd --get-zones
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --get-active-zones            # à connaître AVANT toute modif
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --set-default-zone=public
sudo firewall-cmd --zone=internal --change-interface=eth1 --permanent && sudo firewall-cmd --reload
# Zone personnalisée pour l'administration
sudo firewall-cmd --new-zone=administration --permanent && sudo firewall-cmd --reload
sudo firewall-cmd --zone=administration --add-source=10.10.10.0/24 --permanent
sudo firewall-cmd --zone=administration --add-service=ssh --permanent
sudo firewall-cmd --reload
```

### Runtime vs permanent — LE piège

firewalld maintient deux configurations : **runtime** (appliquée maintenant, perdue au reload/reboot) et **permanent** (sauvée dans `/etc/firewalld/`, appliquée après `--reload`).

> [!warning] Les deux oublis symétriques
> - Sans `--permanent` : la règle disparaît au prochain reload ou reboot.
> - Avec `--permanent` mais sans `firewall-cmd --reload` : la règle est sauvée mais **pas appliquée**.
>
> Workflow sain : tester en runtime, puis rejouer la commande avec `--permanent` + `--reload`. Ou `--runtime-to-permanent` — mais celui-ci sérialise **toutes** les zones, qui cessent alors de suivre les définitions de la distribution.

### Services et ports

```bash
sudo firewall-cmd --get-services | tr ' ' '\n'          # services disponibles
sudo firewall-cmd --zone=public --add-service=https     # test runtime
sudo firewall-cmd --zone=public --add-service=https --permanent && sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --remove-service=https --permanent && sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent && sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-services
sudo firewall-cmd --zone=public --list-ports
```

Préférer les **services** (définis en XML dans `/usr/lib/firewalld/services/`) aux ports bruts ; créer un service custom dans `/etc/firewalld/services/<nom>.xml` pour une appli sur port exotique.

> [!info] `/etc/firewalld/` est vide par défaut
> Sur une machine fraîche, `zones/`, `services/`, `policies/` sont vides : les définitions effectives viennent de `/usr/lib/firewalld/`. Sauvegarder `/etc/firewalld/` ne capture donc rien — seul `firewall-cmd --list-all-zones` fait foi.

### Rich rules

```bash
# HTTP seulement depuis le LAN
sudo firewall-cmd --zone=public --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" service name="http" accept' --permanent
# Bloquer une IP
sudo firewall-cmd --zone=public --add-rich-rule='rule family="ipv4" source address="203.0.113.42" reject' --permanent
# Rate-limit SSH : 6 connexions/minute
sudo firewall-cmd --zone=public --add-rich-rule='rule service name="ssh" accept limit value="6/m"' --permanent
sudo firewall-cmd --zone=public --list-rich-rules
```

> [!tip] Suppression de rich rule
> `--remove-rich-rule` exige la chaîne **exactement identique** (espaces, ordre des attributs). Copiez-la depuis `--list-rich-rules`.

### Journalisation, panic mode, dépannage

```bash
sudo firewall-cmd --set-log-denied=unicast    # off|all|unicast|broadcast|multicast
sudo journalctl -u firewalld --since "10 min ago"
sudo dmesg --follow | grep -i reject
sudo firewall-cmd --panic-on     # bloque TOUT (SSH compris !) — incident only
sudo firewall-cmd --panic-off
```

| Symptôme | Cause probable | Action |
|---|---|---|
| SSH coupé après reload | Service ssh retiré / mauvaise zone | Console : `--add-service=ssh --permanent` sur la zone active |
| Règle visible mais inactive | `--permanent` sans reload | `firewall-cmd --reload` |
| Règle disparue au reboot | Runtime uniquement | Rejouer avec `--permanent` |
| Port ouvert, service inaccessible | Écoute sur 127.0.0.1 ou mauvaise zone | `ss -tulpn` + `--get-active-zones` |
| Blocages sans trace | log-denied désactivé | `--set-log-denied=unicast` |

## Points clés

- **UFW = Debian/Ubuntu, firewalld = RHEL/Fedora** — suivre le choix natif, jamais les deux ensemble.
- **SSH d'abord** : autoriser (ou `limit`) le port SSH avant `ufw enable`, et connaître la zone active avant toute modif firewalld.
- **`ufw limit 22/tcp`** = anti-brute-force intégré (6 connexions/30 s).
- **firewalld : runtime ≠ permanent** — `--permanent` + `--reload`, sinon règle perdue ou non appliquée.
- **Zones firewalld** : règles par interface/source, exclusivité de firewalld par rapport à UFW/nft.
- **Préférer services nommés et règles scopées** (`from <réseau>`) aux ports bruts ouverts à tous.
- **Journaliser pendant la mise au point** (`ufw logging medium`, `--set-log-denied=unicast`), puis réduire.
- **Toujours un accès console de secours** et tester la persistance après reboot.

## Liens

- [[Introduction aux pare-feux Linux (netfilter)]] — les concepts sous-jacents
- [[nftables]] — le moteur sous les deux frontends
- [[NAT & redirection de ports]] — masquerade et forwarding
- [[Pare-feu (firewall & UFW)]] — note réseau existante
- [[Durcir SSH]] · [[Durcir le noyau (sysctl)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Sources : [firewalld](https://blog.stephane-robert.info/docs/securiser/reseaux/firewalld/) · [UFW](https://blog.stephane-robert.info/docs/securiser/reseaux/ufw/) — blog.stephane-robert.info
