---
created: 03.08.2026 | 10:35
tags:
  - linux
  - cli
  - texte
---
# sort, uniq & wc (trier, compter, dédoublonner)

Le trio de fin de [[Pipes, redirections & filtres|pipeline]] : **`sort`** ordonne, **`uniq`** dédoublonne/compte les répétitions, **`wc`** compte lignes/mots/octets. Ensemble ils répondent à la question la plus fréquente de l'admin : « quelles sont les N valeurs les plus fréquentes ? ».

## `sort` — trier

`sort` charge **toute** l'entrée avant d'écrire, et trie caractère par caractère selon la locale.

| Option | Effet |
|---|---|
| `-n` | tri **numérique** (sinon 10 < 2 !) |
| `-r` | ordre inverse (décroissant) |
| `-u` | trier **et** dédoublonner en une passe |
| `-k2` | trier sur la colonne 2 |
| `-t:` | délimiteur de champs (ici `:`) |
| `-V` | tri de **versions** (v1.9 avant v1.10) |
| `--stable` | conserver l'ordre initial des ex æquo |

```bash
sort noms.txt                        # alphabétique
sort -n tailles.txt                  # numérique
sort -t: -k3 -n /etc/passwd          # par UID (colonne 3, délim :, numérique)
sort -V versions.txt                 # 1.9 < 1.10 < 2.0
sort -u ips.txt                      # trié + sans doublons
```

> [!warning] Tri alphabétique vs numérique
> Sans `-n`, `10` passe **avant** `2` (comparaison caractère par caractère). C'est le piège central de sort — obligatoire dès qu'une colonne contient des nombres.

## `uniq` — dédoublonner et compter

> [!warning] uniq ne voit que les répétitions consécutives
> `uniq` compare chaque ligne à la **précédente** : sur des données non triées, les doublons éloignés passent au travers. **Toujours `sort` avant `uniq`.**

| Option | Effet |
|---|---|
| `-c` | préfixer chaque ligne de son **nombre d'occurrences** |
| `-d` | n'afficher que les lignes **dupliquées** |
| `-u` | n'afficher que les lignes **uniques** (vues une seule fois) |

```bash
sort ips.txt | uniq                  # dédoublonner
sort ips.txt | uniq -c               # compter les occurrences
sort ips.txt | uniq -d               # ne montrer que les doublons
```

## `wc` — compter

```bash
wc -l access.log                     # lignes
wc -w rapport.txt                    # mots
wc -c f.txt                          # octets
wc -m f.txt                          # caractères (Unicode)
grep -c "ERROR" app.log              # équivalent de grep ... | wc -l
```

> [!info] `-c` = octets, `-m` = caractères
> Sur de l'UTF-8 accentué, les deux diffèrent. Pour compter des lignes en pipe, `wc -l` est le compteur universel.

## Le pipeline universel « top N »

```bash
... | sort | uniq -c | sort -rn | head -10
```

1. `sort` regroupe les valeurs identiques ; 2. `uniq -c` les compte ; 3. `sort -rn` classe par fréquence décroissante ; 4. `head` garde le top.

```bash
# Top 10 des IP d'un log d'accès
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# Répartition des codes HTTP
awk '{print $9}' access.log | sort | uniq -c | sort -rn

# Connexions SSH établies par IP
ss -tn state established | awk 'NR>1 {print $4}' | cut -d: -f1 | sort | uniq -c | sort -rn
```

## `comm` — comparer deux listes triées

`comm f1 f2` sort **trois colonnes** : propre à f1, propre à f2, commun. `-1 -2 -3` suppriment la colonne correspondante.

```bash
# Paquets apparus entre deux snapshots (propre au fichier 2)
comm -13 <(sort avant.txt) <(sort apres.txt)
```

> [!warning] comm exige des entrées triées
> Comme `uniq`, `comm` suppose des fichiers **triés** — d'où le `<(sort …)` (substitution de processus, cf. [[Redirections avancées, xargs & parallel]]). Pour des différences ligne à ligne avec contexte, voir [[diff (comparer des fichiers)]].

## Points clés

- **`sort -n`** obligatoire pour du numérique (sinon 10 < 2) ; **`-t` + `-k`** pour trier sur une colonne ; **`-V`** pour des versions.
- **`uniq` ne dédoublonne que du trié** : le duo `sort | uniq` est indissociable ; `sort -u` fait les deux d'un coup.
- **`uniq -c`** compte, **`-d`** montre les doublons, **`-u`** les lignes uniques.
- Le pipeline **`sort | uniq -c | sort -rn | head`** = « top N » universel (IP, codes HTTP, erreurs…).
- **`wc -l`** compte les lignes en pipe ; `-c` = octets ≠ `-m` = caractères Unicode.
- **`comm -13 <(sort a) <(sort b)`** liste ce qui n'existe que dans b — parfait pour comparer deux états.

## Liens

- [[Pipes, redirections & filtres]] · [[awk (traiter des colonnes)]] · [[cut, tr & paste (transformer du texte)]] · [[diff (comparer des fichiers)]] · [[Expressions régulières (bases)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Trier et compter](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/trier-compter/)
