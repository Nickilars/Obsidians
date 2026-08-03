---
created: 03.08.2026 | 09:40
tags:
  - linux
  - cli
  - regex
---
# Expressions régulières (bases)

Les **regex POSIX** sont le langage de motifs commun à [[Rechercher (find, grep)|grep]], [[sed (éditer un flux)|sed]] et [[awk (traiter des colonnes)|awk]]. Deux dialectes coexistent — **BRE** (basique) et **ERE** (étendue) — et la moitié des « bugs » de regex viennent de leur confusion.

## Les briques de base

| Élément | Sens |
|---|---|
| `.` | n'importe quel caractère (sauf saut de ligne) |
| `^` | début de ligne (ancre) |
| `$` | fin de ligne (ancre) |
| `^$` | ligne vide |
| `[0-9]`, `[a-zA-Z]` | classe de caractères (plage) |
| `[^0-9]` | classe **négative** (tout sauf des chiffres) |
| `\.` | un point **littéral** |

> [!info] Les ancres ne « consomment » rien
> `^` et `$` ne matchent pas un caractère : elles **fixent la position** où le motif doit s'appliquer. `^root` = ligne commençant par root ; `bash$` = ligne finissant par bash.

## Classes POSIX (portables partout)

| Classe | Équivaut à |
|---|---|
| `[[:digit:]]` | `[0-9]` |
| `[[:alpha:]]` | lettres |
| `[[:alnum:]]` | lettres + chiffres |
| `[[:space:]]` | espaces, tabulations |
| `[[:upper:]]` / `[[:lower:]]` | majuscules / minuscules |

> [!warning] `\d` n'existe pas en POSIX
> Les raccourcis type Perl (`\d`, `\w`) ne sont pas garantis dans grep/sed : écrire `[0-9]` ou `[[:digit:]]`.

## Quantificateurs : BRE vs ERE

| Sens | BRE (grep, sed) | ERE (`grep -E`, `sed -E`, awk) |
|---|---|---|
| 0 ou plus | `*` | `*` |
| 1 ou plus | `\+` | `+` |
| 0 ou 1 | `\?` | `?` |
| exactement n | `\{n\}` | `{n}` |
| entre n et m | `\{n,m\}` | `{n,m}` |
| alternative (OU) | — | `\|` → `|` |
| groupe | `\( \)` | `( )` |

> [!tip] Règle pratique
> Dès qu'un motif utilise `+ ? {n} | ( )`, passer en **ERE** avec `grep -E` ou `sed -E` : la syntaxe devient lisible, sans forêt de backslashes. awk est en ERE nativement.

## Avec grep

```bash
grep -E '[45][0-9]{2}' access.log        # codes HTTP 4xx/5xx
grep -iE 'error|warning' app.log         # OU, insensible à la casse
grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' access.log   # -o : n'extraire QUE le match
# Top des IP d'un log : extraction + comptage
grep -oE '^[0-9.]+' access.log | sort | uniq -c | sort -rn | head -5
```

## Avec sed : capture et réécriture

```bash
# Groupes ( ) capturés, réinjectés avec \1 \2 \3
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/' dates.txt   # ISO → JJ/MM/AAAA
```

## Avec awk

```bash
awk '/^192\.168\.1\./ {print}' hosts        # motif ERE natif
awk '$9 ~ /^[45]/' access.log               # ~ : le champ matche la regex
awk '$1 !~ /^#/' f.conf                     # !~ : ne matche PAS
```

## Pièges classiques

> [!warning] Les deux erreurs qui coûtent cher
> 1. **Le point non échappé** : `192.168.1.1` matche aussi `192x168y1z1`. Toujours `\.` pour un point littéral (IP, noms de domaine, extensions).
> 2. **La gourmandise** : les quantificateurs prennent le **plus long** match possible. `<.*>` avale tout jusqu'au dernier `>` de la ligne ; préférer une classe négative : `<[^>]*>`.

## Cas d'usage admin

- Extraire le top des IP actives d'un log d'accès (`grep -oE` + [[sort, uniq & wc (trier, compter, dédoublonner)|sort/uniq]]).
- Filtrer erreurs/avertissements avec alternance insensible à la casse.
- Valider les ports ouverts dans la sortie de `ss`.
- Nettoyer un fichier de conf (commentaires `^#`, lignes vides `^$`) avec [[sed (éditer un flux)|sed]].

## Points clés

- **BRE vs ERE** : mêmes concepts, syntaxe différente pour `+ ? {} | ()` — passer en `-E` dès que le motif se complique.
- **Ancres** `^` et `$` fixent la position sans consommer de caractère ; `^$` = ligne vide.
- **Classes POSIX** (`[[:digit:]]`…) = portabilité maximale ; **`\d` n'existe pas**.
- **Échapper le point** (`\.`) dans les IP et noms de fichiers, sinon il matche tout.
- Les quantificateurs sont **gourmands** : préférer `[^x]*` à `.*` pour borner un match.
- **`grep -oE`** extrait uniquement la portion qui matche — parfait avant `sort | uniq -c`.
- awk matche en ERE natif avec `~` et `!~` sur des champs précis.

## Liens

- [[Rechercher (find, grep)]] · [[sed (éditer un flux)]] · [[awk (traiter des colonnes)]] · [[sort, uniq & wc (trier, compter, dédoublonner)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Regex de base](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/regex-base/)
