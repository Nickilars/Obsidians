---
created: 16-septembre-2025 - 14:04
status:
tags:
  - Logs
  - Fundamentals
---

## Introduction to Logs
---

Les agresseurs sont intelligents. Ils évitent de laisser trop de traces chez leur victime afin de ne pas être repérés. Pourtant, l'équipe de sécurité parvient à déterminer comment l'attaque a été menée et réussit même parfois à trouver qui en est l'auteur.

Imaginons que quelques policiers enquêtent sur la disparition d'un précieux médaillon dans une cabane enneigée située dans la jungle. Ils constatent que la porte en bois de la cabane a été brutalement endommagée et que le plafond s'est effondré. Il y avait des empreintes de pas sur le chemin enneigé menant à cette cabane. Enfin, ils ont découvert des images de vidéosurveillance provenant d'une résidence voisine. En rassemblant toutes ces traces, la police a réussi à déterminer qui était derrière l'attaque. Diverses traces sont trouvées dans plusieurs cas de ce type ; les rassembler toutes vous rapproche du criminel.

---

Il semble que ces traces jouent un rôle important dans les enquêtes.

Que se passe-t-il si quelque chose se produit au sein d'un appareil numérique ? Où trouver toutes ces traces pour approfondir l'enquête ?

Il existe différents endroits au sein d'un système où les traces d'une attaque peuvent être récupérées. Les journaux contiennent la plupart de ces traces. Les journaux sont les empreintes numériques laissées par toute activité. L'activité peut être normale ou malveillante. Les journaux facilitent la recherche de l'activité et de la personne à l'origine de cette activité.

---

### Use Cases of Logs

Voici quelques domaines clés dans lesquels les logs jouent un rôle essentiel.

| Use Case                             | Description                                                                                                                                                                                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Security Events Monitoring           | Les logs nous aident à détecter les comportements anormaux lorsque la surveillance en temps réel est utilisée.<br>                                                                                                                                     |
| Incident Investigation and Forensics | Les logs sont les traces de toutes sortes d'activités. Ils fournissent des informations détaillées sur ce qui s'est passé pendant l'incident. L'équipe de sécurité utilise les logs pour effectuer une analyse des causes profondes des incidents.<br> |
| Troubleshooting                      | Comme les logs enregistrent également les erreurs dans les systèmes ou les applications, ils peuvent être utilisés pour diagnostiquer les problèmes et aider à les résoudre.<br>                                                                       |
| Performance Monitoring               | Les logs peuvent également fournir des informations précieuses sur les performances des applications.<br>                                                                                                                                              |
| Auditing and Compliance              | Les logs jouent un rôle majeur dans l'audit et la conformité, facilitant ces processus grâce à leur capacité à établir une trace des différents types d'activités.<br>                                                                                 |

## Types of Logs
---

Précedemment, nous avons vu différents cas d'utilisation des logs. Mais il y a un défi à relever. Imaginez que vous deviez enquêter sur un problème dans un système à l'aide des logs ; vous ouvrez le fichier log de ce système et vous vous retrouvez perdu après avoir vu de nombreux événements de différentes catégories.

Voici la solution : les logs sont classés en plusieurs catégories en fonction du type d'informations qu'ils fournissent. Il vous suffit donc de consulter le fichier log spécifique auquel le problème se rapporte.

Par exemple, vous devez enquêter sur les connexions réussies d'hier à un moment précis dans le système d'exploitation Windows. Au lieu de consulter tous les logs, il vous suffit de consulter les logs de sécurité du système pour trouver les informations de connexion. Il existe également d'autres types de logs utiles pour enquêter sur différents incidents. Voyons cela de plus près.

