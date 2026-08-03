---
created: 11-septembre-2025 - 13:58
status:
tags:
---

## Explications
___
<mark style="background: #FF5582A6;">Metasploit</mark> est le framework d'exploitation le plus largement utilisé. Metasploit est un outil puissant qui peut prendre en charge toutes les phases d'un test d'intrusion, de la collecte d'informations à la post-exploitation.

Metasploit existe en deux versions principales :
- `Metasploit Pro` : la version commerciale qui facilite l'automatisation et la gestion des tâches. Cette version dispose d'une interface utilisateur graphique (GUI).
- `Metasploit Framework` : la version open source qui fonctionne à partir de la ligne de commande. Cette salle se concentrera sur cette version, installée sur AttackBox et les distributions Linux les plus couramment utilisées pour les tests d'intrusion.

Les principaux composants du Metasploit Framework peuvent être résumés comme suit :
- `msfconsole` : l'interface principale en ligne de commande.
- `Modules` : modules de support tels que les exploits, les scanners, les charges utiles, etc.
- `Outils` : outils autonomes qui facilitent la recherche de vulnérabilités, l'évaluation des vulnérabilités ou les tests de pénétration. Parmi ces outils, on trouve msfvenom, pattern_create et pattern_offset. Nous aborderons msfvenom dans ce module, mais pattern_create et pattern_offset sont des outils utiles pour le développement d'exploits qui dépassent le cadre de ce module.

Lorsque vous utilisez le framework Metasploit, vous interagissez principalement avec la console Metasploit. Vous pouvez la lancer à partir du terminal AttackBox à l'aide de la commande msfconsole. La console sera votre interface principale pour interagir avec les différents modules du framework Metasploit. Les modules sont de petits composants du framework Metasploit conçus pour effectuer une tâche spécifique, telle que l'exploitation d'une vulnérabilité, l'analyse d'une cible ou la réalisation d'une attaque par force brute.

Avant de nous plonger dans les modules, il serait utile de clarifier quelques concepts récurrents : vulnérabilité, exploit et charge utile.

- Exploit : morceau de code qui utilise une vulnérabilité présente sur le système cible.
- Vulnérabilité : défaut de conception, de codage ou de logique affectant le système cible. L'exploitation d'une vulnérabilité peut entraîner la divulgation d'informations confidentielles ou permettre à l'attaquant d'exécuter du code sur le système cible.
- Charge utile (Payload): un exploit tire parti d'une vulnérabilité. Cependant, si nous voulons que l'exploit ait le résultat souhaité (accéder au système cible, lire des informations confidentielles, etc.), nous devons utiliser une charge utile. Les charges utiles sont le code qui s'exécutera sur le système cible.

Les modules et les catégories de chacun d'entre eux sont répertoriés ci-dessous. Ils sont fournis à titre de référence, mais vous interagirez avec eux via la console Metasploit (msfconsole).

Path -> /opt/metasploit-framework/embedded/framework/modules#
#### Auxiliaire
Tous les modules complémentaires, tels que les scanners, les crawlers et les fuzzers.

#### Encoders
Les encodeurs vous permettent d'encoder l'exploit et la charge utile dans l'espoir qu'une solution antivirus basée sur les signatures ne les détecte pas.

Les solutions antivirus et de sécurité basées sur les signatures disposent d'une base de données répertoriant les menaces connues. Elles détectent les menaces en comparant les fichiers suspects à cette base de données et déclenchent une alerte en cas de correspondance. Les encodeurs peuvent donc avoir un taux de réussite limité, car les solutions antivirus peuvent effectuer des vérifications supplémentaires.

#### Evasion
Bien que les encodeurs encodent la charge utile, ils ne doivent pas être considérés comme une tentative directe de contourner les logiciels antivirus. En revanche, les modules « d'évasion » tenteront de le faire, avec plus ou moins de succès.

#### Exploit
Exploits, soigneusement classés par système cible.

#### NOPs
Les NOP (No OPeration) ne font littéralement rien. Ils sont représentés dans la famille de processeurs Intel x86 par 0x90, après quoi le processeur ne fait rien pendant un cycle. Ils sont souvent utilisés comme tampon pour obtenir des tailles de charge utile cohérentes.

#### Payload
Les charges utiles sont des codes qui s'exécuteront sur le système cible.

Les exploits exploitent une vulnérabilité du système cible, mais pour obtenir le résultat souhaité, nous avons besoin d'une charge utile. Voici quelques exemples : obtenir un shell, charger un logiciel malveillant ou une porte dérobée sur le système cible, exécuter une commande ou lancer calc.exe comme preuve de concept à ajouter au rapport de test d'intrusion. Lancer la calculatrice à distance sur le système cible en exécutant l'application calc.exe est un moyen inoffensif de montrer que nous pouvons exécuter des commandes sur le système cible.

L'exécution d'une commande sur le système cible est déjà une étape importante, mais il est préférable de disposer d'une connexion interactive qui vous permet de saisir des commandes qui seront exécutées sur le système cible. Une telle ligne de commande interactive est appelée « shell ». Metasploit offre la possibilité d'envoyer différentes charges utiles qui peuvent ouvrir des shells sur le système cible.

