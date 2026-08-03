---
created: 03.08.2026 | 11:30
tags:
  - linux
  - ssh
  - securite
  - durcissement
---

# Durcir SSH

SSH est la porte d'entrée de tous les serveurs : c'est donc la cible numéro un des scans et attaques par force brute. Durcir le [[Serveur OpenSSH (sshd_config)|serveur OpenSSH]] consiste à réduire la surface d'attaque (comptes, tentatives, fonctionnalités inutiles), imposer une cryptographie moderne et auditer le résultat — sans jamais se couper l'accès.

## Directives sshd_config recommandées

### Contrôle d'accès

```
PermitRootLogin no          # jamais de root direct
AllowUsers alice bob        # liste blanche de comptes (contrôle le plus efficace)
AllowGroups sudo            # ou par groupe — voir Utilisateurs & groupes
MaxAuthTries 3              # tentatives d'authentification par connexion
MaxSessions 2               # sessions multiplexées max
MaxStartups 10:30:60        # anti-flood des connexions non authentifiées
```

### Authentification

```
PubkeyAuthentication yes
PasswordAuthentication no          # déployer les clés AVANT !
KbdInteractiveAuthentication no    # bloque l'auth interactive/PAM
PermitEmptyPasswords no            # refuse les comptes sans mot de passe
```

### Sessions

```
LoginGraceTime 30          # fenêtre d'authentification courte
ClientAliveInterval 300    # sonde toutes les 5 min
ClientAliveCountMax 2      # → session inactive fermée après ~10 min
```

### Fonctionnalités réseau superflues (sur un serveur)

```
AllowTcpForwarding no      # pas de rebond TCP (tunnels)
AllowAgentForwarding no    # supprime le vecteur agent forwarding
X11Forwarding no           # pas de déport graphique
PermitTunnel no            # pas de tunnel L2/L3
```

> [!info] À adapter au rôle du serveur
> Si la machine sert de bastion pour des [[Tunnels SSH (-L, -R, -D, ProxyJump)|tunnels SSH]], `AllowTcpForwarding no` casserait l'usage — durcis en fonction du besoin réel.

### Journalisation

```
LogLevel VERBOSE    # journalise les empreintes de clés utilisées
UsePAM yes          # politiques de mots de passe et verrouillage de comptes
```

Logs dans `/var/log/auth.log` (Debian) ou `/var/log/secure` (RHEL).

## Cryptographie moderne (OpenSSH 9.2+)

```
KexAlgorithms sntrup761x25519-sha512@openssh.com,curve25519-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,umac-128-etm@openssh.com
HostKeyAlgorithms ssh-ed25519,ssh-ed25519-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-256
RequiredRSASize 3072
```

Principes :
- Ne garder que les variantes **`-etm`** (Encrypt-Then-MAC) pour les MACs.
- Préférer l'échange de clés **post-quantique** `sntrup761x25519` (OpenSSH ≥ 9.0).
- Bannir explicitement : `*-cbc`, `arcfour`, `blowfish`, `diffie-hellman-group1-sha1`, `hmac-md5*`, `ssh-dss`.

```bash
# Vérifier ce que ta version d'OpenSSH supporte
ssh -Q kex ; ssh -Q cipher ; ssh -Q mac
```

## Appliquer sans se verrouiller dehors

> [!warning] Jamais de config appliquée à l'aveugle — 4 étapes
> ```bash
> sudo sshd -t                                                        # 1. syntaxe
> sudo sshd -T | grep -iE 'permitroot|passwordauth|allowusers'        # 2. config effective
> sudo systemctl reload ssh                                           # 3. reload (pas restart)
> # 4. tester dans une SECONDE session, la première restant ouverte
> ```
> Workflow détaillé dans [[Serveur OpenSSH (sshd_config)]].