| Log Type         | Usage                                                                                                                                                                                                                                                                      | Example                                                                                                                                                |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| System Logs      | Les logs système peuvent être utiles pour résoudre les problèmes liés au fonctionnement du système d'exploitation. Ces logs fournissent des informations sur diverses activités du système d'exploitation.                                                                 | - System Startup and shutdown events  <br>- Driver Loading events  <br>- System Error events  <br>- Hardware events                                    |
| Security Logs    | Les logs de sécurité permettent de détecter et d'enquêter sur les incidents. Ces logs fournissent des informations sur les activités liées à la sécurité dans le système.                                                                                                  | -Authentication events  <br>- Authorization events  <br>- Security Policy changes events  <br>- User Account changes events - Abnormal Activity events |
| Application Logs | Les logs d'application contiennent des événements spécifiques liés à l'application. Toute activité interactive ou non interactive se produisant au sein de l'application sera consignée ici.                                                                               | - User Interaction events  <br>- Application Changes events  <br>- Application Update events  <br>- Application Error events                           |
| Audit Logs       | Les logs d'audit fournissent des informations détaillées sur les modifications apportées au système et les événements utilisateur. Ces logs sont utiles pour les exigences de conformité et peuvent également jouer un rôle essentiel dans la surveillance de la sécurité. | - Data Access events  <br>- System Change events  <br>- User Activity events  <br>- Policy Enforcement events                                          |
| Network Logs     | Les logs réseau fournissent des informations sur le trafic entrant et sortant du réseau. Ils jouent un rôle crucial dans le dépannage des problèmes réseau et peuvent également s'avérer utiles lors des enquêtes sur les incidents.                                       | - Incoming Network Traffic events  <br>- Outgoing Network Traffic events  <br>- Network Connection Logs - Network Firewall Logs                        |
| Access Logs      | Les logs d'accès fournissent des informations détaillées sur l'accès à différentes ressources. Ces ressources peuvent être de différents types, nous fournissant des informations sur leur accès.                                                                          | - Webserver Access Logs  <br>- Database Access Logs - Application Access Logs  <br>- API Access Logs                                                   |

**Remarque** : il peut exister différents types de logs en fonction des applications et des services qu'elles fournissent.

Maintenant que nous comprenons ce que sont ces logs et comment différents types de logs peuvent être utiles dans différents scénarios, voyons comment analyser ces logs et en extraire les informations utiles. L'analyse des logs est une technique permettant d'extraire des données utiles à partir des journaux. Elle consiste à rechercher tout signe d'activité anormale ou inhabituelle. Il est impossible de rechercher à l'œil nu une activité spécifique ou des anomalies dans les journaux. C'est pourquoi nous disposons de plusieurs techniques manuelles et automatisées pour l'analyse des logs.

## Windows Event Logs Analysis
---

 Comme les autres systèmes d'exploitation, Windows enregistre également bon nombre des activités qui s'y déroulent. Celles-ci sont stockées dans des fichiers logs séparés, chacun correspondant à une catégorie spécifique. Voici quelques-uns des types de logs essentiels stockés dans un système d'exploitation Windows :

- **Application** : de nombreuses applications s'exécutent sur le système d'exploitation. Toutes les informations relatives à ces applications sont consignées dans ce fichier. Ces informations comprennent les erreurs, les avertissements, les problèmes de compatibilité, etc.

- **Système** : le système d'exploitation lui-même exécute différentes opérations. Toutes les informations relatives à ces opérations sont consignées dans le fichier log Système. Ces informations comprennent les problèmes de pilotes, les problèmes matériels, les informations de démarrage et d'arrêt du système, les informations sur les services, etc.

- **Sécurité** : il s'agit du fichier journal le plus important du système d'exploitation Windows en termes de sécurité. Il enregistre toutes les activités liées à la sécurité, y compris l'authentification des utilisateurs, les modifications des comptes utilisateurs, les modifications des politiques de sécurité, etc.

En outre, plusieurs autres fichiers logs du système d'exploitation Windows sont conçus pour enregistrer les activités liées à des actions et applications spécifiques.

Contrairement aux autres fichiers logs étudiés précédemment, qui ne disposaient d'aucune application intégrée pour les afficher, le système d'exploitation Windows dispose d'un utilitaire appelé « Observateur d'événements », qui offre une interface graphique conviviale permettant d'afficher et de rechercher n'importe quel élément dans ces logs.

Pour ouvrir l'Observateur d'événements, cliquez sur le bouton Démarrer de Windows et tapez «Observateur d'événements» ou "Event Viewer". L'Observateur d'événements s'ouvrira, comme illustré ci-dessous. La zone mise en évidence dans la capture d'écran ci-dessous montre les différents journaux disponibles. 

![[Pasted image 20250916143439.png]]

