---
created: 03.08.2026 | 14:02
tags:
  - linux
  - rsync
  - synchronisation
  - sauvegarde
---

# rsync (synchroniser)

`rsync` (*Remote Sync*) synchronise des arborescences en ne transférant que les **différences** entre source et destination, en local ou via SSH (voir [[Le shell & se connecter (SSH)]]). C'est l'outil de référence pour les sauvegardes récurrentes, là où [[scp & sftp (copier via SSH)]] recopie tout à chaque fois.

## Les trois scénarios

| Scénario | Syntaxe | Exemple |
|---|---|---|
| Local → local | `rsync src/ dest/` | `rsync -av ~/docs/ /backup/docs/` |
| Local → distant | `rsync src/ user@srv:dest/` | `rsync -avz ~/data/ admin@srv:/backup/` |
| Distant → local | `rsync user@srv:src/ dest/` | `rsync -avz srv:/logs/ ~/local-logs/` |

Le flux va toujours **de gauche à droite** — inverser source et destination est une erreur classique (et destructrice avec `--delete`).

## Options essentielles

| Option | Rôle |
|---|---|
| `-a` | Mode archive : récursif + permissions, dates, liens, propriétaires |
| `-v` | Affiche les fichiers traités |
| `-z` | Compresse pendant le transfert |
| `-n` / `--dry-run` | Simule sans rien modifier |
| `-P` | `--partial` + `--progress` : reprise + progression |
| `--delete` | Supprime à destination ce qui n'existe plus dans la source |
| `-e "ssh …"` | Commande SSH personnalisée (port, clé) |
| `--bwlimit=N` | Limite le débit (Kbit/s) |
| `-c` | Compare par checksum (lent, pour vérification) |
| `-W` | Copie les fichiers entiers (plus rapide en LAN, sans delta) |
| `--stats` | Statistiques de transfert |

## La règle du slash final

```bash
rsync -av /source /dest/
# → crée /dest/source/…  (copie le dossier lui-même)

rsync -av /source/ /dest/
# → copie le CONTENU de source directement dans /dest/
```

> [!warning] Piège n°1 de rsync
> Un `/` final sur la source change complètement le résultat : `/source/` = le contenu, `/source` = le dossier. Vérifiez toujours avant un `--delete`.

## Commandes types

```bash
# Sauvegarde locale standard
rsync -av ~/Documents/ /media/backup/Documents/

# Déploiement distant compressé
rsync -avz ~/projet/ deployer@prod:/var/www/app/

# Reprendre un gros transfert interrompu, avec progression
rsync -avP grosfichier.iso user@serveur:/data/

# Port SSH ou clé spécifiques
rsync -avz -e "ssh -p 2222" source/ user@srv:/dest/
rsync -avz -e "ssh -i ~/.ssh/backup_key" source/ backup@srv:/data/

# Limiter la bande passante (~125 Ko/s)
rsync -avz --bwlimit=1000 source/ user@serveur:/dest/
```

## Exclusions

```bash
rsync -av --exclude '*.log' --exclude 'cache/' source/ dest/
rsync -av --exclude-from=.rsyncignore source/ dest/
rsync -avz --exclude='node_modules' --exclude='.git' /app/ deploy@prod:/app/
```

> [!info] Ordre include/exclude
> Les règles sont évaluées dans l'ordre : un `--include` doit **précéder** le `--exclude` qui l'engloberait.

## Miroir avec suppression (`--delete`)

```bash
# 1. TOUJOURS tester d'abord en dry-run
rsync -avn --delete ~/source/ /backup/mirror/

# 2. Puis exécuter
rsync -av --delete ~/source/ /backup/mirror/
```

| Variante | Comportement |
|---|---|
| `--delete` | Supprime pendant le transfert (défaut depuis 3.0.0) |
| `--delete-after` | Supprime après la fin du transfert |
| `--delete-excluded` | Supprime aussi les fichiers exclus à destination |
| `--max-delete=N` | Garde-fou : s'arrête au-delà de N suppressions |

> [!warning] `--delete` sans dry-run
> Combiné à un slash mal placé ou une inversion source/destination, `--delete` peut vider un répertoire. Le réflexe : `-n` d'abord, `--max-delete` comme filet de sécurité.

## Sauvegardes incrémentales avec hard links

`--link-dest` crée des liens durs vers la sauvegarde précédente pour les fichiers inchangés : chaque dossier daté semble complet, mais seuls les fichiers modifiés occupent de l'espace.

```bash
rsync -av --link-dest=/backup/2024-01-01 ~/data/ /backup/2024-01-02/
```

```bash
# Automatisation cron (échapper les %)
0 2 * * * rsync -avz --delete /data/ backup-server:/backups/$(date +\%Y-\%m-\%d)/ >> /var/log/rsync-backup.log 2>&1
```

## Performance

- **Delta-transfer** : seuls les blocs modifiés circulent (10 % de changement ≈ 10 % de bande passante).
- **`-z`** utile sous ~100 Mbit/s ; inutile (voire pénalisant) en LAN rapide → préférer `-W`.
- **`-c`** force la comparaison par checksum de tous les fichiers : lent, à réserver à la vérification.

## Pièges et diagnostic

> [!warning] Pièges récapitulés
> - Slash final : `/source/` = contenu, `/source` = dossier.
> - `--delete` sans `--dry-run` préalable.
> - Source et destination inversées.
> - `--include` placé après `--exclude`.
> - Droits d'écriture manquants à destination.
> - Chemins distants avec espaces : citer `"user@srv:/chemin avec espaces/"`.

```bash
rsync -av --dry-run source/ dest/   # prévisualiser
rsync -avvv source/ dest/           # debug très verbeux
rsync -av --stats source/ dest/     # statistiques
ssh -v user@serveur "ls"            # tester la couche SSH séparément
```

> [!tip] Sécurité
> Utilisez toujours le transport SSH (`-e ssh`, comportement par défaut avec `user@host:`) plutôt que le mode daemon rsync nu — les CVE 2026 de rsync (3.4.4 corrige un integer overflow CVSS 8.1 et une race TOCTOU du daemon) le rappellent. Maintenez rsync à jour.

## Points clés

- **`rsync -avz` est le trio de base** : archive + verbeux + compression réseau.
- **Slash final sur la source** : `/src/` copie le contenu, `/src` copie le dossier — piège n°1.
- **`--dry-run` (`-n`) avant tout `--delete`**, et `--max-delete=N` comme garde-fou.
- **Delta-transfer** : rsync ne transfère que les blocs modifiés — imbattable pour le récurrent.
- **`-P`** reprend les transferts interrompus avec barre de progression (ce que scp ne sait pas faire).
- **`--link-dest`** = sauvegardes incrémentales datées via hard links, chaque snapshot paraissant complet.
- **`-e "ssh -p 2222 -i clé"`** pour port/clé personnalisés ; toujours passer par SSH, jamais le daemon nu.
- **`--exclude-from`** pour des exclusions maintenables (node_modules, .git, caches).

## Liens

- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- [[scp & sftp (copier via SSH)]] — pour les copies ponctuelles simples
- [[tar & compression (archiver, restaurer)]] — archives complètes vs synchronisation différentielle
- [[Vérifier l'intégrité d'un fichier (checksums)]] — contrôler les sauvegardes
- [[Le shell & se connecter (SSH)]] · [[Scripter en Bash]]
- Source : [rsync — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/reseau/rsync/)
