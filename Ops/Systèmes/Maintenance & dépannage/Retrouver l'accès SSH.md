---
created: 03.08.2026 | 15:35
tags:
  - linux
  - depannage
  - ssh
  - securite
---
# Retrouver l'accès SSH

Perdre l'accès [[Le shell & se connecter (SSH)|SSH]] à un serveur est la panne la plus stressante : sans porte d'entrée, plus rien n'est réparable à distance. La bonne nouvelle : le **message d'erreur du client** désigne presque toujours la vraie cause. Démarche issue de [[Méthode de dépannage]].

## Étape 0 : qualifier le refus (lire le message !)

| Message côté client | Signification | Piste |
|---|---|---|
| `Connection refused` | rien n'écoute sur ce port | sshd arrêté (config cassée) ou mauvais port |
| `Connection timed out` / silence | les paquets n'arrivent pas ou pas de réponse | pare-feu, security group, réseau |
| `Permission denied (publickey)` | connexion **établie**, mais authentification refusée | clé, permissions, compte |

> [!warning] Règle de survie n°1 : ne JAMAIS fermer la session active
> Un processus SSH déjà ouvert (forké) **survit** à un `systemctl restart sshd`. Tant qu'on dépanne : garder la session ouverte, tester avec une **deuxième** connexion, et ne fermer la première qu'après validation.

## Cause 1 — Config `sshd_config` cassée → `Connection refused`

Après une modif ratée, `systemctl restart sshd` échoue : le service est `inactive`, plus rien n'écoute sur le port 22.

```bash
# LE réflexe : valider la syntaxe SANS redémarrer (0 = OK)
sshd -t ; echo "exit=$?"

# Constat de dégâts
systemctl is-active sshd        # inactive
ss -tlnp | grep ':22'           # rien n'écoute

# Réparation : restaurer la sauvegarde faite AVANT la modif
cp -a /root/sshd_config.orig /etc/ssh/sshd_config
sshd -t && systemctl restart sshd
ss -tlnp | grep -E ':22\b'      # sshd écoute à nouveau
```

> [!tip] `sshd -t` avant CHAQUE restart
> C'est la seule commande qui évite de scier la branche : elle détecte l'erreur que `systemctl restart` transformerait en verrouillage. Et toujours **sauvegarder** `sshd_config` avant de l'éditer.

## Cause 2 — Port non standard bloqué par SELinux (RHEL/Alma/Rocky)

Sur les distributions avec SELinux en `Enforcing`, changer `Port 2222` dans `sshd_config` ne suffit pas. Le piège : **`sshd -t` passe** (syntaxe valide) mais **le restart échoue**.

```bash
journalctl -u sshd --since '1 min ago' | tail -3
# error: Bind to port 2222 on 0.0.0.0 failed: Permission denied.
```

