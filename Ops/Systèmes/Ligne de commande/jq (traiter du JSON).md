---
created: 03.08.2026 | 14:05
tags:
  - linux
  - cli
  - json
  - jq
---
# jq (traiter du JSON)

**`jq`** lit, filtre et transforme du **JSON** en ligne de commande — l'équivalent de [[awk (traiter des colonnes)|awk]]/[[sed (éditer un flux)|sed]] pour les sorties d'API, de `kubectl` ou de l'AWS CLI, sans écrire un script Python. Il s'insère naturellement dans un [[Pipes, redirections & filtres|pipe]].

## Bases

```bash
jq '.' fichier.json                  # formater/indenter (pretty-print)
curl -s https://api.exemple.com | jq '.'    # sur un flux
```

> [!warning] Version : rester ≥ 1.8.2
> Les versions 1.7.x et antérieures embarquent des vulnérabilités (buffer overflow) exploitables via du JSON malformé — à jour obligatoire si l'on traite des sources non fiables. Installation : apt/dnf/brew ou binaire vérifié.

## Extraire des données

```bash
jq '.name' f.json                    # une clé
jq '.user.address.city' f.json       # navigation imbriquée
jq '.[]' f.json                      # itérer sur un tableau
jq '.[0]' f.json                     # index (base 0)
jq '.[2].name' f.json                # index + clé
jq '."champ-avec-tiret"' f.json      # clé à caractères spéciaux : quoter
jq '.[]? | .name' f.json             # ? : itération tolérante aux structures variables
```

## Filtrer et transformer

```bash
# select() : filtrer sur condition
jq '.[] | select(.status == "active")' f.json
jq '.[] | select(.id > 5 and .city == "Lyon")' f.json

# map() : transformer chaque élément
jq 'map(.email)' f.json
jq 'map({id, name: .fullname})' f.json

# del() : supprimer des champs
jq 'del(.password)' f.json
jq 'del(.password, .secret, .token)' sensible.json

# Construire un nouvel objet
jq '{id: .id, nom: .name, email}' f.json
```

## Fonctions utiles

| Fonction | Rôle |
|---|---|
| `sort_by(.champ)` | trier par attribut |
| `group_by(.cat)` | regrouper |
| `unique_by(.id)` | dédoublonner |
| `length` | compter |
| `keys` / `has("k")` | lister les clés / tester l'existence |
| `contains()` | présence d'une sous-chaîne/valeur |
| `add` | sommer un tableau numérique |
| `split()` / `join()` | chaîne ↔ tableau |
| `ascii_upcase` / `downcase` | casse |
| `tostring` / `tonumber` / `type` | conversions / type |
| `to_entries` / `from_entries` / `with_entries()` | objet ↔ paires clé-valeur |
| `walk()` / `recurse()` | transformation/exploration récursive |

## Conditions et valeurs par défaut

```bash
jq '.[] | select(.status == "active" or .priority > 5)' f.json
jq 'if .env == "prod" then . + {ssl: true} else . end' f.json
jq '.timeout // 30' f.json           # // : valeur de repli si null/absent
```

## Options de sortie

| Option | Effet |
|---|---|
| `-r` | sortie **brute** sans guillemets (indispensable en shell) |
| `-c` | compact, une ligne par objet |
| `-s` | *slurp* : plusieurs entrées → un seul tableau |
| `-e` | code de retour selon le résultat (scripts) |
| `-M` | sans couleurs |
| `--arg k "$VAR"` | injecter une variable shell **proprement** |
| `--stream` | streaming pour les fichiers énormes |

> [!tip] `-r` et `--arg` : les deux réflexes
> Sans `-r`, chaque chaîne sort **avec ses guillemets** — pénible dès qu'on pipe vers xargs ou une variable. Et pour injecter une variable shell, `jq --arg v "$VAR" '.field = $v'` évite les problèmes de quoting/injection d'une interpolation manuelle.

## Cas d'usage DevOps

```bash
# Kubernetes : pods Running
kubectl get pods -o json | jq -r '.items[] | select(.status.phase=="Running") | .metadata.name'

# AWS : instances en cours d'exécution
aws ec2 describe-instances | jq -r '.Reservations[].Instances[] | select(.State.Name=="running") | .InstanceId'

# API GitHub : dépôts + étoiles
curl -s https://api.github.com/users/octocat/repos | jq '.[] | {name, stars: .stargazers_count}'

# Chaîner vers une commande
curl -s api | jq -r '.items[].id' | xargs -n1 traiter

# Test d'erreur dans un script
jq -e '.error' response.json && exit 1

# Fusionner plusieurs fichiers JSON
jq -s '.' *.json
```

## Pièges

> [!warning] À garder en tête
> - Un champ **absent** renvoie `null` sans erreur — prévoir `//` pour les valeurs par défaut.
> - Index **base 0** ; hors bornes → `null`, pas d'erreur.
> - Sans `-r`, les guillemets restent dans la sortie.
> - Gros fichiers (Go) : utiliser `--stream` plutôt que de tout charger.
> - Inversement : ne pas éditer du JSON avec sed — jq est fait pour ça (et `yq` pour le YAML).

## Points clés

- **`jq '.'`** : pretty-print ; **`.clé`**, **`.[]`**, **`.[n]`** : naviguer, itérer, indexer (base 0).
- **`select()`** filtre, **`map()`** transforme, **`del()`** supprime, **`{…}`** reconstruit — les 4 verbes du quotidien.
- **`-r`** pour une sortie shell propre ; **`--arg`** pour injecter des variables sans casse de quoting.
- **`//`** fournit une valeur par défaut — un champ manquant renvoie `null`, jamais d'erreur.
- **`-e`** rend jq scriptable (code de retour) ; **`-s`** fusionne plusieurs JSON ; **`--stream`** pour les très gros volumes.
- Version **≥ 1.8.2** sur des données non fiables (CVE des 1.7.x).
- Doc : jqlang.org/manual — bac à sable : play.jqlang.org.

## Liens

- [[Pipes, redirections & filtres]] · [[awk (traiter des colonnes)]] · [[sed (éditer un flux)]] · [[Redirections avancées, xargs & parallel]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [jq — référence](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/jq/)
