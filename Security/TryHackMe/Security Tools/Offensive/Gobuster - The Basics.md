---
created: "02-octobre-2025 - 13:25"
status:
tags:
---

## Introduction
---

Gobuster est un outil offensif open source écrit en Golang. Il énumère les répertoires web, les sous-domaines DNS, les vhosts, les buckets Amazon S3 et Google Cloud Storage par force brute, en utilisant des listes de mots spécifiques et en traitant les réponses entrantes. De nombreux professionnels de la sécurité utilisent cet outil pour les tests d'intrusion, la chasse aux bogues et les évaluations de cybersécurité. Si l'on examine les phases du piratage éthique, on peut situer Gobuster entre les phases de reconnaissance et d'analyse.

Avant d'explorer Gobuster, discutons brièvement des concepts d'énumération et de force brute.

#### Enumeration
L'enumeration consiste à répertorier toutes les ressources disponibles, qu'elles soient accessibles ou non.

#### Brute Force
La force brute consiste à essayer toutes les possibilités jusqu'à ce qu'une correspondance soit trouvée. C'est comme avoir dix clés et les essayer toutes sur une serrure jusqu'à ce que l'une d'elles s'adapte

### Flags

- `-t` / `--threads`: Ce flag configure le nombre de threads à utiliser pour l'analyse. Chacun de ces threads envoie des requêtes avec un léger délai. Le nombre de threads par défaut est 10. Ce nombre peut être lent lors de l'utilisation de listes de mots volumineuses. Vous pouvez augmenter ou diminuer le nombre de threads en fonction des ressources système disponibles.
- `-w` / `--wordlist`: Le flag configure une liste de mots à utiliser pour l'itération. Chaque entrée de la liste de mots est associée à l'URL que vous avez incluse dans la commande.
- `--delay`: Ce flag définit le temps d'attente entre l'envoi de requêtes. Certains serveurs Web intègrent des mécanismes permettant de détecter l'énumération en examinant le nombre de requêtes reçues au cours d'une période donnée. Nous pouvons augmenter le délai entre les requêtes successives afin de simuler un trafic Web normal.
- `--debug`: Ce flag nous aide à résoudre les problèmes lorsque notre commande génère des erreurs inattendues.
- `-o` / `--output`: Ce flag écrit les résultats de l'énumération dans un fichier que nous choisissons.

#### Exemple

Voyons un exemple d'utilisation conjointe de ces commandes et indicateurs pour énumérer un répertoire web :

`gobuster dir -u "http://www.example.thm/" -w /usr/share/wordlists/dirb/small.txt -t 64`

- gobuster dir indique que nous allons utiliser le mode d'énumération des répertoires et des fichiers.
- -u « http://www.example.thm/ » indique à Gobuster que l'URL cible est http://example.thm/.
- -w /usr/share/wordlists/dirb/small.txt indique à Gobuster d'utiliser la liste de mots small.txt pour forcer les répertoires Web. Gobuster utilisera chaque entrée de la liste de mots pour former une nouvelle URL et envoyer une requête GET à cette URL. Si la première entrée de la liste de mots était images, Gobuster enverrait une requête GET à http://example.thm/images/.
- -t 64 définit le nombre de threads que Gobuster utilisera à 64. Cela améliore considérablement les performances.


## Use Cases: Directory and File Enumeration
___

#### Help

|Flag|Long Flag|Description|
|---|---|---|
|`-c`|`--cookies`|This flag configures a cookie to pass along each request, such as a session ID.|
|`-x`|`--extensions`|This flag specifies which file extensions you want to scan for. E.g., .php, .js|
|`-H`|`--headers`|This flag configures an entire header to pass along with each request.|
|`-k`|`--no-tls-validation`|This flag  skips the process that checks the certificate when https is used. It often happens for CTF events or test rooms like the ones on THM a self-signed certificate is used. This causes an error during the TLS check.|
|`-n`|`--no-status`|You can set this flag when you don’t want to see status codes of each response received. This helps keep the output on the screen clear.|
|`-P`|`password`|You can set this flag together with the --username flag to execute authenticated requests. This is handy when you have obtained credentials from a user.|
|`-s`|`--status-codes`|With this flag, you can configure which status codes of the received responses you want to display, such as 200, or a range like 300-400.|
|`-b`|`--status-codes-blacklist`|This flag allows you to configure which status codes of the received responses you don’t want to display. Configuring this flag overrides the -s flag.|
|`-U`|`--username`|You can set this flag together with the `--password` flag to execute authenticated requests. This is handy when you have obtained credentials from a user.|
|`-r`|`--followredirect`|This flags configures Gobuster to follow the redirect that it received as a response to the sent request. A HTTP redirect status code (e.g., 301 or 302) is used to redirect the client to a different URL.|
#### Comment utiliser le mode dir

