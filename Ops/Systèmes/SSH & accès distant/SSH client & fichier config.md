---
created: 03.08.2026 | 09:40
tags:
  - linux
  - ssh
  - ssh-config
  - client
---

# SSH client & fichier config

Le client `ssh` accepte des dizaines d'options en ligne de commande, mais c'est le fichier `~/.ssh/config` qui transforme des commandes verbeuses en alias d'une syllabe. Complément direct de [[Le shell & se connecter (SSH)]] et de [[Clés SSH (créer & gérer)]].

## Connexion de base et options courantes

```bash
ssh bob@192.168.10.77                                   # user@host, port 22
ssh -p 2222 bob@192.168.10.77                           # port non standard
ssh -i ~/.ssh/id_ed25519_backup bob@backup.exemple.fr   # clé spécifique
ssh -v bob@192.168.10.77                                # mode verbeux (debug)
```

## Le fichier ~/.ssh/config

Permissions obligatoires (sinon OpenSSH ignore ou refuse le fichier) :

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
```

### Bloc Host : un alias par machine

```
Host webserver
    HostName 192.168.10.20
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_deploy
```

La commande devient simplement `ssh webserver` — et scp, rsync, git profitent du même alias.

### Bloc global `Host *`

```
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    Compression yes
```

S'applique à tous les hôtes, sauf si un bloc plus spécifique redéfinit la directive.

> [!info] Premier match gagnant
> SSH lit le fichier de haut en bas et retient la **première** valeur trouvée pour chaque directive : place les blocs spécifiques avant le bloc `Host *`.

### Directives essentielles

| Directive | Rôle |
|---|---|
| `Host` | Alias de connexion (motifs `*` acceptés) |
| `HostName` | IP ou FQDN réel |
| `User` | Utilisateur distant |
| `Port` | Port SSH (22 par défaut) |
| `IdentityFile` | Chemin de la clé privée |
| `ServerAliveInterval` | Keep-alive envoyé toutes les N secondes |
| `ProxyJump` | Rebond via un bastion |
| `ControlMaster` | Multiplexage de connexions |
| `StrictHostKeyChecking` | Politique de vérification d'empreinte |

## ProxyJump : passer par un bastion

```
Host bastion
    HostName 192.168.10.77
    User labuser
    IdentityFile ~/.ssh/id_ed25519

Host interne
    HostName 192.168.10.210
    User labuser
    IdentityFile ~/.ssh/id_ed25519
    ProxyJump bastion
```

Équivalent en une commande :

```bash
ssh -J labuser@192.168.10.77 labuser@192.168.10.210
```

> [!tip] La clé privée ne quitte jamais ton poste
> Avec `ProxyJump`, le bastion ne fait que relayer du trafic chiffré : préfère-le toujours à `ForwardAgent yes` vers un bastion non maîtrisé. Détails dans [[Tunnels SSH (-L, -R, -D, ProxyJump)]].

## ControlMaster : multiplexer les connexions

Réutilise une connexion TCP existante pour les sessions suivantes — la latence de connexion chute (~166 ms → ~34 ms sur un réseau typique) :

```
Host *.exemple.fr
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 2m
```

Variables du `ControlPath` : `%r` = utilisateur, `%h` = hôte, `%p` = port. Vérifie que le socket t'appartient : `ls -la ~/.ssh/cm-*`.

## Gérer known_hosts

```bash
# Supprimer l'empreinte d'un hôte qui a (légitimement) changé
ssh-keygen -f ~/.ssh/known_hosts -R 192.168.10.77

# Pré-enregistrer une empreinte sans se connecter
ssh-keyscan -H 192.168.10.77 >> ~/.ssh/known_hosts
```

Pour un lab éphémère (VM recréées en boucle) uniquement :

```
Host 192.168.122.*
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
```

> [!warning] Jamais en production
> `StrictHostKeyChecking no` désactive la protection contre l'homme du milieu. À réserver strictement aux labs jetables, jamais sur des serveurs exposés à Internet.

## Dépannage

1. Côté client : `ssh -v user@host` montre le déroulé de l'authentification.
2. Permissions : SSH échoue silencieusement si `~/.ssh/` est trop permissif.
3. Côté serveur : `sudo journalctl -u ssh -n 50` (Debian) ou `sudo journalctl -u sshd -n 50` (RHEL).

| Message | Cause probable |
|---|---|
| `Connection refused` | Port fermé ou sshd arrêté |
| `Permission denied (publickey)` | Mauvaise clé ou `authorized_keys` absent |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | VM reconstruite ou IP réattribuée |
| Timeout sans message | [[Pare-feu (firewall & UFW)|Pare-feu]] qui bloque le port |

## Points clés

- **`~/.ssh/config` en `600`**, dossier en `700`, sinon le fichier est refusé.
- **Un bloc `Host` par machine** = alias court réutilisé par ssh, scp, rsync, git.
- **`Host *` pour les réglages globaux** (keep-alive, compression), placé après les blocs spécifiques.
- **`ProxyJump` plutôt que `ForwardAgent`** : la clé privée reste locale, le bastion ne voit que du chiffré.
- **`ControlMaster auto` + `ControlPersist`** : connexions quasi instantanées en réutilisant le socket.
- **`ssh-keygen -R`** nettoie une empreinte obsolète ; `ssh-keyscan -H` pré-remplit `known_hosts`.
- **`StrictHostKeyChecking no` = labs jetables uniquement.**
- **`ssh -v`** est le premier réflexe de diagnostic, `journalctl -u ssh(d)` le second.

## Liens

- [[Le shell & se connecter (SSH)]]
- [[Clés SSH (créer & gérer)]]
- [[Tunnels SSH (-L, -R, -D, ProxyJump)]]
- [[Serveur OpenSSH (sshd_config)]]
- [[Pare-feu (firewall & UFW)]]
- [[📋 Linux - Cheat Sheet]]
- Source : [Maîtriser le client SSH et son fichier config — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/ssh/ssh-client/)
