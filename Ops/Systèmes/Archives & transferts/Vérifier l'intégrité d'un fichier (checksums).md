---
created: 03.08.2026 | 15:34
tags:
  - linux
  - checksum
  - sécurité
  - gpg
  - intégrité
---

# Vérifier l'intégrité d'un fichier (checksums)

Après un téléchargement avec [[curl, wget & httpie (télécharger, requêter)]] ou un transfert via [[scp & sftp (copier via SSH)]], une empreinte cryptographique (checksum) prouve que le fichier n'a pas été altéré, et une signature GPG prouve qu'il vient bien de son auteur. Deux garanties distinctes, deux outils.

## Intégrité vs authenticité

| Garantie | Question posée | Outil |
|---|---|---|
| **Intégrité** | Le fichier a-t-il été modifié/corrompu ? | `sha256sum` & co |
| **Authenticité** | Vient-il vraiment de l'auteur attendu ? | Signature GPG |

> [!warning] Un checksum seul ne prouve pas l'authenticité
> Un attaquant qui remplace le fichier peut aussi remplacer le `.sha256` publié à côté. Le checksum détecte la corruption ; seule la **signature GPG** garantit la provenance.

## Choisir son algorithme

| Algorithme | Commande | Bits | Statut |
|---|---|---|---|
| MD5 | `md5sum` | 128 | Cassé cryptographiquement — à éviter |
| SHA-1 | `sha1sum` | 160 | Déprécié — attaques pratiques connues |
| SHA-256 | `sha256sum` | 256 | **Standard actuel** |
| SHA-512 | `sha512sum` | 512 | Archives critiques |

> [!info]
> `md5sum` reste acceptable uniquement pour détecter une corruption *accidentelle* sur un réseau interne de confiance. Pour tout le reste : `sha256sum`.

## sha256sum au quotidien

```bash
# Générer une empreinte
sha256sum archive.tar.gz
# → a3f8c9d1e2b4...  archive.tar.gz

# Vérifier contre un fichier .sha256 fourni
sha256sum -c projet-1.0.tar.gz.sha256
# → projet-1.0.tar.gz: OK   (ou FAILED)

# Vérifier un seul fichier dans un gros SHA256SUMS
sha256sum -c SHA256SUMS 2>/dev/null | grep projet-1.0

# Vérifier une empreinte copiée à la main
echo "a3f8c9...12345678  archive.tar.gz" | sha256sum -c
```

> [!warning] Deux espaces obligatoires
> Le format des fichiers de checksums exige exactement **deux espaces** entre le hash et le nom de fichier (`HASH␣␣fichier`). Et le nom doit correspondre exactement, sinon `FAILED open or read`.

### Comparer deux fichiers bit à bit

```bash
sha256sum fichier-original.tar.gz fichier-copie.tar.gz
# hashes identiques = contenus identiques, quelles que soient les métadonnées
```

```bash
#!/bin/bash
# Script de comparaison réutilisable
SRC=$(sha256sum "$1" | cut -d' ' -f1)
DST=$(sha256sum "$2" | cut -d' ' -f1)
if [ "$SRC" = "$DST" ]; then
  echo "Fichiers identiques : $1"
else
  echo "DIFFÉRENCE DÉTECTÉE" >&2
  exit 1
fi
```

(voir [[Scripter en Bash]] pour les codes retour et [[Pipes, redirections & filtres]] pour `cut`)

## Authenticité avec GPG

Workflow complet pour un outil téléchargé :

```bash
# 1. Récupérer fichier, checksum et signature
wget https://example.com/outil-1.0.tar.gz
wget https://example.com/outil-1.0.tar.gz.sha256
wget https://example.com/outil-1.0.tar.gz.sig

# 2. Importer la clé publique de l'auteur
gpg --keyserver keys.openpgp.org --recv-keys 0xABCDEF1234567890
# ou depuis une URL
curl -fsSL https://example.com/release-signing-key.asc | gpg --import

# 3. Vérifier l'intégrité
sha256sum -c outil-1.0.tar.gz.sha256

# 4. Vérifier la signature
gpg --verify outil-1.0.tar.gz.sig outil-1.0.tar.gz
```

Sortie attendue :

```
gpg: Good signature from "Auteur <auteur@example.com>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
```

> [!tip] Le WARNING est normal
> `Good signature` = le fichier correspond bien à la signature. Le WARNING signale simplement que vous n'avez pas encore certifié la clé dans votre trousseau — pour un outil critique, vérifiez l'empreinte de la clé via un canal indépendant (site officiel, documentation, réseaux de l'auteur).

> [!warning] `BAD signature`
> Fichier altéré ou signature d'un autre fichier : **ne pas utiliser le fichier**, il est potentiellement compromis.

## Cas pratiques

### Vérifier une ISO Ubuntu

```bash
wget https://releases.ubuntu.com/24.04/ubuntu-24.04-live-server-amd64.iso
wget https://releases.ubuntu.com/24.04/SHA256SUMS
wget https://releases.ubuntu.com/24.04/SHA256SUMS.gpg
gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys 0x843938DF228D22F7B3742BC0D94AA3F0EFE21092
gpg --verify SHA256SUMS.gpg SHA256SUMS          # authenticité du fichier de sommes
sha256sum -c SHA256SUMS 2>/dev/null | grep ubuntu-24.04-live-server-amd64
```

### Protéger ses sauvegardes

```bash
# Au moment de la sauvegarde (voir tar & compression)
sha256sum /var/backup/home-2026-04-09.tar.gz > /var/backup/home-2026-04-09.sha256

# Plus tard, AVANT toute restauration
sha256sum -c /var/backup/home-2026-04-09.sha256
```

> [!tip] Stocker les checksums ailleurs
> Conservez les fichiers `.sha256` **séparément** des archives (autre disque, autre serveur) : si le support de stockage corrompt l'archive, il ne corrompra pas la preuve en même temps.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `sha256sum: FAILED open or read` | Fichier absent / nom différent | Faire correspondre le nom exact du `.sha256` |
| `gpg: No public key` | Clé non importée | `gpg --recv-keys <ID>` |
| `gpg: BAD signature` | Fichier altéré | Ne pas utiliser le fichier |
| Keyserver injoignable | Serveur indisponible | Essayer `keyserver.ubuntu.com` ou une autre source |

## Points clés

- **Intégrité ≠ authenticité** : le checksum détecte l'altération, la signature GPG prouve la provenance.
- **`sha256sum` est le standard** ; MD5 et SHA-1 sont cassés, SHA-512 pour le critique.
- **`sha256sum -c fichier.sha256`** = vérification en une commande, sortie `OK`/`FAILED`.
- **Format strict** : deux espaces entre hash et nom de fichier, nom exact obligatoire.
- **`gpg --verify`** après import de la clé publique ; le WARNING de confiance est normal, `BAD signature` est rédhibitoire.
- **Vérifier l'empreinte de la clé** via un canal indépendant pour les outils critiques.
- **Générer un `.sha256` pour chaque sauvegarde** et le stocker séparément de l'archive.
- **Vérifier avant de restaurer ou d'installer**, jamais après.

## Liens

- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- [[curl, wget & httpie (télécharger, requêter)]] — l'étape d'avant : télécharger
- [[tar & compression (archiver, restaurer)]] — protéger ses archives de sauvegarde
- [[rsync (synchroniser)]] · [[scp & sftp (copier via SSH)]] — vérifier après transfert
- [[Scripter en Bash]] · [[Pipes, redirections & filtres]]
- Source : [Intégrité des fichiers — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/integrite-fichier/)
