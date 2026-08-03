---
created: 03.08.2026 | 09:15
tags:
  - linux
  - cli
  - sed
  - texte
---
# sed (éditer un flux)

**`sed`** (*stream editor*) transforme du texte **sans ouvrir d'éditeur** : il lit un flux ligne par ligne, applique des règles, et écrit le résultat. C'est l'outil roi du rechercher-remplacer scriptable — parfait en [[Pipes, redirections & filtres|pipe]] ou dans un [[Scripter en Bash|script]], là où [[Éditer un fichier (vi & nano)|vi/nano]] exigeraient une session interactive.

## Syntaxe générale

```bash
sed [OPTIONS] 'COMMANDE' fichier      # ou : commande | sed '...'
```

| Option | Effet |
|---|---|
| `-n` | supprime l'affichage automatique (à combiner avec `p`) |
| `-i` | modifie le fichier **en place** (destructif !) |
| `-i.bak` | en place + sauvegarde `.bak` de l'original |
| `-E` | regex **étendues** (ERE : `+ ? {n} \|` sans backslash) |
| `-e` | enchaîner plusieurs commandes en une passe |
| `-f script.sed` | lire les commandes depuis un fichier |

## La commande `s` — substitution

```bash
sed 's/erreur/warning/' log.txt       # 1re occurrence de CHAQUE ligne seulement
sed 's/erreur/warning/g' log.txt      # g = TOUTES les occurrences
sed 's/erreur/warning/gi' log.txt     # i = insensible à la casse (GNU)
sed 's/erreur/warning/2' log.txt      # seulement la 2e occurrence par ligne
sed 's/[0-9]\+/(&)/' f.txt            # & = le texte capturé, réutilisé tel quel
```

> [!warning] Oublier `/g`
> Sans le drapeau `g`, seule la **première** occurrence de chaque ligne est remplacée. C'est le piège n°1 : le remplacement semble « partiel » alors qu'il fonctionne exactement comme demandé.

> [!tip] Changer de délimiteur
> Le `/` n'est pas obligatoire : n'importe quel caractère qui suit `s` fait office de délimiteur. Pour remplacer des chemins, `sed 's|/usr/local|/opt|g'` évite d'échapper chaque slash.

## Cibler des lignes : les adresses

Une commande peut être précédée d'une **adresse** qui restreint son champ d'action.

| Adresse | Cible |
|---|---|
| `5` | la ligne 5 |
| `$` | la dernière ligne |
| `1,10` | les lignes 1 à 10 |
| `/motif/` | les lignes contenant le motif |
| `/debut/,/fin/` | entre deux motifs |
| `/motif/!` | **inverse** : les lignes qui ne matchent pas |

```bash
sed '2s/foo/bar/' f.txt               # substituer seulement ligne 2
sed '/web/s/8080/8443/g' f.conf       # seulement sur les lignes contenant "web"
sed '10,20s/old/new/g' f.txt          # sur une plage de lignes
```

## Autres commandes

```bash
sed '/DEBUG/d' app.log                # d : supprimer les lignes qui matchent
sed '/^$/d' f.txt                     # supprimer les lignes vides
sed '/^#/d' f.conf                    # supprimer les commentaires
sed '3d' f.txt                        # supprimer la ligne 3
sed -n '/ERROR/p' log.txt             # p (+ -n) : n'afficher QUE les matchs (≈ grep)
sed '1i\# En-tête' f.txt              # i\ : insérer AVANT la ligne visée
sed '$a\# Pied de page' f.txt         # a\ : ajouter APRÈS la ligne visée
sed '/motif/c\ligne de remplacement' f.txt   # c\ : remplacer la ligne entière
sed '10q' f.txt                       # q : arrêter le traitement (ici après la ligne 10)
```

## Enchaîner et capturer

```bash
# Plusieurs transformations en une passe (-e)
sed -e '/^#/d' -e '/^$/d' -e 's/ *= */=/g' app.conf

# Groupes de capture (-E) : \1 \2 \3 réinjectent les groupes
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/' dates.txt   # ISO → JJ/MM/AAAA
sed 's/\([0-9]*\)/ID:\1/' f.txt       # en BRE, les parenthèses s'échappent : \( \)
```

## Modifier en place — le workflow sûr

1. **Prévisualiser** sans `-i` : `sed 's/old/new/g' f.conf`
2. Vérifier les lignes visées : `grep -n 'old' f.conf` ou `sed -n '/old/=' f.conf`
3. Appliquer **avec backup** : `sed -i.bak 's/old/new/g' f.conf`
4. Contrôler avec [[diff (comparer des fichiers)|diff]] : `diff f.conf.bak f.conf`

> [!warning] `-i` est irréversible
> Sans `.bak`, l'original est écrasé : une regex mal écrite peut corrompre un fichier de conf. Toujours tester sans `-i` d'abord. Sur macOS/BSD, la syntaxe diffère (`sed -i ''`), et `-i` sur un lien symbolique le remplace par un fichier réel (GNU : `--follow-symlinks`).

## Pièges classiques

> [!warning] Les pièges à connaître
> - **BRE vs ERE** : sans `-E`, `+ ? { } |` sont littéraux (ou s'échappent `\+`). Voir [[Expressions régulières (bases)]].
> - **`\d` n'existe pas** en POSIX : écrire `[0-9]` ou `[[:digit:]]`.
> - **`.` non échappé** matche n'importe quel caractère — écrire `192\.168` pour une IP.
> - **Regex gourmandes** : `.*` avale trop ; préférer une classe négative comme `[^>]*`.
> - **Fins de ligne Windows** : nettoyer d'abord avec `sed 's/\r$//'`.
> - **JSON/YAML/XML** : ne pas bricoler avec sed — utiliser [[jq (traiter du JSON)|jq]], `yq` ou `xmllint`. Multi-lignes complexes → [[awk (traiter des colonnes)|awk]].

## Cas d'usage admin

```bash
sed -i.bak 's/Listen 80/Listen 443/' httpd.conf           # changer un port
sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' sshd_config  # décommenter + forcer
sed -E 's/(password|api_key)=.*/\1=REDACTED/' app.env     # masquer des secrets
sed -e '/^#/d' -e '/^$/d' nginx.conf                      # conf sans commentaires ni vides
```

## Points clés

- **`s/motif/remplacement/drapeaux`** est la commande centrale ; **`g`** pour toutes les occurrences (piège n°1 si oublié).
- **`-i.bak`** pour modifier en place avec filet de sécurité — jamais `-i` seul sans avoir prévisualisé.
- Les **adresses** (`5`, `$`, `1,10`, `/motif/`, `!`) ciblent les lignes ; combinables avec `s`, `d`, `p`, `i\`, `a\`, `c\`, `q`.
- **`-E`** active les regex étendues ; `\1..\9` réinjectent les groupes capturés, `&` le match entier.
- **`-n` + `p`** transforme sed en grep sélectif ; **`-e`** enchaîne plusieurs règles en une passe.
- Changer de **délimiteur** (`s|…|…|`) quand le motif contient des `/`.
- sed = flux texte ligne par ligne ; pour JSON/YAML ou logique multi-lignes, prendre l'outil adapté.

## Liens

- [[Expressions régulières (bases)]] · [[Rechercher-remplacer dans des fichiers]] · [[awk (traiter des colonnes)]] · [[Pipes, redirections & filtres]] · [[diff (comparer des fichiers)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [sed — exploiter](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/sed/) · [sed — référence](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/sed/)
