---
created: 03.08.2026 | 09:40
tags:
  - linux
  - bash
  - conditions
  - scripting
---
# Conditions & tests (Bash)

En Bash, une condition n'est pas une expression booléenne mais un **code de sortie** : `0` = vrai, tout le reste = faux (l'inverse des autres langages !). Cette note détaille `if`/`case`, les trois formes de test (`[ ]`, `[[ ]]`, `(( ))`) et leurs pièges — le complément logique de [[Variables & paramètres (Bash)]] dans un [[Scripter en Bash|script]].

## if / elif / else

```bash
if CONDITION; then
    # si vrai (code retour 0)
elif AUTRE_CONDITION; then
    # sinon, si celle-ci est vraie
else
    # par défaut
fi                      # then et fi sont obligatoires
```

N'importe quelle **commande** peut servir de condition — c'est son code retour qui décide :

```bash
if systemctl is-active --quiet ssh; then
    echo "sshd tourne"
fi
```

## Les trois formes de test

| Forme | Nature | Word splitting | Guillemets | Usage idéal |
|---|---|---|---|---|
| `[ ]` (= `test`) | commande/builtin | **oui** (dangereux) | **obligatoires** | portabilité POSIX |
| `[[ ]]` | mot-clé du shell | non | optionnels | fichiers & chaînes (Bash) |
| `(( ))` | évaluation arithmétique | non | vars sans `$` | entiers & maths |

> [!tip] Par défaut : `[[ ]]` pour les chaînes/fichiers, `(( ))` pour les nombres
> `[ ]` ne se justifie que pour un script strictement POSIX (`sh`). `[[ ]]` élimine les erreurs de découpage et ajoute glob (`==`) et regex (`=~`).

### Erreurs classiques de `[ ]`

```bash
var=""
[ $var = "x" ]      # ERREUR "unary operator expected" : [ = "x" ]
var="a b"
[ $var = "x" ]      # ERREUR "too many arguments" : [ a b = x ]
[ "$var" = "x" ]    # OK — guillemets obligatoires
```

## Tests sur les fichiers

| Opérateur | Vrai si | Cas d'usage |
|---|---|---|
| `-e` | le chemin existe (tout type) | vérifier avant d'écraser |
| `-f` | fichier régulier | lire une config |
| `-d` | répertoire | valider une destination |
| `-L` | lien symbolique | détecter les liens |
| `-s` | existe **et** taille > 0 | refuser un dump vide |
| `-r` / `-w` / `-x` | lisible / inscriptible / exécutable **par le processus courant** | anticiper les erreurs de permissions |
| `-O` | appartient à l'utilisateur courant | contrôler la propriété d'un secret |
| `f1 -nt f2` | f1 plus récent que f2 | régénérer un artefact périmé |
| `f1 -ot f2` | f1 plus ancien que f2 | détecter une config non rechargée |

> [!warning] `-r/-w/-x` décrivent le **processus**, pas le fichier
> Le même test renvoie vrai en root et faux en utilisateur normal.

```bash
# Détecter un lien symbolique CASSÉ : le lien existe mais -e (qui le suit) échoue
[[ -L "$f" && ! -e "$f" ]] && echo "lien cassé : $f"
```

## Tests sur les chaînes

| Test | Vrai si |
|---|---|
| `-z "$var"` | chaîne vide |
| `-n "$var"` | chaîne non vide |
| `"$a" = "$b"` / `!=` | identiques / différentes |
| `"$a" < "$b"` | ordre lexicographique (dépend de la **locale** !) |
| `[[ "$var" == mot* ]]` | correspond au **glob** (dans `[[ ]]` uniquement) |
| `[[ "$var" =~ regex ]]` | correspond à la **regex** POSIX étendue (idem) |

> [!warning] La comparaison lexicographique suit la locale
> Pour un tri strictement par octets, forcer `LC_ALL=C`.

### Regex et captures avec `BASH_REMATCH`

```bash
if [[ "web-prod-03" =~ ^web-(prod|preprod)-[0-9]+$ ]]; then
    echo "env : ${BASH_REMATCH[1]}"     # → prod
fi
```

> [!warning] La regex ne doit PAS être entre guillemets
> `[[ "$var" =~ "^[0-9]+$" ]]` compare le motif **littéralement**. Écrire la regex nue, ou la stocker dans une variable et l'utiliser sans guillemets.

## Tests numériques

