---
created: 03.08.2026 | 11:00
tags:
  - linux
  - bash
  - robustesse
  - scripting
---
# Scripts robustes (set -euo pipefail, trap)

Un [[Scripter en Bash|script Bash]] qui « marche sur ma machine » n'est pas un script fiable : en production, il doit **échouer vite et proprement**, valider ses entrées, nettoyer derrière lui et ne jamais exposer de secrets. Cette note rassemble le mode strict, `trap`, `mktemp` et les outils d'analyse statique.

## Le mode strict : set -euo pipefail

À placer juste après le shebang, dans **tous** les scripts sérieux :

```bash
#!/bin/bash
set -euo pipefail
```

| Option | Nom | Effet |
|---|---|---|
| `-e` | errexit | stoppe à la première commande dont le code retour ≠ 0 |
| `-u` | nounset | erreur si une variable non définie est développée (attrape les typos) |
| `-o pipefail` | pipefail | un [[Pipes, redirections & filtres|pipe]] échoue si **n'importe quel** maillon échoue (par défaut, seul le dernier compte) |

> [!warning] Les frictions connues du mode strict
> - **`-e` + arithmétique** : `((n++))` retourne l'ancienne valeur — 0 quand n=0 → le script meurt. Écrire `n=$((n + 1))`, `((++n))` ou `((n++)) || true`.
> - **`-e` + commande « qui a le droit d'échouer »** : ajouter `cmd || true` ou l'envelopper dans un `if` (les contextes conditionnels sont exemptés — cf. [[Conditions & tests (Bash)]]).
> - **`-u` + variable optionnelle** : utiliser `${var:-defaut}`.

## Valider les entrées avant d'agir

```bash
read -r src          # -r : les backslashes restent littéraux
read -r dst

[[ -z "$src" ]] && erreur "Fichier source non spécifié."
[[ -f "$src" ]] || erreur "Le fichier '$src' n'existe pas."

dst_dir=$(dirname "$dst")
[[ -w "$dst_dir" ]] || erreur "Pas de droit d'écriture dans '$dst_dir'."

mv -- "$src" "$dst"  # -- : protège des noms commençant par un tiret
```

> [!tip] Le `--` de fin d'options
> `mv -- "$src" "$dst"` empêche un fichier nommé `-rf` d'être interprété comme une option. Réflexe à prendre pour toute commande manipulant des noms fournis par l'utilisateur.

## trap — réagir aux erreurs et nettoyer

### Capturer les erreurs inattendues (ERR)

```bash
erreur() {
    echo "Erreur : $1" >&2
    exit 1
}
trap 'erreur "Interruption inattendue à la ligne $LINENO."' ERR
```

Le handler s'exécute quand `set -e` s'apprête à tuer le script — on sait **où** ça a cassé.

### Nettoyage garanti (EXIT)

```bash
tmpfile=$(mktemp)
trap 'rm -f "$tmpfile"' EXIT     # exécuté QUOI QU'IL ARRIVE : succès, erreur, signal
```

### Combiner les deux

```bash
trap 'rm -f "$tmpfile"; echo "Sortie à la ligne $LINENO" >&2' ERR EXIT
```

> [!info] Placer `set -euo pipefail` et les `trap` **en tête** de script — un trap déclaré après l'erreur ne sert à rien. Limite : `trap ERR` ne se déclenche pas dans les contextes conditionnels (`if`, `&&`, `||`).

## Fichiers temporaires sécurisés : mktemp

```bash
tmpfile=$(mktemp)       # ex. /tmp/tmp.xK3pQr — nom imprévisible, mode 600
tmpdir=$(mktemp -d)     # répertoire temporaire
```

> [!warning] Jamais de chemin prévisible
> `/tmp/monscript.tmp` est vulnérable à une attaque par lien symbolique : un attaquant pré-crée le lien et le script écrit là où le lien pointe. `mktemp` + `trap ... EXIT` = la paire sûre.

## Secrets : jamais en dur

```bash
# ❌ En dur dans le script (fini dans git, ps, les logs…)
DB_PASSWORD="secret"

# ✅ Variable d'environnement
mysql -u root -p"$DB_PASSWORD"

# ✅ Fichier de config à accès restreint
chmod 600 config.conf
source config.conf
mysql -u root -p"$DB_PASSWORD"
```

Ajouter `config.conf` au `.gitignore`.

## Script complet type

```bash
#!/bin/bash
set -euo pipefail

erreur() {
    echo "Erreur : $1" >&2
    exit 1
}
trap 'erreur "Interruption à la ligne $LINENO."' ERR

echo "Fichier source :"
read -r src
echo "Fichier destination :"
read -r dst

[[ -z "$src" ]] && erreur "Source non spécifiée."
[[ -z "$dst" ]] && erreur "Destination non spécifiée."
[[ -f "$src" ]] || erreur "Le fichier '$src' n'existe pas."

dst_dir=$(dirname "$dst")
[[ -w "$dst_dir" ]] || erreur "Pas de droit d'écriture dans '$dst_dir'."

mv -- "$src" "$dst"
echo "OK : '$src' déplacé vers '$dst'."
exit 0
```

## Analyse statique : shellcheck & shfmt

```bash
shellcheck script.sh          # linter : détecte les anti-patterns (SC2086, SC2162…)
shfmt -i 4 -w script.sh       # reformate en place, indentation 4 espaces
shfmt -d script.sh            # affiche le diff sans modifier
```

Chaque avertissement shellcheck porte un code (ex. SC2086) documenté en ligne. À intégrer dans l'éditeur et la CI.

## Pièges & solutions

| Problème | Cause | Correctif |
|---|---|---|
| Script stoppé sur une commande bénigne | `-e` attrape tout code ≠ 0 | `cmd \|\| true` ou `if` |
| `unbound variable` | typo ou var optionnelle + `-u` | initialiser tôt, `${var:-}` |
| `trap ERR` ne se déclenche pas | déclaré trop tard / contexte conditionnel | tout en tête de script |
| Fonctionne en interactif, échoue en [[Planifier des tâches (cron & timers)|cron]] | PATH minimal | chemins absolus (`/bin/mv`) |
| `/tmp` plein | temporaires orphelins | `df /tmp`, trap EXIT de nettoyage |

## Points clés

- **`set -euo pipefail`** juste après le shebang, sans exception.
- **`-e`** stoppe sur erreur, **`-u`** attrape les typos, **`pipefail`** propage l'échec dans les pipes.
- Incrément sûr : **`n=$((n + 1))`** (jamais `((n++))` sous `-e`).
- **`trap ... ERR`** pour signaler (avec `$LINENO`), **`trap ... EXIT`** pour nettoyer quoi qu'il arrive.
- **`mktemp`** (+ trap EXIT) pour les temporaires — jamais de chemin prévisible.
- **`--`** avant les arguments, **`read -r`**, tester `-f`/`-w` avant d'agir.
- **Secrets** : env ou fichier `chmod 600` sourcé, jamais en dur.
- **shellcheck** + **shfmt** dans l'éditeur et la CI.

## Liens

- [[Scripter en Bash]] · [[Variables & paramètres (Bash)]] · [[Conditions & tests (Bash)]] · [[Fonctions (Bash)]]
- [[Déboguer un script Bash]] · [[Pipes, redirections & filtres]] · [[Planifier des tâches (cron & timers)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Scripts Bash robustes — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/scripts/scripts-robustes/)
