---
created: 03.08.2026 | 09:12
tags:
  - linux
  - securite
  - durcissement
  - reseau
  - firewall
  - netfilter
---

# Introduction aux pare-feux Linux (netfilter)

Un pare-feu Linux est un filtre de paquets implémenté directement dans le noyau (sous-système **netfilter**) et piloté par des outils en espace utilisateur : il décide, paquet par paquet, ce qui entre ou sort de la machine selon un jeu de règles. Cette note pose les fondations conceptuelles avant de plonger dans [[nftables]], [[firewalld & UFW]] et [[NAT & redirection de ports]] — voir aussi la note réseau [[Pare-feu (firewall & UFW)]] et les [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]].

## Architecture : netfilter et ses frontends

Le filtrage repose sur une pile en couches : l'outil que l'on manipule n'est qu'une interface vers le moteur du noyau.

```
UFW / firewalld / nft (CLI)      ← frontends utilisateur
        ↓
nftables ou iptables              ← couche de traduction/règles
        ↓
netfilter (noyau Linux)           ← moteur de filtrage réel
```

- **nftables** : le standard moderne depuis Linux 3.13 (2014) — syntaxe unifiée, meilleures performances.
- **iptables** : l'ancien mécanisme ; sur les distributions récentes, c'est souvent un simple wrapper (`iptables-nft`) qui traduit vers nftables.

| Outil | Distributions cibles | Points forts |
|---|---|---|
| nftables | RHEL 8+, Debian 10+, Ubuntu 20.04+ | Syntaxe unifiée, moderne, sans dépendance |
| iptables | Anciens systèmes | Compat historique (wrapper sur les OS récents) |
| UFW | Debian, Ubuntu | Syntaxe très lisible, simple |
| firewalld | RHEL, Fedora, Rocky, Alma | Zones dynamiques, rechargement à chaud |

## Ce qu'un pare-feu fait — et ne fait pas

**Il sait faire :**
- autoriser/refuser selon source, destination, port, protocole, état de connexion ;
- rediriger des ports (NAT, forwarding) ;
- journaliser pour l'audit.

> [!warning] Limites à garder en tête
> Un pare-feu n'inspecte **pas** le contenu chiffré (le TLS passe intact), ne remplace **pas** l'authentification et ne corrige **aucune** vulnérabilité applicative. Un service troué derrière un port ouvert reste troué.

## Politique par défaut

| Posture | Principe | Quand |
|---|---|---|
| **Deny-by-default** | Tout est bloqué sauf autorisation explicite | Recommandé pour tout serveur |
| **Allow-by-default** | Tout passe sauf blocage explicite | Tolérable sur un poste de dev isolé |

> [!info] UFW et firewalld appliquent tous deux un *deny-by-default* sur le trafic **entrant** et un *allow-by-default* sur le trafic **sortant**.

## Les trois flux netfilter

| Hook | Type | Description | Exemple |
|---|---|---|---|
| `INPUT` | Entrant | Paquet destiné à la machine elle-même | Connexion SSH entrante |
| `OUTPUT` | Sortant | Paquet émis par la machine | `apt update` vers un dépôt |
| `FORWARD` | Routé | Paquet qui traverse sans destination locale | Routeur Linux, passerelle VPN |

La plupart des serveurs ne routent rien : seuls `INPUT` et `OUTPUT` comptent au quotidien.

## Suivi d'état (stateful) avec conntrack

Les pare-feux modernes suivent l'état des connexions via **conntrack** :

| État | Signification | Action recommandée |
|---|---|---|
| `NEW` | Premier paquet d'une connexion | C'est **ici** que se prend la décision |
| `ESTABLISHED` | Appartient à une connexion déjà validée | Laisser passer |
| `RELATED` | Lié à une connexion existante (FTP passif, réponses ICMP) | Accepter |
| `INVALID` | Paquet incohérent | Bloquer |