| `test` / `[ ]` / `[[ ]]` | `(( ))` | Sens |
|---|---|---|
| `-eq` | `==` | égal |
| `-ne` | `!=` | différent |
| `-lt` / `-le` | `<` / `<=` | inférieur (ou égal) |
| `-gt` / `-ge` | `>` / `>=` | supérieur (ou égal) |

> [!warning] Jamais `>` nu dans `[ ]`
> `[ $a > $b ]` est une **redirection** : cela crée un fichier nommé comme l'opérande droit. Utiliser `-gt` ou `(( a > b ))`.

```bash
usage=${pct%\%}                        # retire le % (cf. expansion)
(( usage >= 75 )) && echo "critique"
```

### Le code retour inversé de `(( ))`

```bash
(( 10 > 5 ))   # retourne 0 (vrai)
(( 5 > 10 ))   # retourne 1 (faux)
(( 3 ))        # retourne 0 : non-zéro = vrai
(( 0 ))        # retourne 1 : zéro = faux
```

C'est pourquoi `(( i++ ))` avec `i=0` échoue sous `set -e` (le post-incrément renvoie l'ancienne valeur, 0). Correctif : `(( ++i ))` ou `(( i++ )) || true` — voir [[Scripts robustes (set -euo pipefail, trap)]].

## case — l'aiguillage à motifs

`case` compare une valeur à des **motifs glob** (pas des regex) et exécute le **premier** qui correspond :

```bash
. /etc/os-release
case "$ID" in
    ubuntu|debian)                       pkg="apt-get" ;;
    rhel|rocky|almalinux|fedora|centos)  pkg="dnf" ;;
    opensuse*|sles)                      pkg="zypper" ;;
    alpine)                              pkg="apk" ;;
    *)  echo "distribution non gérée : $ID" >&2; exit 1 ;;
esac
```

```bash
# Dispatcher les actions d'un script
action="${1:-}"
case "$action" in
    start|stop|restart|status) systemctl "$action" nginx ;;
    "")  echo "Usage: $(basename "$0") {start|stop|restart|status}" >&2; exit 2 ;;
    *)   echo "Action inconnue : $action" >&2; exit 2 ;;
esac
```

## Chaînage `&&` / `||` — pas un ternaire !

```bash
# FAUX : si cp échoue, "manquant" s'affiche aussi (faux positif)
[[ -f /etc/hosts ]] && cp /etc/hosts /backup || echo "manquant"

# CORRECT pour toute commande qui peut échouer :
if [[ -f /etc/hosts ]]; then
    cp /etc/hosts /backup
else
    echo "manquant"
fi
```

> [!info] `set -e` et les contextes conditionnels
> Les commandes évaluées dans `if`, `while`, `&&`, `||` sont **exemptées** de l'arrêt sur erreur : un test faux dans un `if` ne tue pas le script, une commande qui échoue hors condition si.

## Vérifications utiles au quotidien

```bash
systemctl is-active --quiet ssh && echo "actif" || echo "arrêté"   # service ?
id -u deployer &>/dev/null && echo "existe"                        # utilisateur ?
[[ "$service" =~ ^[a-zA-Z0-9@._-]+$ ]] || exit 2                   # valider un argument
```

## Points clés

- **Code retour = condition** : `0` vrai, `≠0` faux — l'inverse des autres langages.
- **`[[ ]]`** par défaut (pas de word splitting, glob `==`, regex `=~`), `(( ))` pour les entiers, `[ ]` seulement pour POSIX.
- **Guillemets obligatoires** dans `[ ]` : sinon « unary operator expected » / « too many arguments ».
- **Jamais `>` dans `[ ]`** (redirection !) — utiliser `-gt` ou `(( ))`.
- **Regex non citée** dans `=~`, captures dans `BASH_REMATCH`.
- **`case`** = motifs glob, premier match gagne, `*)` en filet de sécurité.
- **`&& ||` n'est pas un ternaire** : `if/else` pour les commandes faillibles.
- Vérifier avec **shellcheck** (SC2086 : variables non citées).

## Liens

- [[Variables & paramètres (Bash)]] · [[Boucles for, while, until (Bash)]] · [[Fonctions (Bash)]]
- [[Scripts robustes (set -euo pipefail, trap)]] · [[Déboguer un script Bash]] · [[Scripter en Bash]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Conditions Bash — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/scripts/conditions-bash/)
