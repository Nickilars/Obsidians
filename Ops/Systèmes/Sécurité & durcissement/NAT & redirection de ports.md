---
created: 03.08.2026 | 10:52
tags:
  - linux
  - securite
  - durcissement
  - reseau
  - nat
  - nftables
---

# NAT & redirection de ports

Le NAT transforme une machine Linux en passerelle : **masquerade (SNAT)** réécrit l'adresse *source* en sortie pour que le LAN sorte derrière l'IP publique, **DNAT** réécrit l'adresse *destination* en entrée pour rediriger un port vers un service interne. Tout se configure avec [[nftables]] sur les hooks `postrouting` et `prerouting` — prérequis conceptuels dans [[Introduction aux pare-feux Linux (netfilter)]].

## Les deux directions du NAT

| Mécanisme | Chaîne/hook | Réécrit | Cas d'usage |
|---|---|---|---|
| **MASQUERADE (SNAT)** | `postrouting` | Adresse source | Machines internes sortant via la passerelle (IP dynamique) |
| **DNAT** | `prerouting` | Adresse destination | Redirection d'un port entrant vers un hôte interne |

## Étape 1 — Activer le routage IP

> [!warning] Prérequis absolu
> Sans `net.ipv4.ip_forward=1`, **aucune** règle NAT ne fonctionne. C'est la première cause de « ça ne marche pas ». Voir aussi [[Durcir le noyau (sysctl)]] — le durcissement met ce paramètre à 0 par défaut : un routeur est l'exception assumée.

```bash
# Immédiat
sudo sysctl -w net.ipv4.ip_forward=1
# Persistant
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-routeur.conf
```

## Étape 2 — Masquerade (sortie du LAN)

```bash
# Table NAT + chaîne postrouting
sudo nft add table ip nat
sudo nft add chain ip nat postrouting '{ type nat hook postrouting priority 100 ; }'
# Le LAN 10.0.0.0/24 sort masqué derrière l'IP de eth0 (WAN)
sudo nft add rule ip nat postrouting ip saddr 10.0.0.0/24 oifname "eth0" masquerade
```

`masquerade` est un SNAT adapté aux IP dynamiques : il prend automatiquement l'adresse courante de l'interface de sortie.

## Étape 3 — DNAT (redirection de port entrant)

```bash
sudo nft add chain ip nat prerouting '{ type nat hook prerouting priority -100 ; }'
# Le port 8080 arrivant sur eth0 est redirigé vers le serveur web interne
sudo nft add rule ip nat prerouting iifname "eth0" tcp dport 8080 dnat to 10.0.0.2:80
```

```bash
# Visualiser la table NAT
sudo nft list table ip nat
```

## Diagnostic avec conntrack

```bash
sudo conntrack -L | grep 10.0.0.2
```

conntrack affiche les **deux tuples** de chaque connexion (original et réécrit) : c'est la preuve que la traduction fonctionne dans les deux sens.

## Persistance

```bash
sudo nft list ruleset | sudo tee /etc/nftables.conf
sudo systemctl enable --now nftables
```

(Chemin différent sur RHEL — voir la section persistance de [[nftables]].)

## Sécurité d'une passerelle NAT

> [!tip] Ne routez que le nécessaire
> - Chaîne `forward` **restrictive** (policy drop + autorisations explicites) plutôt qu'un accept global : faire du NAT ne dispense pas de filtrer ce qui traverse.
> - **Limiter les sources** d'un DNAT quand c'est possible (IP d'administration, réseau partenaire).
> - Le DNAT expose le service interne : celui-ci reste responsable de sa propre sécurité (authentification, mises à jour).
> - **Journaliser les paquets rejetés** en forward pour repérer les tentatives d'intrusion.

## Dépannage

| Problème | Cause | Solution |
|---|---|---|
| L'hôte interne n'atteint pas Internet | Routage désactivé | Vérifier `net.ipv4.ip_forward=1` |
| Masquerade sans effet | Mauvaise interface de sortie | Confirmer avec `ip route show default` |
| Le DNAT ne répond pas | L'hôte interne n'a pas la passerelle en route par défaut | Configurer sa default route vers la passerelle |
| Règles perdues au reboot | Non persistées | `/etc/nftables.conf` + service nftables |

## Points clés

- **Masquerade = SNAT en `postrouting`** (sortie du LAN) ; **DNAT en `prerouting`** (redirection entrante) — priorités typiques `100` / `-100` (`srcnat`/`dstnat`).
- **`net.ipv4.ip_forward=1` obligatoire**, persisté dans `/etc/sysctl.d/`.
- **conntrack** suit chaque traduction : `conntrack -L` montre les tuples original et réécrit.
- **Le retour du DNAT exige** que l'hôte interne ait la passerelle comme route par défaut.
- **Chaîne forward restrictive** : NAT ≠ filtrage, on route uniquement ce qui est autorisé.
- **Persister** le ruleset (`nft list ruleset > /etc/nftables.conf` + service), sinon tout disparaît au reboot.

## Liens

- [[nftables]] — syntaxe, tables, persistance
- [[Introduction aux pare-feux Linux (netfilter)]] — hooks et conntrack
- [[firewalld & UFW]] — masquerade via la zone `external` de firewalld
- [[Durcir le noyau (sysctl)]] — `ip_forward` et durcissement réseau
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [NAT et redirection de ports — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/securiser/reseaux/nat-port-forwarding/)