« Permission denied » **pour root** sur un bind de port = signature SELinux (les permissions Unix classiques n'arrêtent jamais root). Le vrai diagnostic est dans les traces AVC :

```bash
ausearch -m avc -ts recent | tail -2
# avc: denied { name_bind } ... comm="sshd" src=2222 ... tcontext=...unreserved_port_t...

semanage port -l | grep -E '^ssh_port_t'   # ssh_port_t  tcp  22 → seul 22 autorisé

# Correction : étiqueter le nouveau port comme port SSH
semanage port -a -t ssh_port_t -p tcp 2222
systemctl restart sshd
ss -tlnp | grep -E ':2222\b'
```

Étapes complémentaires obligatoires après un changement de port :

```bash
firewall-cmd --add-port=2222/tcp --permanent && firewall-cmd --reload
ssh -p 2222 root@serveur       # tester une NOUVELLE connexion avant de fermer l'ancienne
```

> [!warning] Les outils SELinux manquent sur les images cloud
> `semanage`, `audit2why`… ne sont pas installés par défaut (paquet `policycoreutils-python-utils`). Les installer **avant** d'en avoir besoin : en pleine panne SSH, on ne peut plus rien installer.

## Cause 3 — Permissions de `authorized_keys` → `Permission denied (publickey)`

La clé est bonne, présente dans le fichier… mais refusée. En cause : **StrictModes** (actif par défaut) rejette tout fichier de clés que d'autres pourraient modifier. Le client ne dit **jamais** pourquoi (volontaire : ne pas renseigner un attaquant) → le vrai diagnostic est **côté serveur** :

```bash
journalctl -u sshd --since '1 min ago' | grep -i 'authentication refused'
# Authentication refused: bad ownership or modes for file /root/.ssh/authorized_keys

stat -c '%a %U:%G %n' /root/.ssh/authorized_keys   # ex. 777 → rejet garanti
```

Règle empirique : toute permission donnant le droit d'**écriture au groupe ou aux autres** (`660`, `664`, `666`…) = rejet ; `600`/`644`/`640` = accepté. Et le contrôle **remonte jusqu'au home** : un `/home/user` en `770` suffit à tout bloquer, même avec un `~/.ssh` parfait.

```bash
chmod 600 ~/.ssh/authorized_keys   # fichier
chmod 700 ~/.ssh                   # répertoire .ssh
chmod 700 /home/user               # le home lui-même (max 755)
chown -R user:user /home/user/.ssh # propriété = l'utilisateur qui se connecte
restorecon -Rv /home/user/.ssh     # ré-étiqueter SELinux (souvent cassé après copie)
```

Variante : `authorized_keys` appartenant à root pour un autre utilisateur → `journalctl -u sshd | grep 'Could not open user'`, corriger avec `chown`.

## Tableau récapitulatif

| Symptôme | Cause probable | Vérifier | Corriger |
|---|---|---|---|
| `Connection refused` | sshd arrêté (config cassée) | `systemctl is-active sshd`, `sshd -t` | restaurer config, restart |
| `Connection refused` après changement de port | on se connecte sur l'ancien port | `ss -tlnp \| grep sshd` | `ssh -p <nouveau_port>` |
| `Connection timed out` | pare-feu / security group | `firewall-cmd --list-all` | ouvrir le port |
| restart échoue mais `sshd -t` = 0 | SELinux : port non étiqueté | `ausearch -m avc -ts recent` | `semanage port -a -t ssh_port_t -p tcp <port>` |
| `Permission denied` avec bonne clé | StrictModes : droits trop larges | `journalctl -u sshd`, `stat` fichier + home | `chmod 600` / `700`, `chown`, `restorecon` |
| `Connection reset by peer` après échecs répétés | PerSourcePenalties (OpenSSH ≥ 9.8) | `sshd -T \| grep persourcepenalties` | attendre ~1 min |

> [!info] PerSourcePenalties (OpenSSH 9.8+)
> Après plusieurs authentifications échouées depuis une même IP, le serveur la **pénalise temporairement** (`kex_exchange_identification: read: Connection reset by peer`). Rien à réparer : attendre l'expiration du délai.

## Points clés

- **Lire le message exact** : `refused` ≠ `timed out` ≠ `Permission denied` — trois familles de causes différentes.
- **`sshd -t` avant chaque restart** ; sauvegarder `sshd_config` avant de l'éditer.
- **Garder une session ouverte** et tester avec une seconde connexion — la session active survit au restart.
- Sur RHEL-like : **port non standard = `semanage port -a -t ssh_port_t`** + ouverture pare-feu.
- « Permission denied » pour **root** sur un bind = penser **SELinux** immédiatement (`ausearch -m avc`).
- Clé refusée → diagnostic dans **`journalctl -u sshd` côté serveur**, jamais côté client.
- Permissions : **600** pour `authorized_keys`, **700** pour `~/.ssh` **et le home** — le contrôle StrictModes remonte au `/home/user`.
- Installer `semanage`/`strace`/outils d'audit **avant** la panne.

## Liens

- [[Le shell & se connecter (SSH)]] · [[Méthode de dépannage]] · [[Les journaux (journald & journalctl)]]
- [[Dépanner un service (ne démarre pas, ne répond pas)]] · [[Les permissions (chmod, chown)]] · [[Pare-feu (firewall & UFW)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Retrouver l'accès SSH](https://blog.stephane-robert.info/docs/admin-serveurs/linux/depanner/perte-acces-ssh/)