Vous verrez quatre répertoires différents sous payloads : adapters, singles, stagers et stages.

- `Adaptateurs` : un adaptateur encapsule des charges utiles uniques pour les convertir en différents formats. Par exemple, une charge utile unique normale peut être encapsulée dans un adaptateur Powershell, qui créera une commande Powershell unique qui exécutera la charge utile.
- `Singles` : charges utiles autonomes (ajouter un utilisateur, lancer notepad.exe, etc.) qui ne nécessitent pas le téléchargement d'un composant supplémentaire pour fonctionner.
- `Stagers` : chargés d'établir un canal de connexion entre Metasploit et le système cible. Utiles lorsque vous travaillez avec des charges utiles par étapes. Les « charges utiles par étapes » téléchargent d'abord un stager sur le système cible, puis le reste de la charge utile (étape). Cela présente certains avantages, car la taille initiale de la charge utile sera relativement petite par rapport à la charge utile complète envoyée en une seule fois.
- `Stages` : téléchargés par le stager. Cela vous permettra d'utiliser des charges utiles de plus grande taille.

Metasploit dispose d'un moyen subtil pour vous aider à identifier les charges utiles simples (également appelées « inline ») et les charges utiles par étapes.

generic/shell_reverse_tcp
windows/x64/shell/reverse_tcp
Les deux sont des shells Windows inversés. Le premier est une charge utile en ligne (ou unique), comme l'indique le « _ » entre « shell » et « reverse ». Le second est une charge utile par étapes, comme l'indique le « / » entre « shell » et « reverse ».

#### Post
Les modules post-exploitation seront utiles lors de la dernière étape du processus de test d'intrusion décrit ci-dessus, à savoir la post-exploitation.

## Command
---
- `msfconsole`: commande de lancement du programme
- `show <modules>`: Permet d'afficher tout les modules utilisable dans MODULES (auxiliary, payloads, exploits, etc.)
- `use <modules>`:  Lance la préparations du modules défini.
- `show options`: A utiliser lorsque un module à été mis en préparation. Cela affichera les options liées à l'exploit que nous avons choisi précédemment. La commande show options aura des résultats différents selon le contexte dans lequel elle est utilisée. L'exemple ci-dessus montre que cet exploit nécessitera de définir des variables telles que RHOSTS et RPORT. En revanche, un module post-exploitation peut ne nécessiter que la définition d'un identifiant de session (voir la capture d'écran ci-dessous). Une session est une connexion existante au système cible que le module post-exploitation utilisera.
- `back`: Arrête la préparation du module précemment préparé avec `use`.
- `info`: Affiche des infos relatifs au module séléctionné.
- `search`: L'une des commandes les plus utiles dans msfconsole. Cette commande recherche dans la base de données Metasploit Framework les modules correspondant au paramètre de recherche donné. Vous pouvez effectuer des recherches à l'aide des numéros CVE, des noms d'exploits (eternalblue, heartbleed, etc.) ou du système cible. Vous pouvez orienter la fonction de recherche à l'aide de mots-clés tels que `type` et `platform`. Par exemple, si nous voulons que nos résultats de recherche n'incluent que les modules auxiliaires, nous pouvons définir le type sur « auxiliary ». La capture d'écran ci-dessous montre le résultat de la commande de recherche type:auxiliary telnet.
- `set "optionName" "value"`: définie la valeur de l'option du module en préparation.
- `unset "optionName" or all`: Efacce la valeur de l'option ou les valeur de toutes les options.
- `setg "optionName" "value"`: De manière générale, quand vous `set` une option, elle serra réinitialisée si vous changer de module. `setg` fonctionne comme une variable globale pour tout les modules.
- `unsetg`: Comme `unset` mais pour les variables globales.

<mark style="background: #FF5582A6;">Note</mark>: N'oubliez pas que les exploits exploitent une vulnérabilité du système cible et peuvent toujours présenter un comportement inattendu. Un exploit de faible niveau peut fonctionner parfaitement, tandis qu'un exploit de niveau élevé peut ne pas fonctionner, voire, pire encore, planter le système cible.

## Working with modules
___
1. Lancer Metasploit: `msfconsole`
2. Choisir le module à utiliser avec la commande `use`
3. Voir les options à remplir: `show options`
4. Définir les paramêtre du module avec `set "optionName" "value"`

Les paramètres que vous utiliserez souvent sont les suivants :

RHOSTS : « Hôte distant », l'adresse IP du système cible. Une seule adresse IP ou une plage réseau peut être définie. Cela prend en charge la notation CIDR (Classless Inter-Domain Routing) (/24, /16, etc.) ou une plage réseau (10.10.10.x – 10.10.10.y). Vous pouvez également utiliser un fichier dans lequel les cibles sont répertoriées, une cible par ligne, en utilisant file:/path/of/the/target_file.txt, comme vous pouvez le voir ci-dessous.


