---
created: 03.08.2026 | 10:30
tags:
  - linux
  - cli
  - awk
  - filtres
---
# awk (traiter des colonnes)

`awk` est un **mini-langage de traitement de texte** orienté colonnes. Il se situe entre [[Rechercher (find, grep)|grep]] (filtrer des lignes) et un vrai script Python : dès qu'il faut **raisonner par champ** (colonnes), **calculer** ou **agréger**, c'est l'outil qu'il faut. Il s'insère naturellement dans les [[Pipes, redirections & filtres|pipes]].

## Le modèle mental : motif → action

Un programme awk est une suite de règles appliquées **ligne par ligne** :

```bash
awk 'motif { action }' fichier
```

- **motif omis** → l'action s'applique à *toutes* les lignes ;
- **action omise** → la ligne qui matche est affichée telle quelle.

Chaque ligne (un **enregistrement**) est automatiquement découpée en **champs** — par défaut sur les espaces/tabulations (une suite d'espaces compte pour un seul séparateur, contrairement à `cut`).

## Les champs & variables automatiques

| Variable | Rôle |
|---|---|
| `$0` | la ligne entière |
| `$1`, `$2`, … | le 1er, 2e… champ |
| `$NF` | le **dernier** champ (NF = nombre de champs) |
| `NF` | nombre de champs de la ligne courante |
| `NR` | numéro de la ligne courante (global, tous fichiers confondus) |
| `FNR` | numéro de ligne **dans le fichier courant** (repart à 1 à chaque fichier) |

```bash
# Numéro de ligne, IP (champ 1) et code HTTP (champ 9) d'un access.log
awk '{print NR, $1, $9}' access.log
```

> [!tip] `$1` n'est pas la variable shell
> Dans `awk '...'`, les **guillemets simples** sont obligatoires : ils empêchent le shell d'interpréter `$1` (qui serait sinon le 1er argument du script shell). Règle : programme awk **toujours entre `'...'`**.

## Changer le séparateur : `-F`

Par défaut awk coupe sur les espaces. Pour des fichiers structurés autrement, on passe le séparateur avec `-F` (**avant** le programme) :

```bash
# /etc/passwd est séparé par ':' → login (champ 1) et shell (champ 7)
awk -F: '{print $1, $7}' /etc/passwd

# CSV : sauter l'en-tête (NR > 1) et calculer quantité × prix
awk -F, 'NR > 1 {print $1, $3*$4}' ventes.csv
```

## Filtrer avec des conditions

Le **motif** peut être n'importe quelle condition :

```bash
# Numérique : les requêtes en erreur (code HTTP ≥ 400)
awk '$9 >= 400 {print $1, $9, $7}' access.log

# Égalité de chaîne stricte (==)
awk '$6 == "\"POST" {print $1, $7, $9}' access.log

# Regex sur un champ : ~ (matche) et !~ (ne matche pas)
awk '$1 ~ /^192\.168\./ {print $1, $9}' access.log
awk '$3 !~ /alice/ {print $1, $3, $9}' access.log
```

> [!info] Trois familles de conditions
> **Numériques** (`>`, `>=`, `==`…), **chaînes** (`==` strict), **regex** avec `~` / `!~` contre un motif `/…/`. awk convertit silencieusement chaîne ↔ nombre selon le contexte — pas d'erreur de type.

## `BEGIN` et `END` — avant / après les données

- `BEGIN { … }` s'exécute **avant la première ligne** (initialisation, en-têtes) ;
- `END { … }` s'exécute **après la dernière** (totaux, synthèse).

On **accumule** dans des variables pendant la lecture, on **affiche** à la fin :

```bash
awk -F, 'NR == 1 { next }          # sauter l'\''en-tête
{
  total += $3 * $4                 # accumulation
  lignes++
}
END {
  print "Lignes traitées :", lignes
  print "Chiffre d'\''affaires total :", total, "€"
}' ventes.csv
```

> Les variables awk n'ont pas besoin d'être déclarées : une variable numérique inconnue **vaut 0** — `total += …` marche du premier coup.

## Les tableaux associatifs — compter & agréger

Les tableaux awk sont indexés par des **clés texte** (pas des indices numériques). Le motif à connaître par cœur : `tableau[$clé]++`.

```bash
# Combien de fois chaque code HTTP apparaît ?
awk '{codes[$9]++} END {for (c in codes) print c, codes[c]}' access.log | sort
```

Plus élaboré — synthèse **par IP** : nombre total de requêtes et nombre d'erreurs :

```bash
awk '{ip[$1]++; if ($9 >= 400) err[$1]++}
END {
  for (i in ip) printf "%-16s %6d %6d\n", i, ip[i], err[i]+0
}' access.log | sort -k2 -rn
```

> [!warning] Deux pièges des tableaux
> 1. **Ordre non garanti** : `for (clé in tableau)` parcourt dans un ordre arbitraire → trier **après**, avec `| sort`.
> 2. **Clé absente** : lire `err[i]` crée la clé avec une valeur vide ; l'astuce `err[i]+0` force l'affichage de `0` au lieu d'une chaîne vide.

## `printf` — sortie formatée

`print` colle les champs avec des espaces ; `printf` contrôle **l'alignement** et le format (comme en C) :

```bash
awk -F, 'NR > 1 {printf "%-10s %-6s %6d €\n", $1, $2, $3*$4}' ventes.csv
```

| Format | Effet |
|---|---|
| `%-10s` | chaîne sur 10 caractères, alignée à **gauche** |
| `%10s` | chaîne alignée à **droite** |
| `%6d` | entier sur 6 caractères |
| `%.2f` | flottant à 2 décimales |

> [!tip] `printf` n'ajoute PAS de retour à la ligne
> Contrairement à `print`, il faut terminer soi-même par `\n` — l'oubli classique qui colle tout sur une ligne.

## awk vs grep vs cut vs sed

| Besoin | Outil |
|---|---|
| Filtrer des lignes par **texte/motif** | `grep` |
| Extraire des **colonnes fixes**, sans calcul | `cut` |
| **Transformer** du texte (rechercher-remplacer) | `sed` |
| Raisonner **par champ**, filtrer + **calculer** + **agréger** | `awk` |

> Si la tâche devient vraiment complexe (logique métier, structures imbriquées), on passe à Python. awk brille sur le **one-liner d'analyse** : logs, CSV, sorties de commandes.

## Pièges courants (récap)

- **Guillemets** : programme awk toujours entre `'...'` (sinon le shell mange `$1`).
- **`printf` sans `\n`** : sortie collée sur une ligne.
- **Clés implicites** : lire une clé absente la crée → `+0` pour forcer un zéro numérique.
- **Ordre des tableaux** non garanti → `| sort` après le `END`.
- **`NR` vs `FNR`** avec plusieurs fichiers : `NR` est global, `FNR` repart à 1 par fichier.
- Pour aller plus loin : variables internes avancées (`OFMT`, `CONVFMT`), fonctions intégrées, `getline` → voir une référence awk complète.

## Points clés

- awk = suite de règles **`motif { action }`** appliquées ligne par ligne ; motif omis = toutes les lignes.
- Champs automatiques : **`$1`…`$NF`**, ligne entière **`$0`**, compteurs **`NR`/`NF`** ; séparateur custom avec **`-F`**.
- Conditions : numériques (`$9 >= 400`), chaînes (`==`), regex (**`~` / `!~`**).
- **`BEGIN`/`END`** + variables accumulées = totaux et synthèses.
- **Tableaux associatifs** (`t[$1]++`) = compter/agréger par clé — LE réflexe d'analyse de logs.
- **`printf`** (`%-10s`, `%6d`, `%.2f`) pour une sortie alignée.

## Liens

- [[Pipes, redirections & filtres]] · [[Rechercher (find, grep)]]
- [[Scripter en Bash]] · [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [awk — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/awk/)
