---
created: 03.08.2026 | 10:05
tags:
  - linux
  - curl
  - wget
  - httpie
  - http
  - téléchargement
---

# curl, wget & httpie (télécharger, requêter)

Trois outils en ligne de commande pour parler HTTP : **wget** télécharge (redirections et reprise automatiques), **curl** dialogue avec les APIs (il fait exactement ce qu'on lui demande, rien d'implicite), et **httpie** offre une syntaxe lisible orientée développeur. Ils s'intègrent naturellement dans [[Scripter en Bash]] et [[Pipes, redirections & filtres]].

## Philosophie : quel outil pour quoi ?

| Capacité | curl | wget | httpie |
|---|---|---|---|
| Reprise de téléchargement | Manuelle (`-C -`) | Automatique (`-c`) | `--download` |
| Suivi des redirections | Manuel (`-L`) | Automatique | Automatique |
| Téléchargement récursif / miroir | Non | Oui (`-r`, `-m`) | Non |
| Requêtes REST (POST, PUT…) | Excellent | Basique | Excellent, très lisible |
| Disponibilité par défaut | Quasi partout | Pas toujours | À installer |

> [!tip] Règle pratique
> **wget** pour un téléchargement simple, un miroir de site ou une reprise facile ; **curl** pour les scripts, les APIs et le diagnostic ; **httpie** pour explorer une API depuis le terminal avec un confort maximal.

## curl — télécharger

```bash
# Téléchargement basique : -L suit les redirections, -O garde le nom distant
curl -L -O https://example.com/fichier.tar.gz

# Nom de sortie choisi
curl -o page.html https://example.com

# Le combo "mode script" : échec propre si HTTP >= 400 (-f), silencieux (-s),
# mais erreurs affichées (-S), redirections suivies (-L)
curl -fsSL https://example.com/install.sh -o install.sh

# Reprendre un téléchargement interrompu
curl -L -C - -O https://example.com/archive.tar.gz

# Barre de progression lisible / limiter la bande passante
curl -L -O --progress-bar https://example.com/archive.tar.gz
curl --limit-rate 500k -O https://example.com/file.zip
```

> [!warning] Sans `-f`, un 404 renvoie 0
> Par défaut, curl considère un `404` comme un succès (code retour 0) : le script continue avec un fichier vide ou une page d'erreur. Ajoutez toujours `-f` dans les scripts. Et sans `-L`, vous récupérez la page de redirection, pas le fichier.

> [!warning] Jamais `curl … | sudo bash`
> C'est exécuter en root du code non relu venu du réseau. Téléchargez (`-o`), relisez, puis exécutez.

## curl — requêtes API et authentification

```bash
# GET (défaut) / méthodes explicites
curl https://api.example.com/users
curl -X DELETE https://api.example.com/users/1

# POST formulaire et POST JSON
curl -d "name=John&age=30" https://api.example.com/users
curl -X POST -H "Content-Type: application/json" \
  -d '{"email":"test@example.com"}' https://api.example.com/users

# Authentification
curl -u utilisateur:mot_de_passe https://nexus.example.com/repository/   # HTTP Basic
curl -H "Authorization: Bearer ${API_TOKEN}" https://api.example.com/resource
curl -H "X-API-Key: $KEY" https://api.service.com

# Upload multipart / FTP / SFTP
curl -F "file=@upload.txt" https://example.com/upload
curl -u ftpuser:pass ftp://ftp.example.com/file.txt -O
curl -T file.txt -u user:pass sftp://sftp.example.com/path/

# Cookies (sauver puis rejouer une session)
curl -c cookies.txt https://app.com/login
curl -b cookies.txt https://app.com/dashboard

# Proxy / User-Agent
curl -x http://proxy.local:3128 https://example.com
curl -A "Mozilla/5.0 ..." https://example.com
```

> [!tip] Secrets
> Ne mettez jamais d'identifiants en dur : variables d'environnement (`export TOKEN=…`), fichiers en `chmod 600`, ou secrets de CI/CD. Un `~/.curlrc` peut stocker des options persistantes (`--header=…`), et `curl -K config.conf` charge un fichier de config dédié. Évitez `--insecure`/`-k` en production — préférez `--cacert` pour une CA interne.

