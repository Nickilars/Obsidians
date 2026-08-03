---
created: 03.08.2026 | 09:12
tags:
  - linux
  - tar
  - compression
  - sauvegarde
---

# tar & compression (archiver, restaurer)

`tar` est l'outil historique pour regrouper des fichiers en une archive unique, avec ou sans compression. Il complète [[Naviguer & manipuler des fichiers]] pour la sauvegarde, et se combine avec [[Le shell & se connecter (SSH)]] et [[Pipes, redirections & filtres]] pour transférer des arborescences complètes sans fichier intermédiaire.

## Syntaxe et actions de base

Une commande `tar` a toujours **une action** (créer, extraire, lister) + éventuellement une compression + l'option `-f` qui désigne le fichier archive.

| Option | Rôle |
|---|---|
| `-c` | Créer une archive |
| `-x` | Extraire une archive |
| `-t` | Lister le contenu sans extraire |
| `-f fichier` | Nom de l'archive (**toujours en dernière position du groupe d'options**) |
| `-v` | Mode verbeux (affiche les fichiers traités) |
| `-C dossier` | Se placer dans ce dossier avant d'agir |

> [!warning] Position de `-f`
> `-f` consomme l'argument suivant comme nom d'archive : il doit être la **dernière lettre** du groupe. `tar -czf archive.tar.gz` fonctionne, `tar -fcz archive.tar.gz` échoue.

```bash
# Créer une archive simple, puis compressée
tar -cvf archive.tar dossier/           # sans compression
tar -czvf archive.tar.gz dossier/       # gzip
tar -cjvf archive.tar.bz2 dossier/      # bzip2
tar -cJvf archive.tar.xz dossier/       # xz

# Extraire (GNU tar détecte la compression tout seul à l'extraction)
tar -xvf archive.tar
tar -xzvf archive.tar.gz -C /destination/

# Lister avant d'extraire (réflexe indispensable)
tar -tvf archive.tar.gz
tar -tzvf archive.tar.gz | grep motif
```

> [!tip] Anti-"tarbomb"
> Toujours lister le contenu (`tar -tvf`) avant d'extraire une archive inconnue : si elle n'a pas de dossier parent, elle éparpille ses fichiers dans le répertoire courant. À la création, archivez toujours le dossier parent, pas son contenu en vrac.

## Choisir sa compression

| Codec | Option | Extension | Compression | Vitesse | Usage typique |
|---|---|---|---|---|---|
| gzip | `-z` | `.tar.gz` | Moyenne (~65 %) | Très rapide | Sauvegardes quotidiennes, logs |
| bzip2 | `-j` | `.tar.bz2` | Bonne (~75 %) | Lente | Archivage long terme |
| xz | `-J` | `.tar.xz` | Excellente (~85 %) | Très lente | Distribution de sources |
| zstd | `--zstd` | `.tar.zst` | Très bonne | Rapide | Sauvegardes modernes (meilleur compromis) |

> [!info] Mesurer avant de choisir
> Le taux de compression dépend des données : du texte se compresse à plus de 90 %, mais des JPEG ou des fichiers déjà compressés ne gagnent rien. Testez les codecs sur un échantillon réel avant de figer un script de production. `xz` et `zstd` doivent parfois être installés (`apt install xz-utils zstd`).

## Sauvegardes incrémentales (`--listed-incremental`)

`tar` sait ne sauvegarder que ce qui a changé grâce à un fichier d'état `.snar` (snapshot).

```bash
# Sauvegarde complète (niveau 0) : crée l'archive ET le fichier .snar
tar --listed-incremental=/var/backup/home.snar \
    -czf /var/backup/home-full-$(date +%F).tar.gz \
    /home/bob/

# Sauvegardes incrémentales suivantes : même .snar, seuls les fichiers modifiés
tar --listed-incremental=/var/backup/home.snar \
    -czf /var/backup/home-incr-$(date +%F-%H%M).tar.gz \
    /home/bob/

# Restauration : la complète puis chaque incrémentale, dans l'ordre chronologique
tar --listed-incremental=/dev/null -xzf home-full.tar.gz -C /restore/
tar --listed-incremental=/dev/null -xzf home-incr.tar.gz -C /restore/
```

> [!warning] Repartir de zéro
> Pour recommencer une chaîne incrémentale, **supprimez ou renommez le `.snar`** — le réutiliser tel quel empêche de forcer une nouvelle sauvegarde complète. Un `.snar` absent ou corrompu fait tout ré-archiver à chaque passage.

## Exclusions

```bash
# Motifs inline (à placer avant le chemin à archiver)
tar -czf archive.tar.gz \
    --exclude='.cache' \
    --exclude='**/node_modules' \
    --exclude='**/.git' \
    /home/bob/

# Liste d'exclusions dans un fichier (un motif par ligne, sans guillemets ni commentaires)
tar -czf archive.tar.gz --exclude-from=/etc/backup/exclusions.txt /
```

> [!tip]
> `--exclude-from` permet de versionner et maintenir les motifs d'exclusion — bien plus propre qu'une ligne de commande à rallonge dans un script.

## Extraction sélective

Inutile de tout extraire pour récupérer un fichier :

