---
created: 03.08.2026 | 10:05
tags:
  - linux
  - ssh
  - sshd
  - administration
---

# Serveur OpenSSH (sshd_config)

Configurer le démon `sshd` — côté serveur de [[Le shell & se connecter (SSH)|la connexion SSH]] — se joue dans `/etc/ssh/sshd_config`. L'enjeu : durcir l'accès (clés seulement, pas de root) **sans jamais se verrouiller dehors**. Compétence au programme LFCS et RHCSA.

## Prérequis avant de toucher à sshd

- Un accès console de secours (KVM, IPMI, iLO) au cas où.
- Un utilisateur non-root avec [[sudo & élévation de privilèges|sudo]].
- Une paire de [[Clés SSH (créer & gérer)|clés SSH]] déjà déployée et testée.

> [!warning] Règle d'or
> Ne redémarre jamais sshd sans validation préalable : toujours `sshd -t` avant `systemctl reload`, et garde une session SSH ouverte pendant toute modification.

## Base de durcissement

```
PasswordAuthentication no    # refuse les mots de passe, clés uniquement
PubkeyAuthentication yes     # active l'authentification par clé
PermitRootLogin no           # interdit la connexion root directe
```

> [!info] Directive obsolète
> `Protocol 2` est inutile depuis OpenSSH 7.6 (2017) : le support SSH-1 a été entièrement retiré, la directive n'a plus aucun effet.

## Valider avant d'appliquer (workflow en 3 étapes)

```bash
# 1. Vérifier la syntaxe (silencieux si OK)
sudo sshd -t

# 2. Afficher la configuration telle que sshd l'interprète réellement
sudo sshd -T | grep -E '^(port|passwordauthentication|permitrootlogin|pubkeyauthentication) '

# 3. Recharger sans couper les sessions actives (reload, PAS restart)
sudo systemctl reload sshd
sudo systemctl status sshd --no-pager
```

> [!warning] `sshd -t` valide la syntaxe, pas le démarrage
> Une config syntaxiquement correcte peut quand même empêcher le service de démarrer (port bloqué par SELinux, par exemple). `sshd -T` montre ce que sshd *croit* ; `ss -tlnp` montre la *réalité*.

## Changer le port SSH : deux pièges majeurs

### Piège 1 — RHEL / Rocky / AlmaLinux : SELinux

SELinux n'autorise sshd qu'à écouter sur les ports étiquetés `ssh_port_t` (22 par défaut). Symptôme : `error: Bind to port 2222 on 0.0.0.0 failed: Permission denied` — alors que `sshd -t` était passé sans erreur.

```bash
sudo dnf install -y policycoreutils-python-utils
sudo semanage port -a -t ssh_port_t -p tcp 2222     # autoriser le port AVANT le restart
sudo semanage port -l | grep '^ssh_port_t'          # vérifier
echo 'Port 2222' | sudo tee -a /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl restart sshd
sudo firewall-cmd --permanent --add-port=2222/tcp   # ouvrir le pare-feu
sudo firewall-cmd --reload
```

> [!warning] Disque monté à froid
> N'édite jamais `sshd_config` depuis un disque monté hors du système : le contexte SELinux serait cassé. Crée `/.autorelabel` avant de redémarrer pour ré-étiqueter.

### Piège 2 — Ubuntu 24.04 : activation par socket

C'est l'unité systemd `ssh.socket` qui fixe le port d'écoute, pas `sshd_config`. Symptôme : `sshd -T | grep port` affiche 2222 mais `ss -tlnp` montre toujours le port 22.

```bash
sudo systemctl edit ssh.socket
```

```
[Socket]
ListenStream=
ListenStream=2222
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
ss -tlnp | grep :2222
```

Alternative : désactiver l'activation par socket et revenir au service classique :

```bash
sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh
```

## Tester une config dans un bac à sable

On peut valider une configuration complète sans toucher au service réel, avec une instance sshd jetable sur 127.0.0.1 :

```bash
mkdir -p /tmp/sshd-lab && cd /tmp/sshd-lab
ssh-keygen -t ed25519 -N '' -f ssh_host_ed25519_key   # clé d'hôte de test
printf '%s\n' \
  'ListenAddress 127.0.0.1' \
  'HostKey /tmp/sshd-lab/ssh_host_ed25519_key' \
  'PidFile /tmp/sshd-lab/sshd.pid' \
  'PasswordAuthentication no' \
  'PermitRootLogin no' \
  'PubkeyAuthentication yes' \
  'AuthorizedKeysFile .ssh/authorized_keys' \
  'UsePAM no' > sshd_config.test
sshd -t -f /tmp/sshd-lab/sshd_config.test
sshd -T -f /tmp/sshd-lab/sshd_config.test | grep -E '^(passwordauthentication|permitrootlogin|pubkeyauthentication|usepam) '
```

## Dépannage rapide

| Symptôme | Cause | Correctif |
|---|---|---|
| `sshd -t` OK mais restart échoue en `Permission denied` | SELinux bloque le port (RHEL) | `semanage port -a` avant le restart |
| Nouveau port sans effet (`sshd -T` OK, `ss` montre 22) | Activation socket (Ubuntu 24.04) | Modifier `ssh.socket` |
| `Permission denied (publickey)` avec clé valide | Compte verrouillé (`usermod -L`) | Déverrouiller / `usermod --expiredate` |
| `Connection refused` | Service arrêté ou port bloqué | `systemctl status sshd` + [[Pare-feu (firewall & UFW)|pare-feu]] |
| `sshd: bad configuration option` | Faute de frappe | Corriger puis `sshd -t` |
| Accès perdu après modification | Directive bloquante ou port fermé | Console de secours ; monter le disque et créer `/.autorelabel` |

## Points clés

- **Trio de base** : `PasswordAuthentication no`, `PubkeyAuthentication yes`, `PermitRootLogin no`.
- **Workflow sûr** : `sshd -t` → `sshd -T` → `systemctl reload sshd` (jamais restart à l'aveugle).
- **`sshd -T` montre l'interprétation, `ss -tlnp` la réalité** — ils divergent avec l'activation par socket.
- **Changer de port sur RHEL** exige `semanage port -a -t ssh_port_t` (SELinux) avant le restart.
- **Sur Ubuntu 24.04**, le port se change dans `ssh.socket`, pas dans `sshd_config`.
- **Toujours ouvrir le pare-feu** (`firewall-cmd --permanent --add-port=2222/tcp`).
- **Session ouverte + console de secours** pendant toute modification.
- Une config peut se tester en **instance sshd jetable** (`sshd -t -f fichier.test`).

## Liens

- [[Clés SSH (créer & gérer)]]
- [[SSH client & fichier config]]
- [[Durcir SSH]]
- [[Le shell & se connecter (SSH)]]
- [[sudo & élévation de privilèges]]
- [[Pare-feu (firewall & UFW)]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Configurer le serveur OpenSSH (sshd) — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/ssh/serveur-sshd/)
