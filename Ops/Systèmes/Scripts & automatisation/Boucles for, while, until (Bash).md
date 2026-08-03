---
created: 03.08.2026 | 10:05
tags:
  - linux
  - bash
  - boucles
  - scripting
---
# Boucles for, while, until (Bash)

Trois boucles pour trois besoins : **`for`** parcourt une liste connue, **`while`** traite un flux de taille inconnue, **`until`** attend qu'une condition devienne vraie. Avec [[Conditions & tests (Bash)|les conditions]] et [[Variables & paramètres (Bash)|les variables]], c'est le cœur de tout [[Scripter en Bash|script Bash]].

## for — itérer sur une liste connue

```bash
# Liste littérale
for hote in 127.0.0.1 10.255.255.1; do
    if ping -c1 -W1 "$hote" >/dev/null 2>&1; then
        echo "$hote : joignable"
    fi
done

# Tableau (toujours cité !)
serveurs=("127.0.0.1" "10.255.255.1" "127.0.0.2")
for hote in "${serveurs[@]}"; do
    echo "$hote"
done

# Glob de fichiers
shopt -s nullglob            # sinon *.log sans correspondance itère sur la chaîne "*.log"
for f in *.log; do
    gzip "$f"
done

# Plage numérique (accolades) — pas de variable possible dans {1..$n} !
for i in {1..5}; do printf "%d " "$i"; done
for i in {0..20..5}; do echo "$i"; done      # avec un pas

# Style C — quand on a besoin d'une variable ou d'un index
for (( i=1; i<=5; i++ )); do
    printf "%d " "$i"
done
```

> [!warning] Jamais `for f in $(ls)`
> La sortie de `ls` subit word splitting et globbing : les noms avec espaces explosent. Utiliser directement le glob : `for f in *`.

## while — traiter un flux inconnu

### Lire un fichier ligne par ligne (forme canonique)

```bash
while IFS= read -r ligne; do
    printf "[%s]\n" "$ligne"
done < fichier
```

> [!tip] `IFS= read -r` : les deux options qui sauvent
> - **`IFS=`** (vide) préserve les espaces en début/fin de ligne.
> - **`-r`** empêche l'interprétation des backslashes.
> Sans elles, les lignes sont silencieusement altérées.

### Parser un CSV

```bash
{
    read -r _entete                          # sauter l'en-tête
    while IFS=, read -r nom ip role env; do  # découper sur la virgule
        [ "$env" = "prod" ] || continue
        printf "%-8s %-12s %s\n" "$nom" "$ip" "$role"
    done
} < parc.csv
```

### Boucler sur la sortie d'une commande — sans perdre ses variables

```bash
# Substitution de processus : la boucle reste dans le shell courant
while read -r unite _reste; do
    etat=$(systemctl is-active "$unite")
    printf "  %-24s %s\n" "$unite" "$etat"
done < <(systemctl list-units --type=service --state=running --no-legend)
```

> [!warning] Le piège du sous-shell
> `cmd | while read x; do ((n++)); done` exécute la boucle dans un **sous-shell** : les variables modifiées sont perdues à la sortie. Utiliser `done < <(cmd)` (substitution de processus) pour rester dans le shell courant.

### Compteur simple

```bash
compteur=1
while (( compteur <= 3 )); do
    echo "Itération $compteur"
    compteur=$((compteur + 1))
done
```

## until — attendre un événement

`until` boucle **tant que la condition est fausse** — idéal pour attendre qu'un service soit prêt :

```bash
# Attendre un port, avec garde-fou anti-boucle infinie
essais=0
until nc -z 127.0.0.1 5432 2>/dev/null; do
    essais=$((essais + 1))
    if (( essais >= 30 )); then
        echo "Échec après 30 tentatives" >&2
        exit 1
    fi
    sleep 2
done
```

## break & continue

```bash
# continue : sauter les lignes vides et les commentaires
while IFS= read -r ligne; do
    [[ -z "$ligne" ]] && continue
    [[ "$ligne" == \#* ]] && continue
    echo "$ligne"
done < config.conf

# break : sortir dès qu'on trouve
for item in "${items[@]}"; do
    if [[ "$item" == "FATAL"* ]]; then
        echo "Arrêt"
        break
    fi
done

# break 2 : sortir de DEUX boucles imbriquées d'un coup
for hote in 127.0.0.1 127.0.0.2; do
    for port in 9101 9102 9103; do
        if nc -z -w1 "$hote" "$port" 2>/dev/null; then
            echo "Trouvé sur $hote:$port"
            break 2
        fi
    done
done
```

## Pièges de production

| Problème | Mauvais code | Correctif |
|---|---|---|
| Word splitting / globbing | `for f in $(ls)` | `for f in *` |
| Glob vide pris littéralement | `for f in *.log` sans match | `shopt -s nullglob` |
| Variables perdues (sous-shell) | `cmd \| while read x` | `while read x ... < <(cmd)` |
| Espaces rognés | `while read ligne` | `while IFS= read -r ligne` |
| Backslashes mangés | `read` sans `-r` | `read -r` |
| Noms de fichiers hostiles (sauts de ligne) | `find \| while read f` | `find -print0 \| while IFS= read -r -d '' f` |
| Variable dans une accolade | `for i in {1..$n}` | `for (( i=1; i<=n; i++ ))` |

## Quand NE PAS boucler

```bash
# Inutile : la commande accepte plusieurs arguments
for f in *.conf; do chmod 644 "$f"; done
chmod 644 ./*.conf                              # équivalent, plus rapide

# Paralléliser plutôt que boucler séquentiellement
for f in *.log; do gzip -k "$f"; done           # un processus à la fois
printf '%s\0' ./*.log | xargs -0 -P 4 -n 1 gzip -k   # 4 compressions en parallèle
```

## Quelle boucle choisir ?

| Scénario | Forme |
|---|---|
| Liste connue d'éléments | `for item in "${tableau[@]}"` |
| Fichiers d'un répertoire | `for f in *.log` (+ `nullglob`) |
| Nombre fixe d'itérations | `for i in {1..10}` |
| Index / arithmétique / variable | `for (( i=0; i<n; i++ ))` |
| Fichier ligne par ligne | `while IFS= read -r` |
| Sortie d'une commande | `while ... done < <(cmd)` |
| Attendre un événement | `until condition` |

## Points clés

- **`for`** = liste connue ; **`while`** = flux inconnu ; **`until`** = attendre qu'une condition devienne vraie.
- Forme canonique de lecture : **`while IFS= read -r ligne; do ...; done < fichier`**.
- **`done < <(cmd)`** et non `cmd | while` : le pipe crée un sous-shell qui perd les variables.
- **`shopt -s nullglob`** pour éviter d'itérer sur un motif littéral sans correspondance.
- **`break [n]`** sort (de n boucles), **`continue`** passe à l'itération suivante.
- Toujours mettre un **garde-fou (timeout)** dans un `until`.
- Pas de boucle quand la commande accepte plusieurs arguments ou que **xargs -P** peut paralléliser.

## Liens

- [[Variables & paramètres (Bash)]] · [[Conditions & tests (Bash)]] · [[Fonctions (Bash)]]
- [[Scripter en Bash]] · [[Pipes, redirections & filtres]] · [[awk (traiter des colonnes)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Boucles Bash — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/scripts/boucles-bash/)
