---
created: 03.08.2026 | 09:41
tags:
  - linux
  - securite
  - durcissement
  - reseau
  - firewall
  - nftables
---

# nftables

**nftables** est le successeur officiel d'iptables depuis Linux 3.13 (2014) : une seule commande `nft`, une syntaxe unifiée IPv4/IPv6, des sets natifs et une évaluation plus efficace. C'est la couche sur laquelle reposent les frontends décrits dans [[Introduction aux pare-feux Linux (netfilter)]] et [[firewalld & UFW]] ; le [[NAT & redirection de ports]] s'y configure aussi directement.

## Architecture : tables, chaînes, hooks

Trois briques :
1. **Tables** — conteneurs organisés par famille de protocoles (`inet` couvre IPv4 **et** IPv6 en une seule table) ;
2. **Chaînes** — groupes de règles accrochés à des hooks du noyau, avec une politique par défaut ;
3. **Hooks** — points de passage des paquets dans netfilter.

| Hook | Moment | Usage |
|---|---|---|
| `input` | Paquet destiné à la machine | Filtrage entrant |
| `output` | Paquet émis par la machine | Filtrage sortant |
| `forward` | Paquet routé | Passerelle / routeur |
| `prerouting` | Avant la décision de routage | DNAT, port forwarding |
| `postrouting` | Après le routage | SNAT, masquerade |

## nftables vs iptables

| Aspect | iptables | nftables |
|---|---|---|
| Commandes | `iptables` + `ip6tables` séparées | Une seule : `nft` |
| Listes d'adresses | `ipset` externe | Sets natifs intégrés |
| Performance | Évaluation linéaire des règles | Évaluation en temps quasi constant |

## Installation

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install -y nftables
sudo systemctl enable --now nftables

# RHEL / Fedora / Alma / Rocky
sudo dnf install -y nftables
sudo systemctl enable --now nftables
```

## Ruleset serveur type (deny-by-default)

Configuration minimale et sûre dans `/etc/nftables.conf` :

```bash
#!/usr/sbin/nft -f
flush ruleset                     # repartir d'un état propre

table inet filter {
  chain input {
    type filter hook input priority filter; policy drop;   # deny-by-default
    iif "lo" accept                                        # loopback
    ct state established,related accept                    # stateful : retours autorisés
    ct state invalid drop                                  # paquets incohérents
    ip protocol icmp accept                                # ping / diagnostics
    tcp dport { 80, 443 } accept                           # web (set anonyme)
    tcp dport 22 accept                                    # SSH — NE PAS OUBLIER
    limit rate 5/minute log prefix "nft-drop: "            # log sans saturer
    drop
  }
  chain forward {
    type filter hook forward priority filter; policy drop; # pas de routage
  }
  chain output {
    type filter hook output priority filter; policy accept;
  }
}
```

Éléments clés : `flush ruleset` (départ propre), `ct state established,related accept` avant la politique `drop`, journalisation limitée en débit.

## Sets : gérer des listes

```bash
table inet filter {
  set ssh_autorises {
    type ipv4_addr
    elements = { 192.168.1.10, 10.0.0.5 }
  }
  chain input {
    type filter hook input priority filter; policy drop;
    tcp dport 22 ip saddr @ssh_autorises accept   # SSH réservé au set
  }
}
```

```bash
# Ajout dynamique, sans recharger le ruleset
sudo nft add element inet filter ssh_autorises { 203.0.113.7 }
```

## NAT : masquerade et DNAT

```bash
# SNAT dynamique (IP de sortie variable)
table ip nat {
  chain postrouting {
    type nat hook postrouting priority srcnat; policy accept;
    oifname "eth0" masquerade
  }
}

# Redirection de port entrant (DNAT)
table ip nat {
  chain prerouting {
    type nat hook prerouting priority dstnat; policy accept;
    tcp dport 8080 dnat to 192.168.1.20:80
  }
}
```

Le routage noyau doit être activé (voir [[Durcir le noyau (sysctl)]] et [[NAT & redirection de ports]]) :

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system
```

## Commandes opérationnelles

