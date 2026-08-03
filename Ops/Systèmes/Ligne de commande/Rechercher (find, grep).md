---
created: 24.06.2026 | 11:30
tags:
  - linux
  - cli
  - find
  - grep
---
# Rechercher (find, grep)

Deux recherches différentes : **`find`** trouve des **fichiers** (par nom/taille/date) ; **`grep`** trouve du **texte** *dans* les fichiers. À ne pas confondre.

## `grep` — chercher du texte dans des fichiers

```bash
grep "erreur" fichier.log            # lignes contenant "erreur"
grep -i "erreur" fichier.log         # insensible à la casse
grep -r "TODO" .                     # RÉCURSIF dans tous les fichiers du dossier
grep -n "erreur" fichier.log         # + numéro de ligne
grep -v "info" fichier.log           # INVERSE : lignes NE contenant PAS "info"
grep -c "erreur" fichier.log         # COMPTER les occurrences
grep -E "erreur|warning" fichier.log # regex étendue (OU)
grep -w "port" f.conf                # mot ENTIER (sinon matche import, export…)
grep -o "[0-9]*" f.log               # n'afficher QUE la portion qui matche
grep -C 3 "ERROR" app.log            # 3 lignes de CONTEXTE autour (-A après, -B avant)
grep -r "TODO" --exclude-dir=node_modules .   # récursif en excluant un dossier
```

| Option | Effet |
|---|---|
| `-i` | ignore la casse |
| `-r` | récursif (dans une arborescence) |
| `-n` | numéro de ligne |
| `-v` | inverser (ce qui **ne** correspond pas) |
| `-c` | compter (les **lignes**, pas les occurrences !) |
| `-E` | regex étendue ([[Expressions régulières (bases)]]) |
| `-l` | juste les **noms** de fichiers qui matchent |
| `-w` | mot entier (évite les matchs partiels) |
| `-o` | seulement la portion qui matche (extraction) |
| `-A/-B/-C N` | N lignes de contexte après / avant / autour |
| `-F` | motif **littéral** (pas une regex) |
| `-a` | forcer le mode texte sur un fichier binaire |
| `--exclude-dir` | exclure des dossiers en récursif |

> [!tip] grep brille en pipe
> `grep` est l'outil roi des [[Pipes, redirections & filtres|pipes]] : `ss -tulnp | grep 443`, `ps aux | grep nginx`, `journalctl | grep -i error`. Il **filtre** la sortie d'une autre commande. Ses motifs sont des [[Expressions régulières (bases)|regex]] (`-E` pour la version étendue).

> [!warning] Pièges grep
> - **Toujours quoter le motif** : sans guillemets, le shell développe `* ? |` avant que grep ne les voie.
> - **`ps aux | grep nginx` s'attrape lui-même** : ajouter `| grep -v grep`.
> - **`-c` compte des lignes**, pas des occurrences — pour les occurrences réelles : `grep -o "mot" f | wc -l`.
> - Sans `-w`, `port` matche aussi `import`/`export` ; sans `-E`, `| + ?` sont littéraux en BRE.
> - Suivre un flux en direct (`tail -f | grep`) : ajouter `--line-buffered` (voir [[Suivre un log en temps réel (tail -f, less +F)]]).

## `find` — chercher des fichiers

`find <où> <critères> <action>` parcourt une arborescence — **l'ordre compte** : chemin → filtres → actions.

```bash
find . -name "*.log"                 # par NOM (dans le dossier courant)
find /etc -iname "*ssh*"             # -iname = insensible à la casse
find . -type d -name "test"          # seulement les dossiers (-type f = fichiers)
find /var/log -size +100M            # fichiers > 100 Mo
find . -mtime -7                     # modifiés il y a MOINS de 7 jours (-mtime +7 : PLUS de 7 j)
find /tmp -mmin -60                  # modifiés il y a moins de 60 MINUTES
find . -maxdepth 2 -name "*.conf"    # limiter la profondeur de descente
find . -type f -empty               # fichiers vides
find . -newer backup.tar             # plus récents qu'un fichier de référence
find . -name "*.tmp" -delete         # trouver ET supprimer
find . -name "*.py" -exec wc -l {} \;   # exécuter une commande PAR fichier (lent)
find . -name "*.log" -exec ls -lh {} +  # {} + : par LOTS (bien plus rapide)
find . -name "*.tmp" -print0 | xargs -0 rm -f   # sûr avec espaces dans les noms
```

