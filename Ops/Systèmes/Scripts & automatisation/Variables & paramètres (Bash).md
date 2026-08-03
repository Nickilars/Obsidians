---
created: 03.08.2026 | 09:15
tags:
  - linux
  - bash
  - variables
  - scripting
---
# Variables & paramètres (Bash)

Les variables sont la brique de base de tout [[Scripter en Bash|script Bash]] : elles stockent des valeurs, capturent la sortie de commandes et paramètrent le comportement d'un script. Cette note couvre la déclaration, les variables spéciales, l'expansion de paramètres et les tableaux — le tout avec la règle d'or : **toujours citer** `"$var"`.

## Déclarer et utiliser une variable

```bash
nom="Alice"                    # PAS d'espaces autour du = (sinon Bash croit à une commande)
age=30
chemin="/var/log/nginx"

echo "Bonjour $nom"            # guillemets doubles : la variable est développée
echo 'Bonjour $nom'            # guillemets simples : $nom reste littéral
echo "${nom}_backup"           # ${} obligatoire quand du texte colle à la variable
```

> [!warning] La règle de survie : `"$var"` toujours entre guillemets
> Sans guillemets, une valeur contenant des espaces est **découpée en plusieurs mots** (word splitting) et les caractères `*?` déclenchent le globbing. `mv $src $dst` sur « mon fichier.txt » manipule deux arguments au lieu d'un.

## Substitution de commande

```bash
date_iso=$(date '+%Y-%m-%d')        # capture la sortie d'une commande
nb_fichiers=$(ls /etc | wc -l)
```

> [!tip] `$( )` plutôt que les backticks
> La forme moderne `$(cmd)` s'imbrique proprement (`$(dirname "$(readlink -f "$0")")`) alors que les backticks `` `cmd` `` deviennent vite illisibles.

## Variables spéciales & paramètres positionnels

| Variable | Signification |
|---|---|
| `$0` | nom du script |
| `$1` … `$9` | arguments positionnels |
| `$#` | nombre d'arguments |
| `"$@"` | tous les arguments, **liste** préservant les espaces |
| `$*` | tous les arguments, **chaîne** fusionnée |
| `$?` | code retour de la dernière commande |
| `$$` | PID du processus courant |
| `$!` | PID du dernier processus en arrière-plan |

> [!warning] `"$@"` vs `$*`
> Pour transmettre des arguments à une autre commande ou une [[Fonctions (Bash)|fonction]], utiliser **`"$@"`** (avec guillemets) : chaque argument reste un mot distinct même s'il contient des espaces. `$*` fusionne tout en une seule chaîne.

> [!info] `$?` s'efface vite
> Le code retour `$?` doit être lu **immédiatement** après la commande : toute commande suivante (même un `echo`) l'écrase.

## Arithmétique entière

```bash
echo "$((a + b))"        # addition
echo "$((a / b))"        # division ENTIÈRE (pas de flottants en Bash)
echo "$((a % b))"        # modulo
echo "$((a ** b))"       # puissance
compteur=$((compteur + 1))   # forme d'incrément sûre
```

> [!warning] `((compteur++))` + `set -e` = script qui meurt
> `(( expr ))` retourne un code d'échec quand le résultat vaut 0 : le post-incrément `((n++))` avec `n=0` tue un script en mode strict. Préférer `n=$((n + 1))` — détails dans [[Scripts robustes (set -euo pipefail, trap)]].

## Expansion de paramètres

### Valeurs par défaut

| Syntaxe | Effet |
|---|---|
| `${var:-defaut}` | retourne `defaut` si var vide/non définie (sans l'affecter) |
| `${var:=defaut}` | **affecte** et retourne `defaut` |
| `${var:+valeur}` | retourne `valeur` seulement si var définie et non vide |
| `${var:?message}` | stoppe avec `message` si var vide/non définie |

```bash
# script configurable par variables d'environnement, avec des défauts sains
DEST=${DEST:-"/tmp/backup"}
KEEP=${KEEP:-7}
LOG=${LOG:-"/var/log/backup.log"}
```

### Manipulation de chaînes

```bash
chemin="/var/log/nginx/access.log"
echo "${#chemin}"              # longueur de la chaîne
echo "${chemin^^}"             # tout en MAJUSCULES
echo "${chemin,,}"             # tout en minuscules
echo "${chemin##*/}"           # supprime le plus long préfixe */  → access.log (basename)
echo "${chemin%/*}"            # supprime le suffixe /*            → répertoire (dirname)
echo "${chemin##*.}"           # extension                          → log
echo "${chemin/nginx/apache}"  # remplace la 1re occurrence
echo "${chemin//log/journal}"  # remplace TOUTES les occurrences
```

## Tableaux indexés

```bash
serveurs=("web01" "web02" "db01")
echo "${serveurs[0]}"          # premier élément
echo "${serveurs[-1]}"         # dernier élément
echo "${#serveurs[@]}"         # nombre d'éléments
echo "${serveurs[@]:1:2}"      # tranche : 2 éléments à partir de l'index 1
serveurs+=("monitor01")        # ajouter un élément

for s in "${serveurs[@]}"; do  # toujours "${tableau[@]}" entre guillemets !
    echo "$s"
done
```

## Tableaux associatifs (Bash 4+)

```bash
declare -A ports               # déclaration obligatoire
ports["ssh"]=22
ports["http"]=80
echo "${ports[ssh]}"           # 22
echo "${!ports[@]}"            # toutes les CLÉS
echo "${ports[@]}"             # toutes les VALEURS

for service in "${!ports[@]}"; do
    echo "$service → ${ports[$service]}"
done
```

> [!info] Vérifier la version
> Les tableaux associatifs exigent **Bash ≥ 4.0** (`bash --version`) — attention notamment au Bash 3.2 livré par défaut sur macOS.

## Portée : export & local

```bash
export LANG=fr_FR.UTF-8        # visible par les processus ENFANTS
bash -c 'echo $LANG'           # la variable est transmise

ma_fonction() {
    local interne="valeur"     # limitée à la fonction (cf. [[Fonctions (Bash)]])
    GLOBALE="modifiée"         # sans local → portée globale !
}
```

## Pièges & dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Variable vide / `command not found` | espaces autour du `=` | `var=valeur` sans espaces |
| `unbound variable` | var non initialisée + `set -u` | initialiser ou `${var:-}` |
| Arguments fusionnés | `$@` sans guillemets | écrire `"$@"` |
| Script stoppé par `set -e` | `((n++))` retourne 0 | `n=$((n + 1))` |
| `declare -A` échoue | Bash < 4.0 | `bash --version` |

## Points clés

- **Déclaration sans espaces** : `var=valeur` ; usage avec `$var` / `${var}`.
- **`"$var"` toujours entre guillemets** — la règle n°1 contre le word splitting.
- **`"$@"`** pour transmettre les arguments, `$?` lu immédiatement.
- **`$(cmd)`** pour capturer une sortie ; `$(( ))` pour l'arithmétique entière.
- **Expansion de paramètres** : défauts `${var:-x}`, extraction `${var##*/}`, remplacement `${var//a/b}`.
- **Tableaux** : `"${tab[@]}"` cité ; associatifs via `declare -A` (Bash 4+).
- **`export`** = visible des enfants ; **`local`** = confiné à la fonction.

## Liens

- [[Scripter en Bash]] · [[Conditions & tests (Bash)]] · [[Boucles for, while, until (Bash)]] · [[Fonctions (Bash)]]
- [[Scripts robustes (set -euo pipefail, trap)]] · [[Pipes, redirections & filtres]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Variables Bash — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/scripts/variables-bash/)
