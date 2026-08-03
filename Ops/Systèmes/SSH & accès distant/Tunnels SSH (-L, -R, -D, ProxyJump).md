---
created: 03.08.2026 | 11:00
tags:
  - linux
  - ssh
  - tunnels
  - reseau
---

# Tunnels SSH (-L, -R, -D, ProxyJump)

SSH sait faire bien plus que du shell distant : il peut transporter n'importe quel flux TCP dans son canal chiffré. Trois types de redirections (`-L`, `-R`, `-D`) plus le rebond `ProxyJump` couvrent l'essentiel des besoins : atteindre une base de données derrière un bastion, exposer un service local, ou faire transiter tout son trafic via un serveur de confiance. S'appuie sur [[SSH client & fichier config]].

## Les trois types de tunnels

| Type | Option | Sens | Cas d'usage typique |
|---|---|---|---|
| Local | `-L` | port local → service distant | Accéder à un MySQL interne via un bastion |
| Distant (reverse) | `-R` | port du serveur → service local | Montrer un serveur de dev local à un collègue |
| Dynamique | `-D` | proxy SOCKS5 local | Router tout le trafic d'une application |

### Tunnel local (-L)

Redirige un port de ta machine vers un service joignable **depuis le serveur SSH** :

```bash
ssh -L [adresse_locale:]port_local:hôte_cible:port_cible user@bastion

# Exemple : MySQL interne (192.168.1.100:3306) accessible sur localhost:3307
ssh -N -L 3307:192.168.1.100:3306 bob@bastion.example.com
mysql -h 127.0.0.1 -P 3307 -u app -p
```

### Tunnel distant / reverse (-R)

Expose un service **local** sur un port du serveur SSH :

```bash
ssh -R [adresse_distante:]port_distant:localhost:port_local user@serveur

# Exemple : partager son serveur de dev localhost:8080 via server.example.com:8080
ssh -N -R 8080:localhost:8080 bob@server.example.com
```

> [!warning] GatewayPorts pour un -R public
> Par défaut, le port ouvert par `-R` n'écoute que sur `localhost` du serveur. Pour qu'il soit joignable de l'extérieur, il faut `GatewayPorts yes` dans le [[Serveur OpenSSH (sshd_config)|sshd_config]] du serveur. Symptôme sinon : tunnel établi mais connexion refusée depuis l'extérieur.

### Tunnel dynamique (-D) : proxy SOCKS5

Pas de cible fixe : SSH devient un proxy SOCKS5 et route tout ce qu'on lui envoie via le serveur distant.

```bash
ssh -D 1080 user@bastion
# Puis configurer le navigateur/l'appli : proxy SOCKS5 sur 127.0.0.1:1080
```

## Options complémentaires

| Option | Rôle |
|---|---|
| `-N` | Pas de shell — le tunnel seulement |
| `-f` | Passe en arrière-plan (à utiliser après avoir validé au premier plan) |
| `-J` | ProxyJump : rebond via un ou plusieurs hôtes intermédiaires |
| `GatewayPorts` | Côté serveur : autorise `-R` à écouter au-delà de localhost |

## ProxyJump (-J) : le rebond moderne

Remplaçant moderne de `ProxyCommand`, il enchaîne plusieurs sauts avec chiffrement de bout en bout :

```bash
ssh -J bob@bastion carol@10.0.1.5 alice@target
```

> [!tip] Les intermédiaires ne voient que du chiffré
> L'authentification finale se fait sur la machine de destination ; ta clé privée ne transite jamais par les bastions, qui ne relaient que du trafic chiffré.

## Rendre les tunnels persistants (~/.ssh/config)

```
Host bastion-mysql
    LocalForward 3307 192.168.1.100:3306
    ProxyJump bob@bastion,carol@jumphost
```

Le fichier doit être en `600`, sinon OpenSSH le refuse (voir [[SSH client & fichier config]]).

Pour un tunnel qui survit aux coupures, **autossh** reconnecte automatiquement :

```bash
autossh -M 0 -N -f -o "ServerAliveInterval 30" -L 3307:192.168.1.100:3306 user@bastion
```

## Limite de sécurité à connaître

> [!warning] Le tunnel ne chiffre que jusqu'au serveur SSH
> La protection couvre uniquement le trajet poste ↔ serveur SSH. Au-delà (serveur SSH → cible finale), le trafic circule en clair sauf si le protocole final est lui-même chiffré (TLS). Un attaquant présent sur le réseau interne peut intercepter ce dernier segment.

## Dépannage

| Symptôme | Cause / correctif |
|---|---|
| `bind: Address already in use` | Le port local est déjà occupé — choisir un autre port |
| Tunnel `-R` établi mais connexion refusée | `GatewayPorts yes` manquant côté serveur |
| `channel 2: open failed` | La cible est injoignable **depuis le bastion** (pas depuis ton poste) |
| Comportement obscur | Relancer avec `-v` ou `-vvv` pour voir quel maillon échoue |

## Points clés

- **`-L` = rapatrier un service distant** sur un port local via le serveur SSH.
- **`-R` = exposer un service local** sur le serveur SSH (reverse) ; `GatewayPorts yes` pour l'ouvrir au-delà de localhost.
- **`-D` = proxy SOCKS5** : route tout le trafic applicatif sans cible fixe.
- **`-N -f`** : tunnel sans shell, en arrière-plan — valider au premier plan d'abord.
- **`-J` (ProxyJump)** enchaîne les bastions avec chiffrement de bout en bout, clé privée toujours locale.
- **`LocalForward`/`ProxyJump` dans `~/.ssh/config`** rendent les tunnels reproductibles ; **autossh** les rend persistants.
- **Le chiffrement s'arrête au serveur SSH** : le dernier segment est en clair sans TLS.
- **`channel open failed`** = cible injoignable depuis le bastion, pas depuis ton poste.

## Liens

- [[SSH client & fichier config]]
- [[Serveur OpenSSH (sshd_config)]]
- [[Exécuter des commandes à distance (SSH)]]
- [[Le shell & se connecter (SSH)]]
- [[Pare-feu (firewall & UFW)]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Les tunnels SSH — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/ssh/tunnels-ssh/)
