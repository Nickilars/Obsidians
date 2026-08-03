---
created: 03.08.2026 | 09:15
tags:
  - linux
  - ssh
  - cles-ssh
  - authentification
---

# Clés SSH (créer & gérer)

L'authentification par paire de clés remplace avantageusement le mot de passe pour [[Le shell & se connecter (SSH)|se connecter en SSH]] : plus sûre, elle permet aussi d'automatiser les connexions (scripts, CI, sauvegardes). Cette note couvre la génération, le déploiement, les permissions et [[SSH client & fichier config|la gestion de plusieurs clés]].

## Principe : cryptographie asymétrique

Une paire de clés = une **clé privée** (reste sur ta machine, ne se partage JAMAIS) + une **clé publique** (fichier `.pub`, déposée sur les serveurs cibles dans `~/.ssh/authorized_keys`). Le serveur lance un défi cryptographique que seule la clé privée peut résoudre — aucun secret ne transite sur le réseau.

## Choisir l'algorithme

| Algorithme | Commande | Quand l'utiliser |
|---|---|---|
| **Ed25519** (recommandé) | `ssh-keygen -t ed25519` | Par défaut : compact, rapide, sécurité équivalente à RSA 4096. Supporté depuis OpenSSH 6.5 (2014) |
| RSA 4096 | `ssh-keygen -t rsa -b 4096` | Uniquement pour les vieux systèmes sans support Ed25519 |

```bash
# Générer une clé Ed25519 (emplacement par défaut : ~/.ssh/id_ed25519)
ssh-keygen -t ed25519 -C "user@host"

# RSA 4096 pour compatibilité héritée
ssh-keygen -t rsa -b 4096 -C "user@host"

# Clés nommées, dédiées à un rôle précis
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_backup -C "backup@host"
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_github -C "user@github"
```

> [!tip] Une clé par rôle
> Génère des clés séparées (GitHub, prod, backup…) : si l'une est compromise, tu ne révoques que celle-là. Protège chaque clé privée par une **passphrase** — c'est `ssh-agent` qui t'évitera de la retaper.

## Déployer la clé publique sur un serveur

### Méthode 1 — `ssh-copy-id` (recommandée)

```bash
ssh-copy-id bob@192.168.1.10                          # clé par défaut
ssh-copy-id -p 2222 bob@host.com                      # port non standard
ssh-copy-id -i ~/.ssh/id_ed25519_backup.pub user@server  # clé spécifique
```

L'outil se connecte par mot de passe, crée `~/.ssh/authorized_keys` si besoin, y ajoute la clé publique et positionne les bonnes permissions automatiquement.

### Méthode 2 — manuelle (méthode attendue à l'examen RHCSA)

```bash
# Sur ta machine : afficher la clé publique et la copier
cat ~/.ssh/id_ed25519.pub

# Sur le serveur distant :
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo "ssh-ed25519 AAAA... user@workstation" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

## Permissions : non négociables

| Fichier / dossier | Permission | Raison |
|---|---|---|
| `~/.ssh/` | `700` | Accès au dossier réservé au propriétaire |
| `id_ed25519` (privée) | `600` | Secret absolu |
| `id_ed25519.pub` | `644` | Publique, lisible par tous |
| `authorized_keys` | `600` | Seul le propriétaire peut la modifier |
| `config` | `600` | Contient des infos de connexion |
| `known_hosts` | `644` | Empreintes des serveurs connus |

> [!warning] Le critère réel : le droit d'écriture
> Ce que sshd refuse, c'est qu'un tiers puisse **modifier** le fichier : `600`, `644`, `640` passent ; `660`, `664`, `606`, `666` échouent. Un `Permission denied (publickey)` inexpliqué vient très souvent de là :
> ```bash
> ls -la ~/.ssh/
> chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
> ```

## ssh-agent : la passphrase une seule fois par session

```bash
eval "$(ssh-agent -s)"            # démarrer l'agent
ssh-add ~/.ssh/id_ed25519         # charger la clé (passphrase demandée une fois)
ssh-add -l                        # lister les clés chargées
ssh-add -t 4h ~/.ssh/id_ed25519   # clé déchargée automatiquement après 4 h
```

> [!info] Bureaux GNOME/KDE
> Les environnements de bureau lancent généralement ssh-agent à l'ouverture de session — inutile de le démarrer à la main.

## Gérer plusieurs clés

Sans déclaration explicite, SSH essaie toutes les clés par défaut l'une après l'autre → risque de `Too many authentication failures`. Déclare chaque identité dans `~/.ssh/config` (voir [[SSH client & fichier config]]) :

```
Host github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github

Host backup.example.com
    User backupuser
    IdentityFile ~/.ssh/id_ed25519_backup

Host 10.0.1.*
    User admin
    IdentityFile ~/.ssh/id_ed25519_prod
```

## Côté serveur : désactiver le mot de passe

Une fois les clés déployées et **testées**, désactive l'authentification par mot de passe dans [[Serveur OpenSSH (sshd_config)|sshd_config]] :

```bash
sudo vim /etc/ssh/sshd_config
# PasswordAuthentication no
# PubkeyAuthentication yes

sudo systemctl restart ssh    # Debian/Ubuntu
sudo systemctl restart sshd   # RHEL/Fedora
```

> [!warning] Ne te coupe pas l'accès
> Vérifie la connexion par clé depuis **une autre session** avant de fermer celle en cours. Si tu perds l'accès, il te faudra la console physique (KVM, iLO, iDRAC). Voir [[Durcir SSH]] pour la démarche complète.

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `Permission denied (publickey)` | Permissions `~/.ssh/` trop larges | `chmod 700 ~/.ssh && chmod 600 authorized_keys` |
| Mot de passe encore demandé | Clé absente d'`authorized_keys` ou `PasswordAuthentication yes` | Vérifier `cat ~/.ssh/authorized_keys` et `sshd_config` |
| `Too many authentication failures` | Trop de clés tentées | `IdentitiesOnly yes` dans `~/.ssh/config` |
| `Could not open connection to auth agent` | Agent non lancé | `eval "$(ssh-agent -s)"` |
| Clé refusée sur RHEL uniquement | Contexte SELinux cassé | `restorecon -Rv ~/.ssh` |
| Erreur malgré bonnes permissions | Dossier parent appartenant à root | Corriger avec `chown`, pas `chmod` |

## Points clés

- **Ed25519 par défaut** (`ssh-keygen -t ed25519`), RSA 4096 seulement pour l'héritage.
- **La clé privée ne quitte jamais ta machine** ; seule la `.pub` se déploie.
- **`ssh-copy-id`** déploie et règle les permissions en une commande ; méthode manuelle exigée au RHCSA.
- **Permissions strictes** : `700` sur `~/.ssh/`, `600` sur clé privée et `authorized_keys` — le droit d'écriture groupe/autres fait tout échouer.
- **Passphrase + ssh-agent** : sécurité sans friction (`ssh-add`, option `-t` pour une durée de vie).
- **Une clé par rôle** et `IdentityFile` dans `~/.ssh/config` pour éviter les échecs d'authentification en série.
- **Désactiver `PasswordAuthentication`** côté serveur seulement après test dans une seconde session.
- Sur RHEL, penser à **SELinux** (`restorecon -Rv ~/.ssh`).

## Liens

- [[Le shell & se connecter (SSH)]]
- [[SSH client & fichier config]]
- [[Serveur OpenSSH (sshd_config)]]
- [[Durcir SSH]]
- [[Utilisateurs & groupes]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Créer et gérer ses clés SSH — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/ssh/cle-ssh/)