## curl — diagnostic

```bash
curl -I https://example.com/        # En-têtes seuls (requête HEAD)
curl -v https://example.com/        # Verbose : DNS, TLS, tous les en-têtes
curl --trace trace.txt https://example.com   # Trace complète dans un fichier

# Code HTTP seul (health checks)
curl -o /dev/null -s -w "%{http_code}\n" https://example.com/

# Métriques de performance
curl -w "\nCode: %{http_code}\nTime: %{time_total}s\n" -o /dev/null https://example.com
```

```bash
# Récupérer la dernière release GitHub d'un outil
VERSION=$(curl -fsSL https://api.github.com/repos/jqlang/jq/releases/latest \
  | grep '"tag_name"' | cut -d'"' -f4)
curl -LO "https://github.com/jqlang/jq/releases/download/${VERSION}/jq-linux-amd64"
```

## wget — télécharger simplement

```bash
wget https://example.com/fichier.tar.gz          # suit les redirections tout seul
wget -c https://example.com/archive-10go.tar.gz  # reprise (bien plus simple que curl)
wget -O mon-fichier.tar.gz https://example.com/release-1.0.tar.gz  # renommer
wget -q https://example.com/fichier.tar.gz       # silencieux total
wget --limit-rate=1m https://example.com/archive.tar.gz
wget -i liste.txt                                # URLs lues depuis un fichier
wget -P ~/downloads/ https://example.com/f.iso   # dossier de destination
wget --spider https://example.com/f.iso          # tester l'URL sans télécharger
wget --tries=2 --timeout=10 https://example.com/f.tar.gz  # bornes prévisibles
```

> [!warning] Pièges wget
> - `-q` masque **tout**, y compris les erreurs : en script, testez le code retour (`0` = OK, `4` = échec réseau, `8` = erreur serveur type 404/500), ou préférez `-nv`.
> - wget ne remplace pas un fichier existant : il crée `fichier.1`, `fichier.2`… Utilisez `-nc` pour ignorer l'existant.
> - Le globbing natif ne marche qu'en FTP : en HTTP, utilisez l'expansion du shell (`file-0{1..5}.csv`).
> - Par défaut wget retente 20 fois — bornez avec `--tries=2`.

### Téléchargement récursif / miroir (wget uniquement)

```bash
wget -r -np -nH --cut-dirs=1 https://example.com/docs/
# -r : récursif | -np : ne pas remonter | -nH : pas de dossier au nom de l'hôte
# --cut-dirs=1 : supprime le premier niveau de chemin

wget -m -k -p https://example.com/docs/
# -m = -r -N -l inf --no-remove-listing (miroir)
# -k : réécrit les liens pour navigation hors-ligne | -p : récupère images/CSS/JS
```

### Authentification wget

```bash
wget --http-user=bob --http-password=$PASS https://intranet/f.tar.gz
wget --header="Authorization: Bearer $TOKEN" https://api.example.com/artefact
wget --save-cookies c.txt --keep-session-cookies --post-data 'user=x&pass=y' https://app/login
wget --load-cookies c.txt https://app/export.csv
```

> [!tip]
> Les identifiants récurrents vont dans `~/.netrc` (mode 600) ou `~/.wgetrc` (paires clé=valeur : proxy, timeouts, limite de débit), jamais en clair sur la ligne de commande. L'option `-e` applique une directive wgetrc ponctuellement.

## httpie — l'API depuis le terminal

Installation : `apt install httpie`, `brew install httpie` ou `pip install --upgrade httpie` ; vérifier avec `http --version`. Sortie colorée, JSON automatique.

```bash
http GET https://jsonplaceholder.typicode.com/posts/1
http GET https://jsonplaceholder.typicode.com/posts userId==1      # paramètre de query
http POST https://api.example.com/posts title="Test" body="Contenu" userId:=1
http PUT https://api.example.com/posts/1 title="Maj"
http DELETE https://api.example.com/posts/1
http -f POST https://example.com/form login=admin password=1234    # formulaire
http -f POST https://example.com/upload file@/path/to/file.txt    # upload
```

