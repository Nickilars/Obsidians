---
created: 03.08.2026 | 11:25
tags:
  - linux
  - bash
  - debug
  - scripting
---
# Déboguer un script Bash

Un [[Scripter en Bash|script Bash]] qui se comporte mal se diagnostique méthodiquement : vérifier la **syntaxe** (`bash -n`), **tracer l'exécution** (`bash -x`, `set -x`, `PS4`), poser des **pièges** (`trap ERR`/`DEBUG`) et passer le code au **linter** (`shellcheck`). Complément naturel de [[Scripts robustes (set -euo pipefail, trap)]].

## bash -n — valider la syntaxe sans exécuter

```bash
bash -n script.sh && echo "Syntaxe OK"
```

Détecte instantanément un `fi`, `done` ou `esac` manquant — à lancer avant toute exécution.

## bash -x — tracer toute l'exécution

```bash
bash -x mon_script.sh
```

Chaque commande est affichée **après expansion des variables**, préfixée par `+` (`++` = appel imbriqué / sous-fonction). C'est l'outil n°1 pour comprendre « pourquoi la commande reçue n'est pas celle que je croyais ».

## set -x / set +x — tracer une section précise

```bash
set -x                                    # début de la zone suspecte
resultat=$(traitement_complexe "$1")
set +x                                    # fin de trace
```

Évite le bruit d'une trace complète sur un long script.

## PS4 — enrichir la trace (fichier + ligne)

```bash
export PS4='[${BASH_SOURCE##*/}:${LINENO}] '
set -x
msg="bonjour"
echo "$msg"
set +x
# → [script.sh:35] msg=bonjour
```

Indispensable quand plusieurs fichiers sont *sourcés* : on sait de quel fichier et de quelle ligne vient chaque commande.

## BASH_XTRACEFD — trace dans un fichier séparé

```bash
exec {BASH_XTRACEFD}>debug.log    # ouvre un descripteur dédié à la trace
set -x
calcul=$((6 * 7))
set +x
exec {BASH_XTRACEFD}>&-           # referme le descripteur
```

La sortie normale du script reste propre ; la trace part dans `debug.log`.

## trap — déboguer par événements

```bash
# ERR : afficher ligne + code au moment de l'échec
trap 'gestion_erreur $LINENO $?' ERR

# DEBUG : exécuté AVANT chaque instruction (inspection d'état, verbeux)
trap 'echo "  → ligne $LINENO"' DEBUG
x=1
y=2
trap - DEBUG                      # désactiver
```

> [!info] Limite de `trap ERR`
> Il ne se déclenche pas dans les contextes conditionnels (`if`, `&&`, `||`) — mêmes exemptions que `set -e`.

## shellcheck — l'analyse statique

```bash
shellcheck script.sh
```

Détecte 200+ patterns d'erreurs sans exécuter le code :

| Code | Problème |
|---|---|
| SC2086 | variable non citée → word splitting |
| SC2046 | `$( )` non cité |
| SC2068 | expansion de tableau non citée |
| SC2155 | `local var=$(cmd)` masque le code retour de cmd |

## Pièges fréquents à connaître

> [!warning] `set -e` + `(( ))`
> ```bash
> set -e
> n=0
> (( n++ ))      # retourne 1 (résultat 0) → set -e tue le script !
> echo "n=$n"    # jamais exécuté
> ```
> Correctif : `n=$((n + 1))`.

> [!warning] SIGPIPE dans les pipes
> ```bash
> set -e
> for i in {1..100}; do echo $i; done | head -5
> # head ferme le pipe → SIGPIPE (code 141) → arrêt
> ```
> Correctif : compteur interne + `break` plutôt que `head` dans le pipe.

> [!warning] Guillemets & espaces
> ```bash
> repertoire="/chemin/avec espaces"
> cp $repertoire/*.log /backup/     # word splitting → échec
> cp "$repertoire"/*.log /backup/   # correct
> ```

`set -u` sur variable non définie → `unbound variable` ; parer avec `nom="${USER_NAME:-anonyme}"` (cf. [[Variables & paramètres (Bash)]]).

## Quel outil pour quel symptôme ?

| Symptôme | Outil |
|---|---|
| Erreur de syntaxe | `bash -n` |
| Sortie incorrecte | `bash -x` (lire les expansions après `+`) |
| Une section précise échoue | `set -x` / `set +x` autour |
| Plusieurs fichiers sourcés | `PS4` avec `BASH_SOURCE:LINENO` |
| Échec silencieux | `trap ERR` (ligne + code) |
| Qualité / pièges latents | `shellcheck` |

## Checklist avant déploiement

1. `bash -n script.sh` — syntaxe.
2. `shellcheck script.sh` — analyse statique.
3. `bash -x script.sh` sur des données de test — comportement réel.
4. Vérifier les handlers `trap` pour les scénarios de production.

## Points clés

- **`bash -n`** = syntaxe seule ; **`bash -x`** = trace complète (préfixe `+`, profondeur `++`).
- **`set -x` / `set +x`** pour encadrer la zone suspecte uniquement.
- **`PS4='[${BASH_SOURCE##*/}:${LINENO}] '`** rend la trace localisée ; **`BASH_XTRACEFD`** l'envoie dans un fichier.
- **`trap ERR`** affiche ligne+code à l'échec ; **`trap DEBUG`** inspecte avant chaque instruction.
- **shellcheck** systématique (SC2086 & co) — dans l'éditeur et la CI.
- Pièges récurrents : `((n++))` sous `set -e`, **SIGPIPE 141** avec `head`, variables non citées.

## Liens

- [[Scripts robustes (set -euo pipefail, trap)]] · [[Scripter en Bash]] · [[Variables & paramètres (Bash)]]
- [[Conditions & tests (Bash)]] · [[Boucles for, while, until (Bash)]] · [[Pipes, redirections & filtres]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Déboguer un script Bash — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/scripts/debug-bash/)
