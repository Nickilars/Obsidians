---
created: 03.08.2026 | 09:12
tags:
  - linux
  - reseau
  - dns
  - diagnostic
---

# Le réseau sous Linux (ip, ss, résolution DNS)

Sous Linux, la connectivité repose sur quatre briques : une interface, une adresse IP, une table de routage et un résolveur DNS. Cette note reprend les fondamentaux côté système, en complément de [[Inspecter sa configuration (ip, ss)]] et [[Tester la connectivité (ping, traceroute)]], pour savoir lire, vérifier et dépanner la configuration réseau d'une machine.

## Les 4 briques fondamentales

| Brique | Rôle | Où la vérifier |
|---|---|---|
| **Interface** | Carte réseau physique ou virtuelle | `ip a`, `ip link` |
| **Adresse IP + masque** | Identité de la machine sur le réseau (CIDR, ex. `/24`) | `ip a` |
| **Table de routage** | Par où sortent les paquets (route par défaut = passerelle) | `ip r` |
| **Résolveur DNS** | Traduction nom → IP | `/etc/resolv.conf`, `dig` |

Si une seule de ces briques manque, un symptôme précis apparaît : pas d'IP = rien ne fonctionne, pas de route par défaut = « Network is unreachable » vers l'extérieur, pas de DNS = les IP répondent mais pas les noms.

## Interfaces : noms et états