```bash
# 1. Trouver le chemin exact dans l'archive
tar -tvf archive.tar.gz | grep nginx.conf

# 2. Extraire uniquement ce fichier (chemin copié tel quel, sans / initial)
tar -xzf archive.tar.gz -C /tmp/restore/ home/bob/.config/nginx/nginx.conf

# Extraire un sous-dossier complet
tar -xzf archive.tar.gz -C /tmp/restore/ home/bob/.config/

# Supprimer les niveaux de chemin en tête (ici home/bob/)
tar -xzf archive.tar.gz --strip-components=2 -C /tmp/restore/ home/bob/.config/

# Extraction par motif
tar -xzvf archive.tar --wildcards '*.conf'
```

> [!warning] `Not found in archive`
> Le chemin donné à l'extraction doit correspondre **exactement** à ce qu'affiche `tar -tf` (généralement sans `/` initial — tar retire le `/` de tête, d'où le message normal `Removing leading '/'`).

## Transfert via SSH sans fichier intermédiaire

En écrivant l'archive sur la sortie standard (`-f -`), on la pipe directement dans SSH — permissions, propriétaires, liens et dates sont préservés (voir [[Le shell & se connecter (SSH)]]).

```bash
# Archiver localement, stocker l'archive sur le serveur distant
tar -czf - /home/bob/projets/ | \
    ssh bob@serveur-backup "cat > /backup/projets-$(date +%F).tar.gz"

# Archiver et extraire à la volée sur la machine distante
tar -czf - /etc/ | ssh bob@serveur-backup "tar -xzf - -C /backup/etc/"

# Sens inverse : rapatrier une archive créée à distance (si la source manque d'espace disque)
ssh bob@serveur-source "tar -czf - /var/www/html/" > /backup/html-$(date +%F).tar.gz
```

## Vérifier une archive

```bash
# Test de lecture complet (décompresse tout le flux)
tar -tvf /var/backup/archive.tar.gz > /dev/null && echo "Archive OK"

# Comparer l'archive avec le système de fichiers réel
tar --compare -f sauvegarde.tar.gz -C /
```

> [!warning] Code retour dans un pipe
> Dans `tar -tvf archive.tar.gz | tail -5`, `$?` reflète le code de `tail` (souvent 0 même si tar a échoué). En Bash, utilisez `${PIPESTATUS[0]}` — voir [[Pipes, redirections & filtres]] et [[Scripter en Bash]]. Notez aussi que `--compare` ne se combine pas avec `-c`.

Pour une vérification robuste par empreinte, voir [[Vérifier l'intégrité d'un fichier (checksums)]].

## Modifier une archive et automatiser

```bash
# Ajouter / supprimer (archives NON compressées uniquement)
tar -rvf archive.tar nouveau.txt
tar --delete -f archive.tar ancien.txt

# Archiver les vieux logs et les supprimer dans la foulée
find /var/log -name "*.log" -mtime +7 | tar -czvf logs.tar.gz -T - --remove-files

# Sauvegarde datée dans cron (échapper les % !)
0 2 * * * tar -czf /backups/backup_$(date +\%Y\%m\%d).tar.gz /home/user/
```

> [!warning] `Cannot update compressed archives`
> `-r` (ajout) et `--delete` ne fonctionnent que sur des `.tar` bruts. Pour modifier un `.tar.gz` : décompresser, modifier, recompresser.

## Dépannage courant

| Symptôme | Cause | Correction |
|---|---|---|
| `Error is not recoverable` | Archive corrompue/tronquée | Tester avec `-tvf`, re-générer/re-transférer |
| `Removing leading '/'` | Chemins absolus dans l'archive | Normal ; extraire avec `-C /` ou `--strip-components` |
| `Unexpected EOF` | Archive tronquée | Les fichiers déjà lus sont extraits ; retransférer l'archive |
| Incrémental qui archive tout | `.snar` absent/corrompu | Supprimer le `.snar`, refaire une complète |
| `xz`/`zstd: command not found` | Codec non installé | `apt install xz-utils` / `apt install zstd` |
| Extraction qui s'arrête | Disque plein | `df -h`, libérer de l'espace |

## Points clés

- **`-f` doit toujours être la dernière option** du groupe, juste avant le nom de l'archive.
- **Toujours lister (`-tvf`) avant d'extraire** une archive inconnue — évite les tarbombs.
- **zstd est le meilleur compromis moderne** : compression proche de bzip2, vitesse proche de gzip.
- **`--listed-incremental` + fichier `.snar`** = sauvegardes incrémentales natives ; restaurer dans l'ordre chronologique.
- **`--exclude-from`** rend les exclusions maintenables et versionnables.
- **`tar -czf - … | ssh …`** transfère une arborescence complète sans fichier intermédiaire, permissions préservées.
- **Une archive compressée ne se modifie pas** (`-r`/`--delete` réservés aux `.tar` bruts).
- **Tester ses archives** (`tar -tvf` + checksum) avant d'en dépendre.

## Liens

- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- [[rsync (synchroniser)]] — synchronisation différentielle plutôt qu'archives complètes
- [[scp & sftp (copier via SSH)]] — transfert de fichiers uniques
- [[Vérifier l'intégrité d'un fichier (checksums)]] — valider les archives transférées
- [[Le shell & se connecter (SSH)]] · [[Pipes, redirections & filtres]] · [[Scripter en Bash]] · [[Naviguer & manipuler des fichiers]]
- Sources : [tar avancé — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/tar-avance/) · [référence tar](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/tar/)