Vous pouvez cliquer sur « logs Windows » dans la section mise en évidence pour voir les différents types de logs dont nous avons parlé au début de cette tâche.
La première partie mise en évidence montre les différents fichiers logs. Lorsque nous cliquons sur l'un de ces fichiers logs, nous voyons les différents logs, comme le montre la deuxième partie mise en évidence. Enfin, dans la troisième partie mise en évidence, nous avons différentes options pour analyser les logs.

![[Pasted image 20250916143501.png]]

Double-cliquons sur l'un de ces logs pour voir son contenu. 

![[Pasted image 20250916143516.png]]

Voici à quoi ressemble un log des événements Windows. Il comporte différents champs. Les principaux champs sont décrits ci-dessous :

- **Description** : ce champ contient des informations détaillées sur l'activité.
- **Nom du journal** : le nom du journal indique le nom du fichier journal.
- **Enregistré** : ce champ indique l'heure de l'activité.
- **ID d'événement** : les ID d'événement sont des identifiants uniques pour une activité spécifique.

De nombreux ID d'événement sont disponibles dans les journaux d'événements Windows. Nous pouvons utiliser ces ID d'événement pour rechercher une activité spécifique. Par exemple, l'ID d'événement 4624 identifie de manière unique l'activité d'une connexion réussie. Il vous suffit donc de rechercher cet ID d'événement 4624 lorsque vous examinez les connexions réussies.

Voici un tableau répertoriant certains ID d'événement importants dans le système d'exploitation Windows.

|Event ID|Description|
|---|---|
|4624|A user account successfully logged in|
|4625|A user account failed to login|
|4634|A user account successfully logged off|
|4720|A user account was created|
|4724|An attempt was made to reset an account’s password|
|4722|A user account was enabled|
|4725|A user account was disabled|
|4726|A user account was deleted|
Il existe de nombreux autres identifiants d'événements. Il n'est pas nécessaire de tous les mémoriser, mais il est utile de retenir les identifiants d'événements importants.

L'Observateur d'événements nous permet de rechercher les logs liés à un identifiant d'événement spécifique grâce à sa fonctionnalité « Filtrer le log actuel ». Nous pouvons cliquer sur cette fonctionnalité pour appliquer n'importe quel filtre.

![[Pasted image 20250916144305.png]]

Lorsque nous cliquons sur l'option « Filtrer le log actuel », nous sommes invités à saisir les ID d'événement que nous souhaitons filtrer. Dans la capture d'écran ci-dessous, j'ai filtré l'ID d'événement 4624.

![[Pasted image 20250916144336.png]]

Une fois que j'ai cliqué sur le bouton « OK », je peux voir tous les journaux avec l'ID d'événement : 4624. Je peux maintenant afficher n'importe lequel de ces journaux en double-cliquant dessus. 

![[Pasted image 20250916144355.png]]


## Web Server Access Logs Analysis
---

Nous interagissons quotidiennement avec de nombreux sites web. Parfois, nous voulons simplement consulter le site, et parfois, nous voulons nous connecter ou télécharger un fichier dans un champ de saisie disponible. Il s'agit simplement de différents types de requêtes que nous adressons à un site web. Toutes ces requêtes sont enregistrées par le site web et stockées dans un fichier log sur le serveur web qui héberge ce site.

Ce fichier log contient toutes les requêtes adressées au site web, ainsi que des informations sur la période, l'adresse IP requise, le type de requête et l'URL. Voici les champs extraits d'un exemple de fichier log provenant d'un fichier log d'accès au serveur web Apache, qui se trouve dans le répertoire : /var/log/apache2/access.log 

- - **IP Address:** “172.16.0.1” - L'adresse IP de l'utilisateur qui a effectué la requête.
    
- **Timestamp:** “[06/Jun/2024:13:58:44]” - Le moment où la demande a été effectuée sur le site web.
    
- **Request:** Les détails de la demande.
    
    - **HTTP Method:** “GET” - Indique au site Web quelle action doit être effectuée sur la requête.
    - **URL:** “/” - La ressource demandée.
- **Status Code:** “200” - Réponse du serveur. Des chiffres différents indiquent des résultats de réponse différents.
    
- **User-Agent:** “Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36” - Informations sur le système d'exploitation, le navigateur, etc. de l'utilisateur au moment de la demande.