---
created: 03.08.2026 | 10:05
tags:
  - linux
  - cli
  - texte
---
# cut, tr & paste (transformer du texte)

Trois petits outils complémentaires pour remodeler du texte en [[Pipes, redirections & filtres|pipe]] : **`cut`** découpe des colonnes, **`tr`** traduit/supprime des caractères, **`paste`** recolle des colonnes. Quand les colonnes deviennent irrégulières, on passe à [[awk (traiter des colonnes)|awk]].

## `cut` — extraire des colonnes

Deux modes : par **champs délimités** (`-d` + `-f`) ou par **positions de caractères** (`-c`).

```bash
cut -d: -f1 /etc/passwd              # champ 1, délimiteur ":"
cut -d: -f1,3,5 /etc/passwd          # plusieurs champs
cut -d: -f1-3 /etc/passwd            # plage 1 à 3
cut -d: -f4- /etc/passwd             # du champ 4 à la fin (-f -3 : du début au 3)
cut -c1-15 app.log                   # caractères 1 à 15 (colonnes fixes)
cut -d: -f3 --complement /etc/passwd # tout SAUF le champ 3 (GNU)
cut -d: -f1 -s f.txt                 # -s : ignorer les lignes sans délimiteur
cut -d: -f1,7 --output-delimiter=';' /etc/passwd   # changer le séparateur de sortie
```

| Option | Effet |
|---|---|
| `-d'X'` | délimiteur d'entrée (**tabulation par défaut !**) |
| `-f N,M / N-M / N-` | sélection de champs |
| `-c N-M` | plage de caractères |
| `-s` | omettre les lignes sans délimiteur |
| `--complement` | inverser la sélection |
| `--output-delimiter` | séparateur de sortie |

> [!warning] Pièges de cut
> - Le délimiteur par défaut est la **tabulation**, pas l'espace : sans `-d`, un CSV ressort entier.
> - Plusieurs espaces consécutifs = plusieurs délimiteurs (champs vides) — cas typique où **awk gagne**.
> - `cut` **ne réordonne jamais** : `-f3,1` sort quand même `1,3`.
> - Champ inexistant → résultat **vide, sans erreur**.
> - `-c` compte des **octets** : les accents/UTF-8 multi-octets sont massacrés.
> - Pas de gestion des guillemets CSV (virgule dans un champ quoté = faux découpage).

## `tr` — traduire ou supprimer des caractères

`tr` lit **uniquement stdin** (jamais un fichier en argument) et travaille caractère par caractère.

```bash
tr 'A-Z' 'a-z' < f.txt               # majuscules → minuscules
tr '[:upper:]' '[:lower:]' < f.txt   # idem, classes POSIX
tr -d '\r' < script.sh > propre.sh   # -d : SUPPRIMER (ici les \r Windows)
tr -s ' ' < f.txt                    # -s : compresser les répétitions (espaces multiples → 1)
tr ' ' '\n' < liste.txt              # espaces → sauts de ligne (une valeur par ligne)
tr -d '[:punct:]' < f.txt            # supprimer la ponctuation
```

> [!tip] Nettoyer un fichier venu de Windows
> `tr -d '\r' < fichier.txt > propre.txt` est le dépannage express avant d'installer `dos2unix`. Pour **voir** les caractères invisibles (`^I` = tab, `^M` = \r) : `cat -A fichier`.

## `paste` — fusionner des colonnes

```bash
paste noms.txt emails.txt            # côte à côte, séparés par une tabulation
paste -d',' noms.txt emails.txt      # délimiteur personnalisé
paste -s -d',' services.txt          # -s : TOUT sur une seule ligne (liste inline)
paste <(cut -d: -f1 /etc/passwd) <(cut -d: -f7 /etc/passwd)   # sorties de commandes
```

> [!info] `<(commande)`
> La substitution de processus (voir [[Redirections avancées, xargs & parallel]]) fait passer la sortie d'une commande pour un fichier — paste assemble ainsi des colonnes sans fichier temporaire.

## Pipelines admin typiques

```bash
# IP des connexions SSH actives
ss -tn state established | awk '{print $4}' | cut -d: -f1 | sort -u

# /etc/passwd → CSV (login, uid, shell)
cut -d: -f1,3,7 --output-delimiter=',' /etc/passwd

# Compter les valeurs uniques d'une colonne CSV
cut -d',' -f3 data.csv | sort | uniq -c

# Liste de services sur une ligne pour systemctl
paste -s -d' ' services.txt | xargs systemctl status
```

## Dépannage

| Symptôme | Cause probable | Correctif |
|---|---|---|
| `cut` sort la ligne entière | mauvais `-d` (tab par défaut) | `cat -A` pour voir le vrai séparateur |
| champs vides | numéro > nb de colonnes | compter : `head -1 \| tr ',' '\n' \| wc -l` |
| `tr` ne sort rien | lancé sans pipe/redirection | `tr` lit stdin : `< fichier` ou pipe |
| colonnes `paste` décalées | fichiers de tailles différentes | vérifier avec `wc -l` |

## Points clés

- **`cut -d -f`** = colonnes délimitées ; **`-c`** = positions fixes ; délimiteur par défaut = **tabulation**.
- `cut` **ne réordonne pas** les champs et échoue en silence — colonnes irrégulières ou tri de champs → **awk**.
- **`tr`** traduit (`'A-Z' 'a-z'`), supprime (`-d`) ou compresse (`-s`) des **caractères** — et ne lit que **stdin**.
- **`tr -d '\r'`** : le nettoyage express des fins de ligne Windows ; `cat -A` révèle les invisibles.
- **`paste`** colle des fichiers en colonnes ; **`-s`** aplatit en une seule ligne ; `<(cmd)` évite les fichiers temporaires.
- Tester le découpage sur **une seule ligne** d'abord : `head -1 f.csv | cut -d',' -f2`.

## Liens

- [[awk (traiter des colonnes)]] · [[sort, uniq & wc (trier, compter, dédoublonner)]] · [[Pipes, redirections & filtres]] · [[sed (éditer un flux)]] · [[Redirections avancées, xargs & parallel]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Transformer du texte](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/transformer-texte/) · [cut — référence](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/cut/)