```bash
sudo nft -c -f /etc/nftables.conf     # valider SANS appliquer
sudo nft -f /etc/nftables.conf        # appliquer le fichier
sudo nft list ruleset                 # tout afficher
sudo nft -a list ruleset              # avec handles (pour supprimer)
sudo nft list table inet filter       # une table précise
sudo nft add rule inet filter input tcp dport 8443 accept   # règle à chaud
sudo nft delete rule inet filter input handle 12            # suppression par handle
sudo nft flush ruleset                # TOUT vider — attention !
```

## Persistance au redémarrage

Le chemin du fichier chargé au boot **varie selon la distribution** :

| Distribution | Fichier |
|---|---|
| Debian / Ubuntu | `/etc/nftables.conf` |
| RHEL / Alma / Rocky | `/etc/sysconfig/nftables.conf` |

```bash
# Vérifier ce que le service charge réellement
systemctl cat nftables | grep ExecStart
sudo systemctl enable --now nftables
```

> [!warning] Piège de persistance
> Écrire dans `/etc/nftables.conf` sur RHEL ne sert à rien si le service pointe vers `/etc/sysconfig/nftables.conf`. Vérifiez toujours avec `systemctl cat nftables`. Notez aussi que le service possède un `ExecStop=/sbin/nft flush ruleset` : arrêter le service vide toutes les règles.

## Pièges

> [!warning] Les quatre pièges majeurs
> 1. **Verrouillage SSH** — une politique `drop` sans règle port 22 vous enferme dehors : gardez une console de secours.
> 2. **Cohabitation interdite** — ne mélangez jamais `nft` direct avec UFW ou firewalld : chacun écrit ses propres chaînes.
> 3. **Docker** — `nft flush ruleset` efface les règles de Docker et coupe le réseau des conteneurs ; isolez vos règles dans une table séparée et redémarrez Docker si nécessaire.
> 4. **Oubli du stateful** — sans `ct state established,related accept`, plus aucune réponse ne revient.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Verrouillé hors SSH | Pas de règle port 22 | Console de secours, ajouter la règle |
| Aucune réponse ne revient | Pas de `ct state established` | Ajouter la règle stateful |
| Règles perdues au reboot | Non persistées | Bon fichier + `systemctl enable nftables` |
| Conteneurs Docker injoignables | `flush ruleset` a tout vidé | Redémarrer Docker, isoler ses règles |
| Rien dans les logs | Pas de règle `log` | `log prefix "..."` avant le `drop` |

## Bonnes pratiques

- **Versionner** `/etc/nftables.conf` dans Git et le déployer par Ansible/IaC.
- Sur serveur minimaliste, préférer `nft` direct aux frontends (zéro dépendance).
- Utiliser des **sets** `{ 80, 443 }` plutôt que des règles individuelles.
- Toujours valider avec `nft -c -f` avant d'appliquer.
- Stateful obligatoire avant toute politique `drop`.

## Points clés

- **Une seule commande `nft`**, famille `inet` = IPv4 + IPv6 en une table.
- **Structure** : table → chaîne (hook + priorité + politique) → règles.
- **Squelette serveur** : `policy drop` en input, loopback, `ct state established,related accept`, SSH, puis `log` + `drop`.
- **`nft -c -f fichier`** valide sans appliquer — réflexe avant tout déploiement.
- **Persistance** : fichier différent selon la distro ; vérifier avec `systemctl cat nftables`.
- **Sets natifs** : listes d'IP/ports modifiables à chaud sans recharger.
- **Jamais avec UFW/firewalld en même temps**, et prudence avec Docker (`flush ruleset`).

## Liens

- [[Introduction aux pare-feux Linux (netfilter)]] — concepts et architecture
- [[firewalld & UFW]] — les frontends au-dessus de nftables
- [[NAT & redirection de ports]] — masquerade et DNAT en pratique
- [[Durcir le noyau (sysctl)]] — `ip_forward` et pile réseau
- [[Pare-feu (firewall & UFW)]] · [[Durcir SSH]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [nftables — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/securiser/reseaux/nftables/)