> [!tip] Règle d'or du stateful
> Ne filtrez que le `NEW`. Laissez passer `ESTABLISHED` et `RELATED`, bloquez `INVALID`. Les frontends (UFW, firewalld) le font déjà par défaut.

```bash
# Inspecter la table de suivi des connexions
sudo conntrack -L
```

## Ports, services et protocoles

Ports à connaître : `22/tcp` SSH, `25/tcp` SMTP, `53/udp+tcp` DNS, `80/tcp` HTTP, `443/tcp` HTTPS, `587/tcp` SMTP submission, `993/tcp` IMAPS, `5432/tcp` PostgreSQL, `6443/tcp` API Kubernetes.

Les frontends acceptent des **noms de services** résolus via `/etc/services` — les préférer aux numéros bruts rend les règles lisibles et portables.

## Pare-feu hôte vs pare-feu réseau

| Type | Où | Exemples | Rôle |
|---|---|---|---|
| **Hôte** | Sur chaque machine | UFW, firewalld, nftables | Filtre entrée/sortie de la machine |
| **Réseau** | Sur le chemin entre machines | Routeur, security group cloud, OPNsense | Filtre le périmètre |

Trois raisons de garder un pare-feu hôte même derrière un pare-feu réseau :
1. **Défense en profondeur** — une erreur de config réseau ne doit pas exposer un service ;
2. **Trafic latéral** — deux machines du même subnet cloud se parlent souvent sans passer par le pare-feu réseau ;
3. **Sortie contrôlée** — l'hôte peut filtrer l'egress (exfiltration), ce que le périmètre fait rarement.

En production sérieuse, on a les deux.

## Zones dynamiques (spécificité firewalld)

firewalld rattache chaque interface réseau à une **zone** qui porte ses propres règles (typiquement un laptop qui passe du Wi-Fi public au LAN maison). UFW et nft n'ont pas d'équivalent : leurs règles s'appliquent globalement. Détails dans [[firewalld & UFW]].

## Pièges classiques

> [!warning] Erreurs qui coûtent cher
> 1. **Activer le pare-feu sans autoriser SSH** → coupure garantie en administration distante.
> 2. **Oublier `--permanent`** (firewalld) → la règle disparaît au reboot.
> 3. **Règles trop permissives** (`allow from any`) → services LAN exposés.
> 4. **Mélanger UFW et firewalld** → comportement imprévisible, silences étranges.
> 5. **Règles iptables manuelles + frontend** → écrasées silencieusement.
> 6. **Aucune journalisation** → diagnostic impossible.

```bash
# Activer temporairement la journalisation des refus
sudo ufw logging medium                      # UFW
sudo firewall-cmd --set-log-denied=unicast   # firewalld
```

Toujours autoriser SSH **avant** l'activation, avec un accès console de secours sous la main.

## Points clés

- **netfilter** est le moteur de filtrage du noyau ; UFW, firewalld et `nft` ne sont que des interfaces.
- **nftables** est le standard moderne ; iptables n'est plus qu'un wrapper sur les distributions récentes.
- **Deny-by-default entrant** sur tout serveur ; le sortant reste généralement permissif.
- **Filtrer uniquement `NEW`** : `ESTABLISHED/RELATED` passent, `INVALID` est jeté (stateful via conntrack).
- **Un seul gestionnaire de pare-feu actif** par machine — jamais deux en parallèle.
- **SSH autorisé avant activation**, accès console de secours prêt.
- **Pare-feu hôte + pare-feu réseau** = défense en profondeur ; l'un ne remplace pas l'autre.
- Un pare-feu **ne protège pas** un service vulnérable : il réduit la surface, rien de plus.

## Liens

- [[nftables]] — le moteur moderne en direct
- [[firewalld & UFW]] — les frontends de distribution
- [[NAT & redirection de ports]] — masquerade et DNAT
- [[Pare-feu (firewall & UFW)]] — note réseau existante
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[Durcir SSH]] — le premier service à protéger
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [Les pare-feux sous Linux — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/securiser/reseaux/firewalls/)
