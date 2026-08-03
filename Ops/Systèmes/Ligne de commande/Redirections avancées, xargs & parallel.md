---
created: 03.08.2026 | 13:20
tags:
  - linux
  - cli
  - bash
  - xargs
---
# Redirections avancées, xargs & parallel

Au-delà des [[Pipes, redirections & filtres|redirections de base]] : les **here-docs** injectent du texte multi-lignes, la **substitution de processus** `<(cmd)` fait passer une commande pour un fichier, **`xargs`** transforme un flux en arguments, et **GNU `parallel`** distribue le travail sur plusieurs cœurs. Des briques essentielles pour [[Scripter en Bash|scripter]].

## Here-docs : du texte multi-lignes sans fichier temporaire

```bash
# Avec interpolation : $VAR et $(cmd) sont développés
cat > /etc/motd << EOF
Serveur : $(hostname)
Admin   : $USER
EOF

# SANS interpolation (marqueur quoté) : texte littéral — pour générer des scripts/templates
cat > script.sh << 'EOF'
echo "$HOME ne sera PAS développé ici"
EOF

# <<- : ignore les TABULATIONS de tête (indentation dans une fonction)
# Here-string : une seule ligne
wc -w <<< "une seule ligne de texte"
```

> [!warning] Le marqueur de fin
> `EOF` doit être **seul sur sa ligne, sans espace devant** (seules les tabulations passent, et uniquement avec `<<-`). Un here-doc « qui ne se ferme jamais » vient presque toujours de là. Et `<< 'EOF'` vs `<< EOF` change tout : quoté = littéral, non quoté = variables développées.

Usages : alimenter une conf, créer un fichier, passer du SQL à un client, fournir une liste de paquets à un gestionnaire.

## Substitution de processus : `<(commande)`

La sortie d'une commande devient un « fichier » virtuel (`/dev/fd/N`) — parfait pour les outils qui exigent des fichiers.

```bash
diff <(ls /etc/*.conf | sort) <(ls /backup/etc/*.conf | sort)   # comparer 2 sorties
comm -13 <(sort avant.txt) <(sort apres.txt)                    # listes triées à la volée
wc -l < <(grep "ERROR" app.log)
```

> [!warning] Bash/Zsh uniquement
> `<(…)` n'existe pas en POSIX `sh` : un script qui l'utilise doit commencer par `#!/bin/bash`.

## `xargs` — transformer un flux en arguments

`xargs` lit stdin, regroupe les éléments en **lots** et les passe en arguments à une commande — en respectant les limites système (« argument list too long ») et bien plus vite qu'une boucle shell (gains mesurés de 20 à 90×).

| Option | Effet |
|---|---|
| `-n N` | max N arguments par exécution |
| `-L N` | max N lignes par exécution |
| `-I {}` | placer l'argument **où l'on veut** dans la commande (1 par appel) |
| `-0` | séparateur NUL (avec `find -print0`) |
| `-P N` | **paralléliser** sur N processus |
| `-r` | ne rien exécuter si l'entrée est vide |
| `-p` | demander confirmation avant chaque exécution |
| `-t` | afficher la commande avant de l'exécuter |
| `-d X` / `-a f` | séparateur personnalisé / lire depuis un fichier |

```bash
find /tmp -name "*.tmp" -print0 | xargs -0 rm            # le motif SÛR (espaces ok)
find . -name "*.txt" -print0 | xargs -0 wc -l
cat urls.txt | xargs -n1 -P4 wget -q                     # 4 téléchargements en parallèle
find . -name "*.log" | xargs -r -I {} mv {} archive/     # -I : placer {} ; -r : rien si vide
grep -rl 'old' /etc/ | xargs sed -i 's/old/new/g'        # cf. rechercher-remplacer
```

> [!warning] Pièges xargs
> - **Espaces dans les noms** : sans `-print0 | xargs -0`, un fichier `mon rapport.txt` devient deux arguments.
> - **Entrée vide** : sans `-r`, la commande s'exécute quand même une fois.
> - **`{}` sans `-I`** ne fonctionne pas — le placeholder n'existe qu'avec `-I {}`.
> - **Destructif ?** Tester d'abord avec `xargs echo cmd`, puis `xargs -p cmd`, puis la vraie commande.
> - **`-P`** entremêle les lignes de sortie des jobs concurrents.

