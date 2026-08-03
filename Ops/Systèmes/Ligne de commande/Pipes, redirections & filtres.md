---
created: 24.06.2026 | 11:30
tags:
  - linux
  - cli
  - pipes
  - redirections
---
# Pipes, redirections & filtres

C'est **l'âme d'Unix** : des [[Qu'est-ce que Linux|petits outils combinables]]. Chaque commande fait une chose ; on les **branche** ensemble pour résoudre des problèmes complexes.

## Les 3 flux standard

Toute commande a trois canaux :

| Flux | Numéro | Rôle |
|---|---|---|
| **stdin** | 0 | l'entrée (clavier par défaut) |
| **stdout** | 1 | la sortie normale (écran par défaut) |
| **stderr** | 2 | les **erreurs** (écran aussi, mais séparé) |

> Distinguer stdout (1) et stderr (2) est crucial : ça permet de **séparer** les résultats des erreurs (rediriger l'un sans l'autre).

## Le pipe `|` — enchaîner les commandes

Le <mark style="background: #ADCCFFA6;">pipe</mark> `|` envoie la **sortie** d'une commande dans l'**entrée** de la suivante. C'est LE mécanisme qui rend le shell puissant.

```bash
ls -l | grep ".txt"              # filtrer la liste
cat acces.log | grep "404" | wc -l    # compter les erreurs 404
ps aux | grep nginx              # trouver un processus
history | grep ssh               # retrouver une commande passée
```

```
commande A  ──(stdout)──►  | ──(stdin)──►  commande B  ──►  ...
```

## Les redirections — vers/depuis des fichiers

```bash
commande > fichier        # rediriger stdout vers un fichier (ÉCRASE)
commande >> fichier       # AJOUTER à la fin (n'écrase pas)
commande < fichier        # lire stdin depuis un fichier
commande 2> erreurs.log   # rediriger STDERR (les erreurs)
commande > out.log 2>&1   # stdout ET stderr dans le même fichier
commande &> tout.log      # idem, raccourci
commande 2>/dev/null      # JETER les erreurs (/dev/null = la poubelle)
```

> [!tip] `> ` écrase, `>>` ajoute
> `>` **remplace** tout le contenu du fichier (attention !) ; `>>` **ajoute** à la fin. `2>/dev/null` est très courant pour **masquer les erreurs** d'une commande.

## `tee` — voir ET enregistrer

```bash
commande | tee sortie.log         # affiche à l'écran ET écrit dans le fichier
commande | tee -a sortie.log      # -a = ajouter
```

## Les filtres essentiels (à combiner en pipe)

| Filtre | Rôle |
|---|---|
| **`grep`** | garder les lignes qui matchent → [[Rechercher (find, grep)]] |
| **`sort`** | trier (`-n` numérique, `-r` inverse) |
| **`uniq`** | dédoublonner les lignes adjacentes (souvent après `sort`) |
| **`wc`** | compter (`-l` lignes, `-w` mots) |
| **`cut`** | extraire des colonnes (`-d',' -f1`) |
| **`head`/`tail`** | début / fin |
| **`tr`** | transformer/supprimer des caractères |
| **`sed`** | éditer un flux (rechercher-remplacer) |
| **`awk`** | traiter des colonnes / calculer / agréger → [[awk (traiter des colonnes)]] |

## Exemples qui composent tout

```bash
# Top 5 des IP les plus présentes dans un log d'accès
cat acces.log | cut -d' ' -f1 | sort | uniq -c | sort -rn | head -5

# Les 10 plus gros fichiers du dossier courant
du -ah . | sort -rh | head -10

# Remplacer du texte dans un flux
cat config.txt | sed 's/ancien/nouveau/g'

# Extraire la 2e colonne d'un CSV
cut -d',' -f2 data.csv | sort | uniq
```

> [!tip] La recette mentale
> Pense « **produire → filtrer → trier → compter/formater** ». L'exemple `cut | sort | uniq -c | sort -rn | head` (compter et classer des occurrences) est un schéma qu'on réutilise sans cesse en analyse de logs.

## `xargs` — passer une liste en arguments

Certaines commandes ne lisent pas stdin : `xargs` transforme un flux en **arguments**.

```bash
find . -name "*.log" | xargs rm           # supprimer tous les .log trouvés
find . -name "*.py" | xargs grep "TODO"   # chercher dans ces fichiers
```

## Points clés

- 3 flux : **stdin (0)**, **stdout (1)**, **stderr (2)** — séparer résultats et erreurs.
- **Pipe `|`** : sortie d'une commande → entrée de la suivante (cœur d'Unix).
- Redirections : **`>`** (écrase), **`>>`** (ajoute), `2>` (erreurs), `2>&1`/`&>` (tout), `2>/dev/null` (jeter).
- Filtres combinables : `grep`, `sort`, `uniq`, `wc`, `cut`, `sed`, `awk` ; `tee` (voir+enregistrer), `xargs` (flux→arguments).
- Schéma type : **produire → filtrer → trier → compter**.

## Liens

- [[Rechercher (find, grep)]] · [[awk (traiter des colonnes)]] · [[Naviguer & manipuler des fichiers]] · [[Qu'est-ce que Linux]]
- [[Éditer un fichier (vi & nano)]] · [[🐧 Systèmes Linux (MOC)]]