> [!tip] Utiliser les drop-ins
> Place le durcissement dans `/etc/ssh/sshd_config.d/00-hardening.conf` : sshd retient la **première** occurrence de chaque directive, et les drop-ins sont lus avant le fichier principal — le préfixe `00-` garantit la priorité lexicale.

## Clés : le socle du durcissement

Type recommandé : **Ed25519** (éviter DSA — obsolète —, ECDSA — remplacé —, et RSA < 4096 bits). Détails dans [[Clés SSH (créer & gérer)]].

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "user@host"
chmod 600 ~/.ssh/id_ed25519
chmod 600 ~/.ssh/authorized_keys
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server
```

## Auditer avec ssh-audit

```bash
sudo apt install pipx && pipx install ssh-audit
ssh-audit localhost          # auditer sa propre machine
ssh-audit 192.168.1.100      # auditer un serveur distant
```

Le rapport signale les ciphers dépréciés, les KEX faibles et les versions OpenSSH vulnérables. Guides de durcissement par distribution : https://www.ssh-audit.com/hardening_guides.html

## Vulnérabilités notables — tenir OpenSSH à jour

| CVE | Portée | Détail |
|---|---|---|
| **CVE-2024-6387** « regreSSHion » | Serveur 8.5p1–9.7p1 | Race condition dans un handler de signal → RCE en root ; corrigée en 9.8p1 (exploitation surtout sur Linux glibc 32 bits, longue) |
| **CVE-2025-26465** | Client ≤ 9.8p1 | Contournement de vérification de clé d'hôte via DNS si `VerifyHostKeyDNS yes` (non défaut) ; corrigée en 9.9p2 |

> [!warning] Ne pas se fier à `ssh -V`
> Les distributions rétroportent les correctifs sans changer le numéro de version : vérifie les bulletins de sécurité de ta distribution, pas seulement la version affichée.

## Surveillance continue

```bash
# Top des IP en échec d'authentification
sudo grep "Failed password" /var/log/auth.log | awk '{print $NF}' | sort | uniq -c | sort -nr
```

- Faire tourner les clés périodiquement, auditer régulièrement `~/.ssh/authorized_keys`.
- Compléter avec un [[Pare-feu (firewall & UFW)|pare-feu]] et du bannissement automatique (fail2ban).
- Automatiser le durcissement à l'échelle avec Ansible ou Rudder pour garantir la cohérence multi-serveurs.

## Points clés

- **Liste blanche `AllowUsers`/`AllowGroups`** : le contrôle d'accès le plus efficace, avec `PermitRootLogin no`.
- **Clés uniquement** : `PasswordAuthentication no` + `KbdInteractiveAuthentication no` — après déploiement et test des clés.
- **Limiter la casse** : `MaxAuthTries 3`, `LoginGraceTime 30`, `MaxStartups 10:30:60`, sessions inactives fermées via `ClientAlive*`.
- **Couper l'inutile** : forwarding TCP/agent/X11 et tunnels désactivés sur un serveur classique.
- **Crypto moderne** : Ed25519, KEX post-quantique, MACs `-etm` uniquement, `RequiredRSASize 3072`, bannir CBC/arcfour/MD5/ssh-dss.
- **Drop-in `00-hardening.conf`** : la première directive lue gagne — le drop-in prime sur le fichier principal.
- **Workflow 4 étapes** (`sshd -t` → `sshd -T` → reload → test en 2e session) pour ne jamais se verrouiller dehors.
- **Auditer avec `ssh-audit`** et suivre les CVE via les bulletins de la distribution (versions rétroportées).

## Liens

- [[Serveur OpenSSH (sshd_config)]]
- [[Clés SSH (créer & gérer)]]
- [[SSH client & fichier config]]
- [[Tunnels SSH (-L, -R, -D, ProxyJump)]]
- [[Utilisateurs & groupes]]
- [[Pare-feu (firewall & UFW)]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Durcissement SSH — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/securiser/durcissement/ssh/)