## GNU `parallel` — le parallélisme sérieux

`parallel` maintient une file de N jobs simultanés : dès qu'un job finit, le suivant démarre. Plus riche que `xargs -P` (progression, ordre, erreurs, SSH), mais pas préinstallé.

```bash
parallel gzip {} ::: *.log                    # arguments inline (:::)
parallel -a fichiers.txt gzip {}              # ou :::: fichier
find . -name "*.jpg" -print0 | parallel --null convert {} {.}.png   # motif sûr
```

| Placeholder | Rend |
|---|---|
| `{}` | l'argument complet (`/path/photo.jpg`) |
| `{.}` | sans extension (`/path/photo`) |
| `{/}` | nom de fichier seul (`photo.jpg`) |
| `{//}` | répertoire (`/path`) |
| `{/.}` | nom sans extension (`photo`) |
| `{#}` | numéro de job (1, 2, 3…) |

| Option | Effet |
|---|---|
| `-j N` | limiter à N jobs simultanés |
| `--dry-run` | afficher les commandes **sans exécuter** |
| `--bar` / `--eta` | barre de progression / temps restant |
| `-k` | conserver l'**ordre** des sorties |
| `--line-buffer` | éviter les sorties entremêlées |
| `--halt now,fail=1` | tout stopper à la première erreur |
| `--null` | entrées séparées par NUL |
| `--colsep ','` | traiter des colonnes CSV (`{1}`, `{2}`…) |
| `-S srv1,srv2` | exécuter sur des serveurs **distants** (SSH par clé) |

```bash
parallel --dry-run rm {} ::: *.bak            # TOUJOURS simuler avant un rm/mv
parallel -j4 --bar --eta gzip {} ::: *.log
parallel --colsep ',' cp {1} {2} :::: batch.csv
parallel -S web1,web2,web3 'systemctl restart nginx' ::: 1
```

> [!warning] Pièges parallel
> - **`--dry-run` d'abord** pour tout `rm`/`mv` — aucune annulation possible.
> - Un `-j` trop haut **sature** CPU/RAM/IO/réseau : dimensionner sur le goulot réel.
> - Écritures concurrentes vers un même fichier = corruption ; rediriger chaque job séparément.
> - Sortie dans le désordre par défaut : `-k` si l'ordre compte, `--line-buffer` contre l'entremêlement.
> - Exécution distante : nécessite l'authentification **par clé** (`ssh-copy-id` au préalable).
> - Quoting différent du shell : privilégier les guillemets simples pour les littéraux.

## xargs ou parallel ?

| Critère | xargs | parallel |
|---|---|---|
| Disponibilité | partout, préinstallé | à installer |
| Parallélisme | basique (`-P`) | file de jobs, progression, ordre, erreurs |
| Distant (SSH) | non | oui (`-S`) |
| Choix | compatibilité universelle | batchs lourds où la perf compte |

## Points clés

- **Here-doc** : `<< EOF` interpole, `<< 'EOF'` est littéral, `<<-` tolère les tabulations ; le marqueur final doit être **seul et sans espace**.
- **`<(cmd)`** transforme une sortie en fichier virtuel — `diff`/`comm` sans fichiers temporaires ; **Bash uniquement**.
- **`xargs`** groupe stdin en arguments : le motif sûr est **`find … -print0 | xargs -0 …`** ; `-r` (vide), `-I {}` (position), `-P` (parallèle).
- Séquence de test xargs : **`echo` → `-p` → exécution réelle** ; jamais de `rm` à l'aveugle.
- **`parallel`** = file de N jobs (`-j`), placeholders (`{.}`, `{/}`…), `--dry-run`, `--bar`, `-k`, `--halt`, exécution multi-serveurs (`-S`).
- xargs pour la **portabilité**, parallel pour la **performance** et le contrôle.

## Liens

- [[Pipes, redirections & filtres]] · [[Scripter en Bash]] · [[Rechercher (find, grep)]] · [[Rechercher-remplacer dans des fichiers]] · [[diff (comparer des fichiers)]] · [[sort, uniq & wc (trier, compter, dédoublonner)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Redirections avancées](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/redirections-avancees/) · [xargs — référence](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/xargs/) · [parallel — référence](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/parallel/)