Indicateurs de type dans la syntaxe :

| Syntaxe | Signification |
|---|---|
| `clé=valeur` | Champ JSON (chaîne) |
| `clé:=valeur` | JSON brut (nombre, booléen, objet) |
| `Clé:valeur` | En-tête HTTP |
| `clé==valeur` | Paramètre d'URL (query string) |
| `champ@fichier` | Fichier joint |

```bash
# Authentification et sessions persistantes
http -a username:password GET https://example.com/protected
http GET https://api.example.com/secure Authorization:"Bearer $TOKEN"
http --session=mysession -a admin:secret https://example.com/login
http --session=mysession https://example.com/protected

# Options utiles
http --print=hb GET https://example.com     # en-têtes + corps
http --offline POST https://api.x data=test # prévisualiser sans envoyer
http --download GET https://example.com/file.zip
http --check-status --timeout=5 GET https://api.example.com/health || echo "KO"
http --verify=no GET https://self-signed.local   # dev uniquement

# Chaînage avec jq
http GET https://api.example.com/version | jq .version
```

> [!warning] Pièges httpie
> Oublier `:=` envoie les nombres comme chaînes ; sans `--session` l'authentification est perdue entre requêtes ; sans `--check-status` un 500 passe inaperçu dans un script.

## Vérifier après téléchargement

```bash
sha256sum -c archive.tar.gz.sha256
```

Réflexe systématique pour les binaires et ISO — détails dans [[Vérifier l'intégrité d'un fichier (checksums)]].

## Dépannage courant

| Symptôme | Cause | Solution |
|---|---|---|
| `curl: (6) Could not resolve host` | DNS / URL erronée | Vérifier l'URL, `/etc/resolv.conf` |
| `curl: (7) Failed to connect` | Port fermé / pare-feu | Vérifier que le service écoute |
| `curl: (35)/(60) SSL error` | Certificat non reconnu | Installer `ca-certificates` ; `-k` seulement en dev |
| Code 0 malgré 404 (curl) | `-f` absent | Ajouter `-f` |
| HTTP 401 / 403 | Identifiants / droits | Vérifier `-u`, token, permissions |
| HTTP 429 | Rate limiting | Espacer les requêtes |
| Téléchargement très lent | Réseau saturé | `--limit-rate` |

## Points clés

- **`curl -fsSL`** est le quadruplé indispensable en script : échec propre, silence, erreurs visibles, redirections suivies.
- **Sans `-f`, curl renvoie 0 sur un 404** — piège n°1 des scripts de déploiement.
- **`wget -c`** reprend un gros téléchargement là où il s'était arrêté, automatiquement.
- **Seul wget sait faire du récursif/miroir** (`-r`, `-m -k -p`) ; curl ne le fait pas.
- **Ne jamais piper curl dans `sudo bash`** : télécharger, relire, puis exécuter.
- **Codes retour wget** : 0 OK, 4 réseau, 8 erreur serveur — à tester quand `-q`/`-nv` est actif.
- **httpie** : `=` chaîne, `:=` JSON brut, `==` query, `:` header, `@` fichier ; `--check-status` en script.
- **Secrets hors ligne de commande** : variables d'environnement, `.netrc`/`.curlrc`/`.wgetrc` en mode 600.

## Liens

- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- [[Vérifier l'intégrité d'un fichier (checksums)]] — valider ce qu'on vient de télécharger
- [[scp & sftp (copier via SSH)]] · [[rsync (synchroniser)]] — transferts via SSH plutôt que HTTP
- [[Scripter en Bash]] · [[Pipes, redirections & filtres]] · [[Le shell & se connecter (SSH)]]
- Sources : [Télécharger des fichiers](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/telecharger-fichiers/) · [référence curl](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/curl/) · [référence wget](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/wget/) · [référence httpie](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references/httpie/)