| Critère | Filtre |
|---|---|
| `-name` / `-iname` | par nom (`-i` = casse ignorée) — **toujours quoter le motif** |
| `-type f` / `-type d` / `-type l` | fichier / dossier / lien symbolique |
| `-size +100M` / `-size -1k` | par taille (arrondie à l'unité supérieure) |
| `-mtime -7` / `-mmin -60` | par date de modification (jours / minutes) |
| `-user nicolas` / `-group www-data` | par propriétaire / groupe |
| `-perm 644` / `-perm -4000` | par permissions (SUID, etc.) |
| `-empty` | fichiers/dossiers vides |
| `-newer FICHIER` | plus récent qu'une référence |
| `-maxdepth N` / `-xdev` | limiter la profondeur / rester sur le même filesystem |

**Combiner les critères** : le ET est implicite ; OU = `-o` avec parenthèses échappées ; NON = `!`.

```bash
find . \( -name "*.jpg" -o -name "*.png" \)           # OU
find . ! -name "*.bak"                                 # NON
find . -path "./node_modules" -prune -o -name "*.js" -print   # exclure un dossier
```

> `-exec ... {} \;` exécute une commande **par** fichier ; `-exec ... {} +` groupe en **lots** (beaucoup plus rapide). Pour de gros volumes ou des noms à espaces : `-print0 | xargs -0` (voir [[Redirections avancées, xargs & parallel]]).

> [!warning] Pièges find
> - **L'ordre des arguments compte** : `find /tmp -delete -name "*.tmp"` supprime **tout** /tmp (l'action arrive avant le filtre !). Toujours tester avec `-print` avant `-delete`.
> - **Quoter les motifs** (`-name '*.log'`), sinon le shell les développe avant find.
> - `-mtime` = modification du **contenu** ; `-ctime` = métadonnées ; `-atime` = dernier accès.
> - Sans parenthèses, le ET est prioritaire sur le OU (`-o`).
>
> Audits sécurité classiques : `find / -perm -4000 -type f 2>/dev/null` (SUID), `find /home -type f -perm 0777` (world-writable), `find / -uid 1005 2>/dev/null` (fichiers orphelins d'un utilisateur supprimé).

## find ou grep : lequel ?

| Question | Outil |
|---|---|
| « Où est le fichier nommé X ? » | **find** |
| « Quels fichiers **contiennent** le mot X ? » | **grep -r** |
| Combiner (chercher du texte dans certains fichiers) | `find ... -exec grep ...` ou un pipe |

## Trouver une commande / un binaire

```bash
which python            # chemin de l'exécutable utilisé
type ll                 # est-ce un alias, une fonction, un binaire ?
locate fichier.conf     # recherche RAPIDE via un index (updatedb) — si installé
```

> `which`/`type` localisent une **commande** ; `find`/`locate` localisent des **fichiers**. `locate` est instantané (base d'index) mais peut être obsolète ; `find` est toujours à jour mais parcourt en direct.

## Points clés

- **`grep`** = chercher du **texte** dans des fichiers ; clés `-i -r -n -v -c -E`, plus `-w` (mot entier), `-o` (extraction), `-A/-B/-C` (contexte), `-F` (littéral). Roi des **pipes** (filtrer une sortie).
- **Toujours quoter** motifs grep et `-name` de find, sinon le shell les développe avant l'outil.
- **`find`** = chercher des **fichiers** par `-name`/`-type`/`-size`/`-mtime`/`-mmin`/`-perm`, avec `-exec`/`-delete` — et **`{} +`** (lots) plutôt que `{} \;` sur de gros volumes.
- **Ordre find** : chemin → filtres → actions ; tester avec `-print` avant `-delete`. Noms à espaces : `-print0 | xargs -0`.
- find (fichiers) ≠ grep (texte dans les fichiers) ; on les **combine** au besoin (`grep -rl … | xargs sed -i …`).
- `which`/`type` pour localiser une **commande** ; `locate` (indexé, rapide) vs `find` (live, à jour).
- Les motifs de `grep` sont des [[Expressions régulières (bases)|regex]].

## Liens

- [[Naviguer & manipuler des fichiers]] · [[Pipes, redirections & filtres]] · [[Expressions régulières (bases)]] · [[Rechercher-remplacer dans des fichiers]] · [[Redirections avancées, xargs & parallel]] · [[Suivre un log en temps réel (tail -f, less +F)]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [grep — référence](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/grep/) · [find — référence](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/find/)