- `lo` : boucle locale (loopback, `127.0.0.1`) — toujours présente.
- `eth0`, `eth1` : anciens noms, **instables** (l'ordre peut changer au boot).
- `enp0s3`, `ens33` : noms prédictibles de systemd, basés sur la position PCI.
- `wlan0`, `wlp3s0` : interfaces Wi-Fi.
- `virbr0`, `docker0` : interfaces virtuelles (virtualisation, conteneurs — voir [[Le réseau Docker]]).

Une interface doit être `UP` (lien actif) et porter une adresse `inet` avec `scope global` (routable, contrairement à `scope host`).

> [!warning] Ne jamais coder `eth0` en dur
> Dans un script, ne présumez jamais du nom de l'interface : vérifiez le nom réel avec `ip -br link show`. Et `ifconfig` est déprécié — utilisez `ip` (paquet `iproute2`).

## Commandes essentielles

```bash
ip a                       # interfaces + adresses IP (alias: ip addr show)
ip -br addr show           # version compacte (une ligne par interface)
ip link show               # état des interfaces (UP/DOWN)
sudo ip link set ens33 up  # activer une interface
ip r                       # table de routage : chercher "default via ..."
sudo dhclient ens33        # relancer le client DHCP sur une interface
hostname                   # nom de la machine
cat /etc/resolv.conf       # serveurs DNS configurés (nameserver <IP>)
dig +short debian.org      # tester la résolution DNS
ss -tulpn                  # ports en écoute (TCP/UDP, numéros, processus)
ping -c 3 192.168.1.1      # tester la passerelle
```

## Lire une sortie `ip addr`

```bash
# 2: ens33: <BROADCAST,MULTICAST,UP> mtu 1500
#    inet 192.168.1.10/24 brd 192.168.1.255 scope global ens33
```

Lecture : l'interface `ens33` est active (`UP`) et porte l'adresse `192.168.1.10` sur un réseau `/24` (cf. [[IPv4, masque & sous-réseaux (CIDR)]]). Une interface sans ligne `inet` signifie un DHCP en échec ou un câble débranché.

## Diagnostic progressif de connectivité

La méthode : tester du plus proche au plus lointain pour isoler la couche fautive.

```bash
ping 127.0.0.1        # 1. boucle locale : si KO, le problème est LOCAL
ping 192.168.1.1      # 2. passerelle : teste le réseau local
ping -c 4 8.8.8.8     # 3. IP publique directe : teste le routage Internet
ping google.com       # 4. nom de domaine : teste le DNS
```

> [!tip] Toujours commencer par `ping 127.0.0.1`
> Si la boucle locale échoue, le problème est sur votre propre système, pas sur le réseau. Et si l'IP brute (`8.8.8.8`) répond mais pas le nom, le coupable est le DNS — inutile de toucher au câblage.

Compléments (voir [[DNS & HTTP en ligne de commande (dig, curl)]]) :

```bash
dig google.com          # réponse DNS complète (ANSWER SECTION)
dig +short google.com   # uniquement l'IP résolue
curl -I http://localhost   # tester un service HTTP (chercher "200 OK")
ss -tlnp                # -t TCP, -l listening, -n numérique, -p processus
traceroute cible        # tracer le chemin (les "* * *" = ICMP filtré, normal)
```

Installation des outils : `sudo apt install dnsutils traceroute` (Debian/Ubuntu) ou `sudo dnf install bind-utils traceroute` (RHEL/Fedora).

## Statique ou DHCP ?

| Contexte | Choix |
|---|---|
| Serveur en production | **IP statique** obligatoire |
| Machine accédée en SSH depuis l'extérieur | IP fixe |
| Poste utilisateur / portable | DHCP |
| VM de test jetable | DHCP acceptable |

> [!warning] Conflit d'adresses
> Une IP statique doit être **exclue du pool DHCP**, sinon le serveur DHCP peut attribuer la même adresse à une autre machine.

## Qui gère le réseau ? (les 3 outils)

| Outil | Philosophie | Terrain de jeu |
|---|---|---|
| `systemd-networkd` | Léger, déclaratif | Serveurs, conteneurs |
| **Netplan** | Surcouche YAML qui génère la config du backend | Ubuntu |
| **NetworkManager** | Démon + profils nommés (`nmcli`) | RHEL/Fedora/Rocky, postes de travail |

Détails dans [[Configurer le réseau (Netplan, NetworkManager)]].

> [!warning] Un seul gestionnaire par interface
> Faire cohabiter NetworkManager et systemd-networkd sur la même interface produit des configurations qui « reviennent » toutes seules après un reboot. Choisissez-en un.

## Appliquer un changement selon la distribution

| Distribution | Commande |
|---|---|
| Ubuntu (Netplan) | `sudo netplan apply` (ou mieux : `netplan try`) |
| Ubuntu (networkd seul) | `sudo systemctl restart systemd-networkd` |
| RHEL / Rocky / Fedora | `sudo nmcli connection reload && sudo nmcli connection up enp1s0` |
| Debian (ifupdown) | `sudo systemctl restart networking` |

> [!warning] Changement réseau en SSH
> Une erreur d'adresse appliquée à distance coupe la session sans retour possible. Sur Ubuntu, `sudo netplan try` applique temporairement et **revient en arrière après 120 s** sans confirmation. Gardez toujours un accès console de secours. Notez aussi que `systemctl restart networking` n'existe **que** sur Debian avec ifupdown.

## Dépannage rapide

| Symptôme | Cause probable | Solution |
|---|---|---|
| Pas d'IP sur l'interface | Interface DOWN ou DHCP en échec | `sudo ip link set ens33 up`, puis `sudo dhclient ens33` |
| « Network is unreachable » | Route par défaut absente | Vérifier `ip r`, corriger la passerelle |
| « Name or service not known » | DNS en échec | Tester l'IP brute, vérifier `/etc/resolv.conf` |
| `/etc/resolv.conf` vide | Le gestionnaire réseau n'a rien écrit | Ajouter `nameserver 8.8.8.8` (temporaire) et corriger la config |
| `dig` en timeout | Serveur DNS injoignable | Vérifier `/etc/resolv.conf` et le pare-feu |
| `curl` « Failed to connect » | Service à l'arrêt ou pare-feu | `ss -tlnp` côté serveur, cf. [[Pare-feu (firewall & UFW)]] |
| `ip: command not found` | `iproute2` absent | `sudo apt install iproute2` |

## Points clés

- **4 briques** : interface, IP/masque, route par défaut, DNS — chaque panne pointe vers l'une d'elles.
- **`ip a` / `ip r` / `ss -tulpn`** : le trio d'inspection ; `ifconfig` est déprécié.
- **Diagnostic progressif** : loopback → passerelle → IP publique → nom de domaine.
- **IP répond mais pas le nom** = problème DNS, vérifier `/etc/resolv.conf` et `dig`.
- **Serveur = IP statique** (hors pool DHCP) ; poste client = DHCP.
- **Un seul gestionnaire réseau par interface** (networkd OU NetworkManager).
- **Jamais de `netplan apply` brut en SSH** : utiliser `netplan try` et garder une console de secours.

## Liens

- [[Configurer le réseau (Netplan, NetworkManager)]]
- [[Bond & bridge (agrégation de liens)]]
- [[Inspecter sa configuration (ip, ss)]]
- [[Tester la connectivité (ping, traceroute)]]
- [[DNS (résolution de noms)]]
- [[TCP, UDP & les ports]]
- [[Le shell & se connecter (SSH)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Réseau Linux](https://blog.stephane-robert.info/docs/admin-serveurs/linux/reseau/), [Bases réseau](https://blog.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/reseau-services-logs/reseau-linux/), [Tester la connectivité](https://blog.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/reseau-services-logs/test-connectivite/)