- RPORT : « Port distant », le port sur le système cible sur lequel l'application vulnérable est exécutée.
- PAYLOAD : La charge utile que vous utiliserez avec l'exploit.
- LHOST : « Localhost », l'adresse IP de la machine attaquante (votre AttackBox ou Kali Linux).
- LPORT : « Local port », le port que vous utiliserez pour que le shell inversé se reconnecte. Il s'agit d'un port sur votre machine d'attaque, et vous pouvez le définir sur n'importe quel port non utilisé par une autre application.
- SESSION : chaque connexion établie vers le système cible à l'aide de Metasploit aura un identifiant de session. Vous l'utiliserez avec les modules post-exploitation qui se connecteront au système cible à l'aide d'une connexion existante.

5. run (-z): Lance la commande après avoir rempli toutes les options nécessaire au lancement du module. le flag `-z` lance la session en arrière plan.

### Session

Une fois qu'une vulnérabilité a été exploitée avec succès, une session est créée. Il s'agit du canal de communication établi entre le système cible et Metasploit. Vous pouvez utiliser la commande `background` ou CTRL-Z pour mettre l'invite de session en arrière-plan et revenir à l'invite msfconsole.

Pour intéragire avec une session, vous pouvez utiliser éa commande `sessions -i <number>` où number est le numéro de la session.

## Scanning
___

### Port Scanning
1. `search portscan`

Les modules de scan de ports vous demanderont de définir quelques options :
- **CONCURRENCY** : nombre de cibles à analyser simultanément.
- **PORTS** : plage de ports à analyser. Veuillez noter que la plage 1-1000 ici ne correspondra pas à celle utilisée par Nmap avec la configuration par défaut. Nmap analysera les 1000 ports les plus utilisés, tandis que Metasploit analysera les numéros de port compris entre 1 et 1000.
- **RHOSTS** : cible ou réseau cible à analyser.
- **THREADS** : nombre de threads qui seront utilisés simultanément. Plus il y a de threads, plus les analyses seront rapides.

<mark style="background: #FFF3A3A6;">Note</mark>: Nmap peut être lancer directement quand metasploit est lancé

### UDP service identification
Le module scanner/discovery/udp_sweep vous permettra d'identifier rapidement les services fonctionnant sur le protocole UDP (User Datagram Protocol). Comme vous pouvez le voir ci-dessous, ce module n'effectuera pas d'analyse approfondie de tous les services UDP possibles, mais il offre un moyen rapide d'identifier des services tels que DNS ou NetBIOS.


### SMB
Metasploit propose plusieurs modules auxiliaires utiles qui nous permettent d'analyser des services spécifiques. Vous trouverez ci-dessous un exemple pour le SMB. Les modules smb_enumshares et smb_version sont particulièrement utiles dans un réseau d'entreprise, mais prenez le temps d'identifier les scanners proposés par la version de Metasploit installée sur votre système.

<mark style="background: #FF5582A6;">Note</mark>: Lorsque vous effectuez des analyses de services, il est important de ne pas omettre les services plus « exotiques » tels que NetBIOS. NetBIOS (Network Basic Input Output System), similaire à SMB, permet aux ordinateurs de communiquer sur le réseau pour partager des fichiers ou envoyer des fichiers vers des imprimantes. Le nom NetBIOS du système cible peut vous donner une idée de son rôle et même de son importance (par exemple, CORP-DC, DEVOPS, SALES, etc.). Vous pouvez également tomber sur des fichiers et des dossiers partagés accessibles sans mot de passe ou protégés par un mot de passe simple (par exemple, admin, administrator, root, toor, etc.).

N'oubliez pas que Metasploit dispose de nombreux modules qui peuvent vous aider à mieux comprendre le système cible et éventuellement à trouver des vulnérabilités. Il est toujours utile d'effectuer une recherche rapide pour voir s'il existe des modules qui pourraient vous être utiles en fonction de votre système cible.

## The Metasploit Database 
---

- Lancer postgresql: `systemctl start postgresql`
- Création de la db: `msfdb init` ou `sudo -u postgres msfdb init` si "run as a non-root user"
- Check status: `db_status`
- Delete la db: `sudo -u postgres msfdb delete`
- Controler le workspace: `workspace`
- Ajouter un workspace: `workspace -a "workspaceName"`
- Effacer un workspace: `workspace -d "workspaceName"`
- Selectioner un workspace: `workspace "workspaceName"`
- Workspace help: `workspace -h`

Nous pouvons maintenant enregistrer les informations de nos scan dans la db
ex: db_nmap 10.10.10.10

Pour voir les infos, les commandes suivantes:
- `hosts`: Montre les hosts trouver lors du scan. `-h` pour voir les flags.
- `services`: Montre les services en cours et les ports associés.`-h` pour voir les flags.

You may want to look for low-hanging fruits such as:

- HTTP: Could potentially host a web application where you can find vulnerabilities like SQL injection or Remote Code Execution (RCE).
- FTP: Could allow anonymous login and provide access to interesting files.
- SMB: Could be vulnerable to SMB exploits like MS17-010
- SSH: Could have default or easy to guess credentials
- RDP: Could be vulnerable to Bluekeep or allow desktop access if weak credentials were used.

## Msfvenom
---

