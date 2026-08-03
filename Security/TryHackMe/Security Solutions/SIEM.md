---
created: "16-septembre-2025 - 15:20"
status: 
tags:
---

## Introduction
---

SIEM signifie « Security Information and Event Management system » (système de gestion des informations et des événements de sécurité). Il s'agit d'un outil qui collecte des données provenant de divers terminaux/périphériques réseau à travers le réseau, les stocke dans un emplacement centralisé et effectue des corrélations entre elles.

## Network Visibility though SIEM
---

Avant d'expliquer l'importance du SIEM, voyons d'abord pourquoi il est essentiel d'avoir une meilleure visibilité sur toutes les activités au sein d'un réseau. L'image ci-dessous montre un exemple de réseau simple composé de plusieurs terminaux Linux/Windows, d'un serveur de données et d'un site web. Chaque composant communique avec les autres ou accède à Internet via un routeur.

![[Pasted image 20250916152228.png]]

Comme nous le savons, chaque composant réseau peut avoir une ou plusieurs sources de logs générant différents logs. Un exemple pourrait être la configuration de Sysmon avec les logs d'événements Windows pour avoir une meilleure visibilité sur les terminaux Windows. Nous pouvons diviser nos sources de logs réseau en deux parties logiques :

#### 1. **Host-Centric Log Sources** (Sources de logs centrées sur l'hôte)

Il s'agit de sources de logs qui capturent les événements survenus au sein de l'hôte ou liés à celui-ci. Parmi les sources de logs qui génèrent des logs centrés sur l'hôte, on peut citer les logs d'événements Windows, Sysmon, Osquery, etc. Voici quelques exemples de logs centrés sur l'hôte :

- Un utilisateur accédant à un fichier
- Un utilisateur tentant de s'authentifier.
- Une activité d'exécution de processus
- Un processus ajoutant/modifiant/supprimant une clé ou une valeur de registre.
- Exécution Powershell

#### 2. Network-Centric Log Sources (Source de Logs centrées sur le réseau)

Les logs liés au réseau sont générés lorsque les hôtes communiquent entre eux ou accèdent à Internet pour visiter un site Web. Certains protocoles réseau sont SSH, VPN, HTTP/s, FTP, etc. Voici quelques exemples de tels événements :

- Connexion SSH
- Fichier accessible via FTP
- Trafic Web
- Utilisateur accédant aux ressources de l'entreprise via un VPN.
- Partage de fichiers réseau Activité

### Importance of SIEM
---

Maintenant que nous avons passé en revue les différents types de logs, il est temps de comprendre l'importance du SIEM. Comme tous ces appareils génèrent des centaines d'événements par seconde, examiner les logs d'images de chaque appareil un par un en cas d'incident peut s'avérer fastidieux. C'est l'un des avantages d'une solution SIEM. Elle permet non seulement de collecter les logs de différentes sources en temps réel, mais aussi de corréler les événements, d'effectuer des recherches dans les logs, d'enquêter sur les incidents et d'y répondre rapidement. Voici quelques-unes des principales fonctionnalités offertes par le SIEM :

- Ingestion des journaux en temps réel
- Alertes en cas d'activités anormales
- Surveillance et visibilité 24 h/24, 7 j/7
- Protection contre les dernières menaces grâce à une détection précoce
 - Analyse et visualisation des données
- Possibilité d'enquêter sur les incidents passés.


## Log Source and Log Ingestion
---

Chaque appareil du réseau génère un certain type de log chaque fois qu'une activité est effectuée sur celui-ci, comme lorsqu'un utilisateur visite un site Web, se connecte à SSH, se connecte à son poste de travail, etc. Certains appareils courants que l'on trouve dans un environnement réseau sont décrits ci-dessous :

### Windows Machine