Pour exécuter Gobuster en mode dir, utilisez le format de commande suivant :

`gobuster dir -u « http://www.example.thm » -w /path/to/wordlist`

Notez que la commande comprend également les indicateurs -u et -w, en plus du mot-clé dir. Ces deux indicateurs sont nécessaires pour que l'énumération des répertoires Gobuster fonctionne. Voyons un exemple pratique d'énumération des répertoires et des fichiers avec le mode dir de Gobuster :

`gobuster dir -u "http://www.example.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -r`

Cette commande analyse tous les répertoires situés à l'adresse www.example.thm à l'aide du fichier de mots directory-list-2.3-medium.txt. Examinons de plus près chaque partie de la commande :

- gobuster dir : configure Gobuster pour utiliser le mode d'énumération des répertoires et des fichiers.
- -u http://www.example.thm :
	- l'URL sera le chemin de base à partir duquel Gobuster commencera ses recherches. Ainsi, l'URL ci-dessus utilise le répertoire web racine. Par exemple, dans une installation Apache classique sous Linux, il s'agit de /var/www/html. Si vous disposez d'un répertoire « resources » et que vous souhaitez énumérer ce répertoire, vous devez définir l'URL comme suit : http://www.example.thm/resources. Vous pouvez également considérer cela comme http://www.example.thm/path/to/folder.
	- L'URL doit contenir le protocole utilisé, dans ce cas HTTP. Ceci est important et obligatoire. Si vous passez un protocole incorrect, l'analyse échouera.
	- Dans la partie hôte de l'URL, vous pouvez saisir soit l'adresse IP, soit le NOM D'HÔTE. Cependant, il est important de mentionner que lorsque vous utilisez l'adresse IP, vous pouvez cibler un site web différent de celui prévu. Un serveur web peut héberger plusieurs sites web à l'aide d'une seule adresse IP (cette technique est également appelée hébergement virtuel). Utilisez le NOM D'HÔTE si vous voulez être sûr.
	- Gobuster n'énumère pas de manière récursive. Ainsi, si les résultats affichent un chemin d'accès au répertoire qui vous intéresse, vous devrez énumérer ce répertoire spécifique.
- -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt configure Gobuster pour utiliser la liste de mots directory-list-2.3-medium.txt pour l'énumération. Chaque entrée de la liste de mots est ajoutée à l'URL configurée.
- -r configure Gobuster pour suivre les réponses de redirection reçues des requêtes envoyées. Si un code d'état 301 a été reçu, Gobuster naviguera vers l'URL de redirection incluse dans la réponse.

Voyons un deuxième exemple où nous utilisons le drapeau -x pour spécifier le type de fichiers que nous voulons énumérer :

`gobuster dir -u "http://www.example.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x .php,.js`

Cette commande recherchera les répertoires situés à l'adresse http://example.thm à l'aide du fichier de liste de mots directory-list-2.3-medium.txt. En plus de la liste des répertoires, cette commande répertorie également tous les fichiers ayant une extension .php ou .js.

Si vous trouver une ressource intéressante, n'oubliez pas le curl "www.adresse.com/secret/flag.js"


## Use Cases: Subdomain Enumeration
---

Le mode suivant sur lequel nous allons nous concentrer est le mode dns. Ce mode permet à Gobuster d'utiliser la force brute sur les sous-domaines. Lors d'un test d'intrusion, il est essentiel de vérifier les sous-domaines du domaine principal de votre cible. Ce n'est pas parce qu'un correctif a été appliqué au domaine principal qu'il l'a également été au sous-domaine. Il peut exister une opportunité d'exploiter une vulnérabilité dans l'un de ces sous-domaines. Par exemple, si TryHackMe possède tryhackme.thm et mobile.tryhackme.thm, il peut y avoir une vulnérabilité dans mobile.tryhackme.thm qui n'est pas présente dans tryhackme.thm. C'est pourquoi il est important de rechercher également les sous-domaines !

