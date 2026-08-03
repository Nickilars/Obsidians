---
created: 03.08.2026 | 11:20
tags:
  - linux
  - ssh
  - scp
  - sftp
  - transfert
---

# scp & sftp (copier via SSH)

`scp` copie des fichiers en une seule commande à travers un tunnel SSH chiffré ; `sftp` ouvre une **session interactive** de gestion de fichiers sur le même canal. Les deux reposent entièrement sur [[Le shell & se connecter (SSH)]] : clés, port 22, `~/.ssh/config` — si SSH fonctionne, scp et sftp fonctionnent.

## scp — copie one-shot

Syntaxe : `scp [OPTIONS] SOURCE DESTINATION`, avec trois scénarios :

```bash
# Local → distant
scp config.conf admin@web-01:/etc/nginx/

# Distant → local
scp admin@web-01:/var/log/app.log ~/logs/

# Distant → distant (transit par la machine locale avec -3)
scp -3 user1@srv1:/fichier user2@srv2:/dest/

# Dossier complet, compressé, port non standard
scp -r -C -P 2222 ~/project/ deployer@prod:/var/www/
```

### Options importantes

| Option | Rôle | Exemple |
|---|---|---|
| `-r` | Récursif (dossiers) | `scp -r dossier/ user@srv:/tmp/` |
| `-P` (majuscule) | Port SSH | `scp -P 2222 f user@srv:/` |
| `-p` (minuscule) | Préserver permissions et dates | `scp -p script.sh user@srv:/` |
| `-C` | Compression à la volée | `scp -C dump.sql user@srv:/` |
| `-l` | Limite de débit en **Kbit/s** | `scp -l 800 f user@srv:/` |
| `-i` | Clé SSH spécifique | `scp -i ~/.ssh/key f user@srv:/` |
| `-v` | Verbose / debug | `scp -v f user@srv:/tmp/` |

> [!warning] `-p` vs `-P`
> Le port se donne en **majuscule** (`-P`), la préservation des permissions en minuscule (`-p`) — l'inverse de `ssh` qui utilise `-p` pour le port. Piège classique.

> [!warning] Limites de scp
> - **Pas de reprise** : un transfert interrompu repart de zéro (préférer [[rsync (synchroniser)]] pour les gros fichiers).
> - **Écrasement silencieux** : scp remplace la destination sans confirmation.
> - `-l 800` = 800 Kbit/s ≈ 100 Ko/s (bits, pas octets).
> - Les chemins avec espaces se citent : `"user@srv:/chemin avec espaces/fichier"`.

## sftp — session interactive

`sftp` maintient **deux répertoires courants simultanés** : un distant et un local (commandes préfixées par `l`).

```bash
sftp bob@serveur.example.com
sftp -P 2222 bob@serveur.example.com     # port non standard (majuscule aussi)
sftp -i ~/.ssh/id_rsa_backup bob@host    # clé dédiée
sftp backup-srv                          # alias défini dans ~/.ssh/config
```

### Commandes de session

| Distant | Local | Rôle |
|---|---|---|
| `pwd` | `lpwd` | Répertoire courant |
| `ls` | `lls` | Lister |
| `cd` | `lcd` | Changer de répertoire |
| `mkdir` / `rmdir` | — | Créer/supprimer un dossier distant |

```bash
# Télécharger
get /remote/fichier                  # vers le répertoire local courant
get /remote/fichier ~/local/dest    # destination explicite
get -r /remote/dossier ~/backup     # récursif
reget /remote/gros.tar.gz           # reprendre un téléchargement interrompu

# Envoyer
put ~/local/fichier /remote/dest
put *.conf /etc/app/                # plusieurs fichiers
put -r ~/projet/ /var/www/          # récursif
reput ~/backup.tar.gz /backup       # reprendre un envoi

# Gérer à distance
rename ancien nouveau
rm /chemin/fichier
chmod 640 /etc/app/conf
chown 1000 /home/bob/fichier
df -h
exit        # ou Ctrl+D
```

> [!tip] `reget` / `reput`
> Contrairement à scp, sftp sait **reprendre** un transfert interrompu — utile pour les grosses archives sur liaisons instables.

## Automatiser sftp (mode batch)

```bash
# script.txt : une commande sftp par ligne
# lcd /var/backup
# cd /archives/linux-srv
# put config-2026-04-09.tar.gz
# put db-dump-2026-04-09.sql.gz
# exit

sftp -b script.txt bob@serveur-backup
```

> [!info] Comportement batch
> Le mode `-b` s'arrête à la **première erreur** et renvoie un code non nul — parfait pour [[Scripter en Bash]]. Préfixez une ligne par `-` pour tolérer son échec. L'authentification par **clé SSH est obligatoire** (aucune saisie de mot de passe possible).

## scp, sftp ou rsync ?

| Outil | Mode | Point fort |
|---|---|---|
| scp | One-shot | Copie rapide d'un fichier, mémorisable en 10 s |
| sftp | Session interactive | Explorer + enchaîner des transferts, reprise |
| rsync | Synchronisation | Sauvegardes récurrentes, transferts différentiels, exclusions |

## Pièges et diagnostic

> [!warning] Pièges sftp
> - La destination (locale ou distante) doit **exister** avant `get`/`put`.
> - Les globs distants sont interprétés par le serveur, les globs locaux par votre shell.
> - `get -r` ne suit **pas** les liens symboliques.
> - SFTP n'a rien à voir avec FTPS ou FTP classique : port 22, chiffrement SSH natif, pas de serveur FTP.

Ordre de diagnostic — la plupart des échecs viennent de la couche SSH :

```bash
ssh -v user@serveur "echo OK"        # 1. SSH fonctionne-t-il ?
nc -zv serveur 22                    # 2. Le port est-il ouvert ?
ssh user@srv "ls -la /chemin/"       # 3. Droits sur la destination distante ?
```

> [!tip] Bonnes pratiques sécurité
> Clés SSH plutôt que mots de passe, comptes non-root dédiés aux transferts, vérification des permissions après copie, surveillance via `journalctl -u ssh`.

## Points clés

- **scp = copie one-shot chiffrée** ; syntaxe `scp source user@srv:dest`, le flux va de gauche à droite.
- **Le port s'indique avec `-P` majuscule** (scp et sftp), contrairement à ssh.
- **scp ne reprend jamais un transfert interrompu** — rsync ou `reget`/`reput` de sftp pour ça.
- **sftp = session interactive** avec deux répertoires courants (préfixe `l` = local).
- **`sftp -b fichier`** automatise une série de transferts et échoue proprement à la première erreur (clé SSH requise).
- **Tester SSH d'abord** : quasiment tous les problèmes scp/sftp sont des problèmes SSH.
- **`-l` de scp compte en Kbit/s**, pas en Ko/s.

## Liens

- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- [[Le shell & se connecter (SSH)]] — la fondation de scp/sftp
- [[rsync (synchroniser)]] — l'alternative pour tout ce qui est récurrent ou volumineux
- [[tar & compression (archiver, restaurer)]] — tar + pipe SSH comme alternative aux copies récursives
- [[Vérifier l'intégrité d'un fichier (checksums)]] · [[Scripter en Bash]]
- Sources : [scp — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/reseau/scp/) · [sftp](https://blog.stephane-robert.info/docs/admin-serveurs/linux/reseau/sftp/)
