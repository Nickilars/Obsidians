---
created: 12-août-2024 - 13:51
tags:
  - OS
  - Linux
  - Fundamentals
---

# Linux Fundamentals
***
## Les commandes de base

- Cd: Se déplacer dans les répértoires
- Pwd: Affiche l'emplacement où l'on est
- ls: Affiche une liste des fichiers/répértoires à notre emplacement | + "a": Affiche les documents cachés | + "l": Affiche les droits/type et date de création/modification de l'objet
- Grep: Affiche une liste de fichiers/répértoires possedant le mot donné en paramêtre
- Touch: Créer un fichier
- Mkdir: Créer un répértoire
- Mv: Déplace un fichier/répértoire à l'emplacement donner en paramêtre
- Rm: Efface le fichier selectionné | + "-r": Efface un répértoire
- file: Permet de détérminer le type d'objet mis en paramêtre
- cat: Affiche le contenu d'un fichier
- Cp: Copie et colle un fichier/répértoire à l'emplacement donner en paramêtre
- SSH: Protocole crypté permettant de connecter 2 machines | Syntaxe: ssh domain_name@adress_ip
***
## Man

Quand vous ne savez pas comment fonctionne une commande, il existe la commande "man". "man" + "command_name" permet de décrire le fonctionnement et les différente options de la commande
***
## Transfert

<mark style="background: #ADCCFFA6;">Wget</mark>: Permet de télécharger du contenu sur internet / Syntaxe - <mark style="background: #ADCCFFA6;">wget</mark> <mark style="background: #FF5582A6;">https_adress_of_assets</mark>

<mark style="background: #ABF7F7A6;">SCP</mark>: Permet le transfer de document entre deux machines à travers le protocole SSH
- Syntaxe pour upload un fichier: <mark style="background: #ABF7F7A6;">scp</mark> <mark style="background: #BBFABBA6;">source_file_name.txt</mark> <mark style="background: #FF5582A6;">sysem_name@IP_adress:destination_directory_path_name</mark>
- Syntaxe pour downlaod un fichier: <mark style="background: #ABF7F7A6;">scp</mark>  <mark style="background: #FF5582A6;">sysem_name@IP_adress:destination_directory_path_name</mark> <mark style="background: #BBFABBA6;">source_file_name.txt</mark>
***
## Process

Ps: Pemet de voir les process en cours dans notre session
Ps aux: Permet de voir tout les process en cours, autres utilisateurs inclus
Top: Donne les statistiques en temps réel sur les processus en cours d'exécution sur votre système, se rafraichit toutes les 10 sec
Kill: Permet d'arreter un process en lui donnant le numéro du process en argument
- SIGTERM: Termine le process mais lui laisse le temps de faire quelques tâches de nettoyage avant
- SIGKILL: Termine le process instantanément
- SIGSTOP: Stop/suspend le process
Systemctl: Permet de démarer un programme/application
- Syntaxe: systemctl `[option]` `[service]`
- Les options sont les suivantes: start, stop, enable , disable
Systemd: Premier process à se lancer, parent de tout les process
&: Permet la mise en arrière plan du programme/script en cours
- Syntaxe: Echo "Salut" &
Ctrl+Z: Permet la mise en pause d'un script/programme/process
Fg: Permet de relancer un script/programme/process mise en pause
***
## Cron (Automation)

Cron permet l'automatisation des tâches. Il a besoin des options suivantes pour fonctionner:
- MIN: A quelle minutes cela doit s'executer
- HOUR: A quelle heures cela doit s'executer
- DOM: A quel jour du mois cela doit s'executer
- MON: A quel mois de l'année cela doit s'executer
- DOW: A quel jour demla semaine cela doit s'executer
- CMD:  La commande actuelle à executer
***
## Package managment

apt / apt update / apt install / apt remove
***