Windows enregistre chaque événement qui peut être consulté via l'utilitaire Observateur d'événements. Il attribue un identifiant unique à chaque type d'activité du journal, ce qui facilite l'examen et le suivi par l'analyste. Pour afficher les événements dans un environnement Windows, tapez `Observateur d'événements` ou `Event Viewer` dans la barre de recherche. Vous accéderez alors à l'outil où différents logs sont stockés et peuvent être consultés, comme illustré ci-dessous. Ces logs provenant de tous les terminaux Windows sont transmis à la solution SIEM à des fins de surveillance et pour une meilleure visibilité.

### Linux Workstation

Le système d'exploitation Linux stocke tous les logs associés, tels que les événements, les erreurs, les avertissements, etc. Ceux-ci sont ensuite intégrés dans le SIEM pour une surveillance continue. Voici quelques-uns des emplacements courants où Linux stocke les logs :

- /var/log/httpd : contient les logs des requêtes HTTP, des réponses et des erreurs.
- /var/log/cron   : les événements liés aux tâches cron sont stockés à cet emplacement.
- /var/log/auth.log et /var/log/secure : stocke les logs liés à l'authentification.
- /var/log/kern : ce fichier stocke les événements liés au noyau.

### Web Server

Il est important de surveiller toutes les requêtes/réponses entrantes et sortantes du serveur web afin de détecter toute tentative d'attaque potentielle. Sous Linux, les emplacements courants pour enregistrer tous les logs liés à Apache sont /var/log/apache ou /var/log/httpd.

### Log Ingestion

Tous ces logs fournissent une mine d'informations et peuvent aider à identifier les problèmes de sécurité. Chaque solution SIEM a sa propre façon d'ingérer les logs. Certaines méthodes couramment utilisées par ces solutions SIEM sont expliquées ci-dessous :

1) Agent / Forwarder : ces solutions SIEM fournissent un outil léger appelé agent (forwarder par Splunk) qui s'installe dans le terminal. Il est configuré pour capturer tous les logs importants et les envoyer au serveur SIEM.

2) Syslog : Syslog est un protocole largement utilisé pour collecter des données provenant de divers systèmes tels que des serveurs web, des bases de données, etc. Les données sont envoyées en temps réel vers une destination centralisée.
3) Téléchargement manuel : certaines solutions SIEM, telles que Splunk, ELK, etc., permettent aux utilisateurs d'ingérer des données hors ligne pour une analyse rapide. Une fois les données ingérées, elles sont normalisées et mises à disposition pour analyse.

4) Redirection de port : les solutions SIEM peuvent également être configurées pour écouter sur un certain port, puis les terminaux transmettent les données à l'instance SIEM sur le port d'écoute.

## Why SIEM?
---

SIEM est utilisé pour établir des corrélations entre les données collectées afin de détecter les menaces. Lorsqu'une menace est détectée ou qu'un certain seuil est dépassé, une alerte est déclenchée. Cette alerte permet aux analystes de prendre les mesures appropriées en fonction de l'enquête. Le SIEM joue un rôle important dans le domaine de la cybersécurité et aide à détecter et à protéger contre les dernières menaces en temps opportun. Il offre une bonne visibilité sur ce qui se passe au sein de l'infrastructure réseau.

### SIEM Capabilities

SIEM est l'un des principaux composants de l'écosystème d'un centre d'opérations de sécurité (SOC), comme illustré ci-dessous. SIEM commence par collecter les journaux et examine si un événement/flux correspond à la condition définie dans la règle ou a dépassé un certain seuil.

Voici quelques-unes des fonctionnalités courantes du SIEM :

- Corrélation entre les événements provenant de différentes sources de journaux.
- Offre une visibilité sur les activités centrées sur l'hôte et sur le réseau.
- Permet aux analystes d'enquêter sur les dernières menaces et d'y répondre en temps opportun.
- Recherche les menaces qui ne sont pas détectées par les règles en place.


![[Pasted image 20250916160557.png]]

### SOC Analyst Responsibilities

Les analystes SOC utilisent des solutions SIEM afin d'avoir une meilleure visibilité sur ce qui se passe au sein du réseau. Voici quelques-unes de leurs responsabilités :

- Surveillance et investigation.
- Identification des faux positifs.
- Ajustement des règles à l'origine du bruit ou des faux positifs.
- Rapports et conformité.
- Identification des angles morts dans la visibilité du réseau et leur couverture.

## Analyzing Logs and Alerts
---

L'outil SIEM récupère tous les journaux liés à la sécurité via des agents, la redirection de ports, etc. Une fois les logs récupérés, le SIEM recherche les comportements indésirables ou les schémas suspects dans les logs à l'aide des conditions définies dans les règles par les analystes. Si la condition est remplie, une règle est déclenchée et l'incident fait l'objet d'une enquête.

### Dashboard

Les tableaux de bord sont les composants les plus importants de tout SIEM. SIEM présente les données à analyser après les avoir normalisées et ingérées. Le résumé de ces analyses est présenté sous forme d'informations exploitables à l'aide de plusieurs tableaux de bord. Chaque solution SIEM est fournie avec des tableaux de bord par défaut et offre la possibilité de créer des tableaux de bord personnalisés. Voici quelques-unes des informations que l'on peut trouver dans un tableau de bord :

- Alerte importante
- Notification système
- Alerte de santé
- Liste des tentatives de connexion infructueuses
- Nombre d'événements ingérés
- Règles déclenchées
- Principaux domaines visités

Vous trouverez ci-dessous un exemple de tableau de bord par défaut dans Qradar SIEM :

![[Pasted image 20250916161023.png]]


### Correlation Rules

Les règles de corrélation jouent un rôle important dans la détection rapide des menaces, permettant aux analystes d'agir à temps. Les règles de corrélation sont essentiellement des expressions logiques définies pour être déclenchées. Voici quelques exemples de règles de corrélation :

- Si un utilisateur échoue à se connecter 5 fois en 10 secondes, déclencher une alerte pour `Multiple Failed Login Attempts`.
- Si la connexion aboutit après plusieurs tentatives infructueuses, déclencher une alerte pour `Successful Login After multiple Login Attempts`.
- Une règle est définie pour déclencher une alerte chaque fois qu'un utilisateur branche une clé USB (utile si l'utilisation des clés USB est restreinte conformément à la politique de l'entreprise).
- Si le trafic sortant est supérieur à 25 Mo, déclencher une alerte pour tentative potentielle d'exfiltration de données (cela dépend généralement de la politique de l'entreprise).
### How a correlation rule is created

Pour expliquer le fonctionnement de la règle, considérons les cas d'utilisation suivants du journal des événements :

1. Cas d'utilisation 1 :

Les adversaires ont tendance à supprimer les journaux pendant la phase post-exploitation afin d'effacer leurs traces. Un ID d'événement unique 104 est enregistré chaque fois qu'un utilisateur tente de supprimer ou d'effacer les journaux d'événements. Pour créer une règle basée sur cette activité, nous pouvons définir la condition comme suit :

**Règle** : si la source du journal est WinEventLog ET que l'ID d'événement est 104, déclencher une alerte `Event Log Cleared`.

2. Cas d'utilisation 2 : les adversaires utilisent des commandes telles que ``whoami`` après la phase d'exploitation/d'élévation des privilèges. Il est utile d'inclure les champs suivants dans la règle.

- Log Source : identifiez la source du log qui capture les logs d'événements
- Event ID : quel ID d'événement est associé à l'activité d'exécution du processus ? Dans ce cas, l'ID d'événement 4688 sera utile.
- NewProcessName : quel nom de processus sera utile d'inclure dans la règle ?

**Règle** : si la source du journal est WinEventLog **ET** que le code d'événement est **4688**, et que NewProcessName contient **whoami**, alors déclencher une ``ALERTE WHOAMI command Execution DETECTED``

Précedemment, nous avons discuté de l'importance des paires champ-valeur. Les règles de corrélation surveillent les valeurs de certains champs pour être déclenchées. C'est pourquoi il est important d'avoir des logs normalisés.

### Alert Investigation

Lorsqu'ils surveillent avec SIEM, les analystes passent la plupart de leur temps sur les tableaux de bord, car ceux-ci affichent de manière très synthétique diverses informations clés sur le réseau. Lorsqu'une alerte est déclenchée, les événements/flux associés à l'alerte sont examinés et la règle est vérifiée afin de déterminer quelles conditions sont remplies. Sur la base de l'enquête, l'analyste détermine s'il s'agit d'un vrai ou d'un faux positif. Voici quelques-unes des actions effectuées après l'analyse :

- L'alerte est une fausse alerte. Il peut être nécessaire d'ajuster la règle pour éviter que des faux positifs similaires ne se reproduisent.
- L'alerte est un vrai positif. Effectuer une enquête plus approfondie.
- Contacter le propriétaire de l'actif pour s'enquérir de l'activité.
- L'activité suspecte est confirmée. Isoler l'hôte infecté.
- Bloquer l'adresse IP suspecte.
- Passons à la tâche suivante et explorons le fonctionnement du SIEM.

