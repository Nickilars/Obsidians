---
created: 03.08.2026 | 10:30
tags:
  - linux
  - bash
  - fonctions
  - scripting
---
# Fonctions (Bash)

Une fonction regroupe un bloc de commandes réutilisable dans un [[Scripter en Bash|script Bash]] : moins de duplication, plus de lisibilité. Elle reçoit ses arguments comme un mini-script (`$1`, `$@`…) et « retourne » soit du texte (via `echo`), soit un code de sortie (via `return`) — les deux mécanismes ne sont pas interchangeables.

## Déclarer et appeler

```bash
# Forme recommandée
bonjour() {
    echo "Bonjour depuis une fonction !"
}

# Forme alternative avec le mot-clé function
function bonjour {
    echo "Bonjour depuis une fonction !"
}

bonjour        # appel : SANS parenthèses
```

> [!warning] Déclarer AVANT d'appeler
> Bash lit le script de haut en bas : une fonction appelée avant sa déclaration donne `command not found`. D'où la convention : toutes les fonctions en tête de script.

## Arguments

Une fonction a **ses propres** paramètres positionnels (`$1`, `$2`, `$@`, `$#`), indépendants de ceux du script :

```bash
saluer() {
    local prenom="$1"
    local titre="${2:-M.}"       # valeur par défaut si absent (cf. [[Variables & paramètres (Bash)]])
    echo "Bonjour $titre $prenom"
}
saluer "Alice"          # → Bonjour M. Alice
saluer "Bob" "Dr."      # → Bonjour Dr. Bob
```

### shift — consommer les arguments un à un

`shift` supprime `$1` et décale tous les suivants d'un rang :

```bash
afficher_liste() {
    local titre="$1"
    shift                        # $2 devient $1, etc.
    echo "$titre :"
    for item in "$@"; do         # itère sur le reste
        echo "  - $item"
    done
}
afficher_liste "Serveurs" web01 web02 db01
```

## Portée : local vs global

```bash
nom="global"
modifier() {
    nom="modifié"                # SANS local → modifie la variable GLOBALE
}

modifier2() {
    local nom="local à la fonction"   # confinée : le global reste intact
}
```

> [!tip] Réflexe défensif : `local` partout
> Déclarer **toutes** les variables internes d'une fonction avec `local`. Sinon une fonction peut écraser silencieusement une variable du script appelant — bug très difficile à tracer.

## Retourner une valeur

### Du texte : `echo` + capture `$( )`

```bash
extension() {
    local fichier="$1"
    echo "${fichier##*.}"        # "retour" = ce qui est écrit sur stdout
}
ext=$(extension "rapport.tar.gz")    # capture → gz
```

### Un statut : `return` + code de sortie

`return N` fixe le code de sortie (0 = succès, 1–255 = erreur) ; sans argument, il renvoie le code de la dernière commande. La fonction s'utilise alors directement comme [[Conditions & tests (Bash)|condition]] :

```bash
fichier_lisible() {
    local f="$1"
    [[ -r "$f" ]]                # le code du test devient celui de la fonction
}
if fichier_lisible "/etc/passwd"; then
    echo "lisible"
fi
```

> [!warning] `return` ≠ valeur de retour
> `return 42` ne « renvoie » pas 42 à capturer : `$(fonction)` sera **vide** si la fonction n'`echo` rien. `echo` pour les valeurs, `return` pour les codes de statut uniquement.

### Plusieurs valeurs : convention de variables préfixées

Bash n'a pas de retour multiple natif ; la convention est d'utiliser des globales préfixées (`RESULT_`, `OUT_`…) :

```bash
calculer() {
    local a="$1" b="$2"
    RESULT_SOMME=$((a + b))
    RESULT_PRODUIT=$((a * b))
}
calculer 6 7
echo "Somme=$RESULT_SOMME, Produit=$RESULT_PRODUIT"
```

## Fonctions utilitaires classiques

```bash
# Gestionnaire d'erreur : message sur stderr + sortie
erreur() {
    echo "ERREUR : $*" >&2       # $* concatène tous les arguments en un message
    exit 1
}

# Mini-bibliothèque de log horodaté
log_info()  { echo "[INFO]  $(date '+%H:%M:%S') $*"; }
log_warn()  { echo "[WARN]  $(date '+%H:%M:%S') $*" >&2; }
log_error() { echo "[ERROR] $(date '+%H:%M:%S') $*" >&2; }
```

## Bibliothèques partagées avec source

`source` (ou `.`) charge un fichier de fonctions dans le shell courant :

```bash
source "$(dirname "$0")/lib/utils.sh"
```

`$(dirname "$0")` résout le chemin **relativement au script**, quel que soit le répertoire d'où on le lance.

> [!warning] Ne jamais sourcer un fichier non fiable
> `source` exécute le contenu avec les privilèges de l'utilisateur courant — un fichier compromis = compromission du script.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Variable inchangée après l'appel | déclarée `local` | globale préfixée (`RESULT_`) |
| `command not found` | fonction déclarée après l'appel | déplacer la déclaration en tête |
| `$(fonction)` vide | `return` au lieu d'`echo` | `echo` pour les valeurs |
| La fonction modifie le script appelant | `local` manquant | `local arg="$1"` |
| `source: file not found` | chemin relatif au cwd | `$(dirname "$0")` |

## Points clés

- **Déclaration** `nom() { ... }` en **tête de script**, appel sans parenthèses.
- Arguments **propres à la fonction** : `$1`, `"$@"`, `$#` ; `shift` pour les consommer.
- **`local` sur toutes les variables internes** — le réflexe anti-effets de bord.
- **`echo` + `$( )`** pour retourner du texte ; **`return N`** uniquement pour un code de statut.
- Retours multiples : convention de **globales préfixées** (`RESULT_*`).
- **`source fichier`** pour mutualiser des fonctions (chemin via `$(dirname "$0")`), jamais depuis une source non fiable.

## Liens

- [[Variables & paramètres (Bash)]] · [[Conditions & tests (Bash)]] · [[Boucles for, while, until (Bash)]]
- [[Scripts robustes (set -euo pipefail, trap)]] · [[Scripter en Bash]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Fonctions Bash — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/scripts/fonctions-bash/)
