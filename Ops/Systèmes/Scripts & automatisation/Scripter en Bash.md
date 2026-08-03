---
created: 24.06.2026 | 14:00
tags:
  - linux
  - bash
  - scripting
  - automatisation
---
# Scripter en Bash

## Pourquoi scripter

Dès qu'une suite de commandes se **répète** (déploiement, sauvegarde, nettoyage), on la met dans un **script** : exécutable, reproductible, versionnable. Bash est le langage de script du [[Le shell & se connecter (SSH)|shell]] — idéal pour **orchestrer des commandes** (pour de la logique complexe, on préfère [[Premiers pas & variables|Python]]). Cas d'usage typiques : vérification d'espace disque multi-serveurs, création d'utilisateurs en masse, rapports, traitement de lots de fichiers — et c'est une compétence explicite de l'examen **RHCSA**.

> Cette note est la **vue d'ensemble** ; chaque brique a sa note détaillée : [[Variables & paramètres (Bash)]], [[Conditions & tests (Bash)]], [[Boucles for, while, until (Bash)]], [[Fonctions (Bash)]], [[Scripts robustes (set -euo pipefail, trap)]], [[Déboguer un script Bash]].

## Un script minimal

```bash
#!/usr/bin/env bash          # shebang : quel interpréteur (cf. [[Premiers pas & variables]])
set -euo pipefail            # mode strict (voir plus bas) — À METTRE

echo "Sauvegarde en cours..."
tar czf backup.tar.gz /var/www
echo "Terminé."
```

```bash
chmod +x backup.sh           # rendre exécutable ([[Les permissions (chmod, chown)|permissions]])
./backup.sh                  # lancer
```

> [!tip] `set -euo pipefail` : le réflexe de tout script sérieux
> - **`-e`** : arrêter dès qu'une commande échoue (sinon le script continue malgré l'erreur).
> - **`-u`** : erreur si une variable non définie est utilisée (typos).
> - **`-o pipefail`** : un [[Pipes, redirections & filtres|pipe]] échoue si **n'importe quelle** étape échoue.
> Sans ça, un script peut continuer après une erreur et faire des dégâts (ex. `cd /dossier/inexistant && rm -rf *` au mauvais endroit). Détails, `trap` et `mktemp` : [[Scripts robustes (set -euo pipefail, trap)]].

## Variables

```bash
nom="Alice"                  # PAS d'espaces autour du =
echo "Bonjour $nom"          # utiliser : $nom  ou  ${nom}
echo "${nom}_backup"         # ${} OBLIGATOIRE si du texte colle à la variable
chemin="$HOME/projets"       # variables automatiques : $USER, $HOME, $PWD, $RANDOM
resultat=$(date +%Y-%m-%d)   # capturer la sortie d'une commande ($() > backticks)
```

→ Expansion de paramètres, tableaux, `"$@"` : [[Variables & paramètres (Bash)]].

> [!warning] Toujours mettre les variables entre guillemets : `"$var"`
> Sans guillemets, une variable contenant un espace est **découpée** en plusieurs arguments (`rm $fichier` sur « mon fichier.txt » supprime deux choses). Le double-guillemet `"$var"` est une **règle de survie** en Bash.

## Conditions

```bash
if [ -f "$fichier" ]; then
    echo "Le fichier existe"
elif [ -d "$chemin" ]; then
    echo "C'est un dossier"
else
    echo "Introuvable"
fi
```

Tests courants : `-f` (fichier existe), `-d` (dossier), `-e` (existe), `-r`/`-w`/`-x` (permissions), `-z` (chaîne vide), `-n` (non vide), `=`/`!=` (chaînes), `-eq`/`-lt`/`-gt` (nombres).

> En Bash moderne, préférer le **double crochet `[[ ]]`** au simple `[ ]` : pas de word splitting, glob et regex intégrés. Détails, `case` et pièges : [[Conditions & tests (Bash)]].

## Boucles

```bash
for f in *.log; do           # parcourir des fichiers
    echo "Traitement de $f"
done

for i in {1..5}; do echo "$i"; done

while IFS= read -r ligne; do # lire un fichier ligne par ligne (forme canonique)
    echo "$ligne"
done < fichier.txt
```

→ `until`, `break`/`continue`, pièges du sous-shell : [[Boucles for, while, until (Bash)]].

## Arguments & code de sortie

```bash
# $1 $2 ... = arguments ; $# = leur nombre ; $0 = nom du script
if [ "$#" -lt 1 ]; then
    echo "Usage: $0 <fichier>" >&2     # message d'erreur vers stderr
    exit 1                              # code ≠ 0 = échec
fi
echo "Premier argument : $1"
exit 0                                  # 0 = succès
```

> Le **code de sortie** (`exit 0` succès, `≠0` échec) est essentiel : c'est ce que vérifient `&&`, `set -e`, et les pipelines [[Qu'est-ce que la CI-CD|CI/CD]] pour savoir si une étape a réussi.

## Fonctions

```bash
log() {
    echo "[$(date +%T)] $1"
}
log "Démarrage"             # appel (sans parenthèses), à déclarer AVANT usage
```

→ `local`, `return` vs `echo`, `shift`, bibliothèques `source` : [[Fonctions (Bash)]].

## Déboguer

```bash
bash -n script.sh           # vérifier la syntaxe sans exécuter
bash -x script.sh           # tracer l'exécution (chaque commande après expansion)
set -x ... set +x           # tracer seulement une section
```

→ `PS4`, `trap ERR/DEBUG`, pièges de `set -e` : [[Déboguer un script Bash]].

## Vérifier ses scripts : ShellCheck

```bash
shellcheck backup.sh        # linter Bash : détecte les pièges (guillemets manquants…)
```

> Comme [[Linting & Ruff|Ruff]] pour Python ou [[Outils GitHub Actions (act, actionlint, gh)|actionlint]] pour les workflows : **ShellCheck** attrape les erreurs Bash courantes avant qu'elles ne mordent. À utiliser systématiquement.

## Points clés

- Bash = **orchestrer des commandes** répétitives (logique complexe → plutôt Python) ; compétence **RHCSA**.
- Toujours : **shebang** + **`set -euo pipefail`** (mode strict) — cf. [[Scripts robustes (set -euo pipefail, trap)]].
- Variables : `var=valeur` (sans espaces), utiliser **`"$var"`** (guillemets = survie), `${var}` si texte accolé.
- `if [[ ... ]]` (tests `-f`/`-d`/`-z`), boucles `for`/`while` (`IFS= read -r`), args `$1`/`$#`, **code de sortie** (`exit 0`/`≠0`), erreurs sur **stderr** (`>&2`).
- Fonctions déclarées **en tête**, variables internes en `local`.
- Déboguer : **`bash -n`** (syntaxe), **`bash -x`** (trace) ; linter avec **ShellCheck**.

## Liens

- [[Variables & paramètres (Bash)]] · [[Conditions & tests (Bash)]] · [[Boucles for, while, until (Bash)]] · [[Fonctions (Bash)]]
- [[Scripts robustes (set -euo pipefail, trap)]] · [[Déboguer un script Bash]] · [[Personnaliser son shell (bash, zsh, fish)]]
- [[Le shell & se connecter (SSH)]] · [[Pipes, redirections & filtres]] · [[Les permissions (chmod, chown)]]
- [[Planifier des tâches (cron & timers)]] · [[Premiers pas & variables]] · [[Linting & Ruff]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Scripts shell — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/scripts/shell/)