#### Help

Si vous souhaitez obtenir un aperçu complet des fonctionnalités offertes par la commande Gobuster dns, vous pouvez consulter la page d'aide. La page d'aide détaillée de la commande dns peut sembler intimidante. Nous allons donc nous concentrer sur les indicateurs les plus importants dans cette salle. Tapez la commande suivante pour afficher l'aide : gobuster dns --help

Le mode dns offre moins d'options que le mode dir. Mais celles-ci sont largement suffisantes pour couvrir la plupart des scénarios d'énumération de sous-domaines DNS. Voyons quelques-unes de ces options.

|Flag|Long Flag|Description|
|---|---|---|
|`-c`|`--show-cname`|Show CNAME Records (cannot be used with the `-i` flag).|
|`-i`|`--show-ips`|Including this flag shows IP addresses that the domain and subdomains resolve to.|
|`-r`|`--resolver`|This flag configures a custom DNS server to use for resolving.|
|`-d`|`--domain`|This flag configures the domain you want to enumerate.|

### Comment utiliser le mode dns

Pour exécuter Gobuster en mode dns, utilisez la syntaxe de commande suivante :

`gobuster dns -d example.thm -w /path/to/wordlist`

Notez que la commande comprend également les indicateurs -d et -w, en plus du mot-clé dns. Ces deux indicateurs sont nécessaires pour que l'énumération des sous-domaines Gobuster fonctionne. Voyons un exemple d'énumération de sous-domaines avec le mode dns de Gobuster :

`gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt`

- gobuster dns énumère les sous-domaines du domaine configuré.
- -d example.thm définit la cible sur le domaine example.thm.
- -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt définit la liste de mots sur subdomains-top1million-5000.txt. Gobuster utilise chaque entrée de cette liste pour construire une nouvelle requête DNS. Si la première entrée de cette liste est « all », la requête sera all.example.thm.


## Use Cases: Vhost Enumeration
---

Le dernier mode sur lequel nous allons nous concentrer est le mode vhost. Ce mode permet à Gobuster d'utiliser la force brute sur les hôtes virtuels. Les hôtes virtuels sont différents sites web hébergés sur la même machine. Ils ressemblent parfois à des sous-domaines, mais ne vous y trompez pas ! Les hôtes virtuels sont basés sur l'adresse IP et fonctionnent sur le même serveur. Les sous-domaines sont configurés dans le DNS. La  différence entre le mode vhost et le mode dns réside dans la manière dont Gobuster effectue son analyse :

- le mode vhost naviguera vers l'URL créée en combinant le HOSTNAME configuré (drapeau -u) avec une entrée d'une liste de mots.
- le mode dns effectuera une recherche DNS vers le FQDN créé en combinant le nom de domaine configuré (drapeau -d) avec une entrée d'une liste de mots.

#### Help

Si vous souhaitez obtenir un aperçu complet des fonctionnalités offertes par la commande Gobuster vhost, vous pouvez consulter la page d'aide. La page d'aide détaillée de la commande vhost peut sembler intimidante. Nous allons donc nous concentrer ici sur les indicateurs les plus importants. Tapez la commande suivante pour afficher l'aide : gobuster vhost --help

Le mode vhost propose des indicateurs similaires à ceux du mode dir. Examinons quelques-uns des indicateurs couramment utilisés :

|**Short Flag**|**Long Flag**|**Description**|
|---|---|---|
|`-u`|`--url`|Specifies the base URL (target domain) for brute-forcing virtual hostnames.|
||`--append-domain`|Appends the base domain to each word in the wordlist (e.g., word.example.com).|
|`-m`|`--method`|Specifies the HTTP method to use for the requests (e.g., GET, POST).|
||`--domain`|Appends a domain to each wordlist entry to form a valid hostname (useful if not provided explicitly).|
||`--exclude-length`|Excludes results based on the length of the response body (useful to filter out unwanted responses).|
|`-r`|`--follow-redirect`|Follows HTTP redirects (useful for cases where subdomains may redirect).|