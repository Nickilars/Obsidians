---
created: 02-septembre-2024 - 11:36
tags:
  - CyberKillChain
---

# Cyber Kill Chain

Le Framework "Cyber Kill Chain" est conçu pour l'identification et la prévention des intrusions dans les réseaux. Vous apprendrez ce que les adversaires doivent faire pour atteindre leurs objectifs.
***
## Introduction

![[Cyber Kill Chain image.png]]

Le terme "kill chain" est un concept militaire lié à la structure d'une attaque. Il comprend l'identification de la cible, la décision et l'ordre d'attaquer la cible, et enfin la destruction de la cible.

C'est grâce à Lockheed Martin, une entreprise mondiale de sécurité et d'aérospatiale, que le Framework Cyber Kill Chain® a été établi en 2011 pour le secteur de la cybersécurité, sur la base d'un concept militaire. Ce Framework définit les étapes utilisées par les adversaires ou les acteurs malveillants dans le cyberespace.Pour réussir, un adversaire doit passer par toutes les phases de la chaîne de la mort. Nous allons passer en revue les phases d'attaque et vous aider à mieux comprendre les adversaires et leurs techniques d'attaque pour vous défendre.
***
Pourquoi est-il donc important de comprendre le fonctionnement de la Cyber Kill Chain ?

La Cyber Kill Chain vous aidera à comprendre et à vous protéger contre les attaques de ransomware, les failles de sécurité et les menaces persistantes avancées (APT). Vous pouvez l'utiliser pour évaluer la sécurité de votre réseau et de votre système en identifiant les contrôles de sécurité manquants et en comblant certaines lacunes en matière de sécurité en fonction de l'infrastructure de votre entreprise.

En comprenant la Cyber Kill Chain en tant qu'analyste SOC, chercheur en sécurité, chasseur de menaces ou intervenant en cas d'incident, vous serez en mesure de reconnaître les tentatives d'intrusion et de comprendre les buts et les objectifs de l'intrus.

Les différentes phases d'attaques sont les suivantes:

- Reconnaissance
- Weaponization
- Delivery
- Exploitation
- Installation
- Command & Control
- Actions on Objectives
***
## Reconnaissance

![[Cyber Kill Chain Image 1.png]]
Pour savoir ce qu'est la reconnaissance du point de vue de l'attaquant, définissons d'abord le terme "reconnaissance".

La **reconnaissance** consiste à découvrir et à collecter des informations sur le système et la victime. La phase de reconnaissance est la phase de planification pour les adversaires.

L'OSINT (Open-Source Intelligence) fait également partie de la reconnaissance. L'OSINT est la première étape qu'un attaquant doit franchir pour mener à bien les phases suivantes d'une attaque.Il doit étudier la victime en recueillant toutes les informations disponibles sur l'entreprise et ses employés, telles que la taille de l'entreprise, les adresses électroniques et les numéros de téléphone, à partir de ressources accessibles au public, afin de déterminer la meilleure cible pour l'attaque.

Voyons cela du point de vue de l'attaquant qui, au départ, ne sait pas quelle entreprise il veut attaquer.
***
Voici le scénario : Un attaquant malveillant qui se fait appeler "Megatron" décide de mener une attaque très sophistiquée qu'il prépare depuis des années ; il a étudié et recherché différents outils et techniques qui pourraient l'aider à atteindre la dernière phase de la chaîne de la mort cybernétique. Mais il doit d'abord commencer par la phase de reconnaissance.

Afin d'opérer dans cette phase, l'attaquant doit mener des activités OSINT.Jetons un coup d'œil à la collecte d'e-mails.

La collecte d'adresses électroniques consiste à obtenir des adresses électroniques à partir de services publics, payants ou gratuits. Un pirate peut utiliser la collecte d'adresses électroniques pour mener une attaque par hameçonnage (un type d'attaque par ingénierie sociale utilisé pour voler des données sensibles, notamment des identifiants de connexion et des numéros de carte de crédit). L'attaquant dispose d'un arsenal d'outils à des fins de reconnaissance. En voici quelques-uns :

- <mark style="background: #FF5582A6;">theHarvester</mark> - outre la collecte de courriels, cet outil est également capable de collecter des noms, des sous-domaines, des IP et des URL à l'aide de plusieurs sources de données publiques.
- <mark style="background: #FF5582A6;">Hunter.io</mark> - il s'agit d'un outil de chasse à l'email qui vous permettra d'obtenir les informations de contact associées au domaine.
- <mark style="background: #FF5582A6;">OSINT Framework</mark> - OSINT Framework fournit une collection d'outils OSINT basés sur différentes catégories

Un pirate utilise également des sites web de médias sociaux tels que LinkedIn, Facebook, Twitter et Instagram pour collecter des informations sur une victime spécifique qu'il souhaite attaquer ou sur l'entreprise. Les informations trouvées sur les médias sociaux peuvent être utiles à un pirate pour mener une attaque par hameçonnage.
***
## Weaponization

![[Cyber Kill Chain Image 2.png]]
Après une phase de reconnaissance réussie, "Megatron" travaille à la fabrication d'une "arme de destruction". Il préfère ne pas interagir directement avec la victime et créer un "weaponizer" qui, selon Lockheed Martin, combine un logiciel malveillant et un exploit en une charge utile livrable. La plupart des attaquants utilisent généralement des outils automatisés pour générer les logiciels malveillants ou se réfèrent au DarkWeb pour acheter les logiciels malveillants. Les acteurs plus sophistiqués ou les groupes APT (Advanced Persistent Threat) parrainés par un pays écrivent leurs propres logiciels malveillants pour rendre l'échantillon de logiciel malveillant unique et échapper à la détection sur la cible.

Définissons d'abord quelques termes avant d'analyser la phase d'armement.

- **Malware** is a program or software that is designed to damage, disrupt, or gain unauthorized access to a computer.
- Un **exploit** est un programme ou un code qui tire parti d'une vulnérabilité ou d'une faille dans l'application ou le système.
- Une **charge utile** (**Payload**) est un code malveillant que l'attaquant exécute sur le système.
***
Continuant avec notre adversaire, "Megatron" choisit...

"Megatron" choisit d'acheter une charge utile déjà écrite à quelqu'un d'autre dans le DarkWeb, afin de pouvoir consacrer plus de temps aux autres phases.

Dans la phase d'armement, l'attaquant :
- Créer un document Microsoft Office infecté contenant une macro malveillante ou des scripts VBA (Visual Basic for Applications). Si vous souhaitez en savoir plus sur les macros et les scripts VBA, veuillez consulter l'article "Intro to Macros and VBA For Script Kiddies" (Introduction aux macros et aux scripts VBA pour les enfants) de TrustedSec.
- Un pirate peut créer une charge utile malveillante ou un ver très sophistiqué, l'implanter sur les clés USB, puis les distribuer en public. Un exemple de virus.
- Un attaquant choisira des techniques de commande et de contrôle (C2) pour exécuter les commandes sur la machine de la victime ou livrer d'autres charges utiles. Pour en savoir plus sur les techniques C2, consultez le site MITRE ATT&CK.
- Un attaquant choisirait un implant de porte dérobée (le moyen d'accéder au système informatique, ce qui inclut le contournement des mécanismes de sécurité).
***
## Delivery

![[Cyber Kill Chain Image 3.png]]
La phase de livraison est celle où "Megatron" décide de choisir la méthode de transmission de la charge utile ou du logiciel malveillant. Il dispose d'un grand nombre d'options :

- Courriel d'hameçonnage : après avoir effectué la reconnaissance et déterminé les cibles de l'attaque, l'acteur malveillant conçoit un courriel malveillant qui vise soit une personne spécifique (attaque par hameçonnage), soit plusieurs personnes au sein de l'entreprise. Le courriel contiendrait une charge utile ou un logiciel malveillant. Par exemple, "Megatron" apprendrait que Nancy, du service des ventes de l'entreprise A, aime constamment les messages publiés sur LinkedIn par Scott, un gestionnaire de prestation de services de l'entreprise B. Il supposerait qu'ils communiquent tous les deux par le biais d'e-mails professionnels. "Megatron" rédigerait un courriel en utilisant le prénom et le nom de Scott, en faisant en sorte que le domaine ressemble à celui de l'entreprise dans laquelle Scott travaille. L'attaquant envoie ensuite à Nancy un faux courriel de type "Invoice", qui contient la charge utile.
- Distribuer des clés USB infectées dans des lieux publics tels que des cafés, des parkings ou dans la rue. Un pirate peut décider de mener une attaque sophistiquée par dépôt de clés USB en imprimant le logo de l'entreprise sur les clés USB et en les envoyant par la poste à l'entreprise tout en se faisant passer pour un client qui envoie les clés USB en cadeau. Pour en savoir plus sur l'une de ces attaques similaires, consultez le site CSO Online "Cybercriminal group mails malicious USB dongles to targeted companies" (Un groupe de cybercriminels envoie des clés USB malveillantes à des entreprises ciblées).
- Attaque par trou d'eau. Une attaque par trou d'eau est une attaque ciblée conçue pour viser un groupe spécifique de personnes en compromettant le site web qu'elles visitent habituellement et en les redirigeant ensuite vers le site web malveillant choisi par l'attaquant. L'attaquant recherche une vulnérabilité connue du site web et tente de l'exploiter. Il encourage les victimes à visiter le site web en envoyant des courriels "inoffensifs" indiquant l'URL malveillante afin de rendre l'attaque plus efficace. Après avoir visité le site web, la victime télécharge involontairement un logiciel malveillant ou une application malveillante sur son ordinateur. Ce type d'attaque est appelé "drive-by download". Il peut s'agir, par exemple, d'un pop-up malveillant demandant de télécharger une fausse extension de navigateur.
***
## Exploitation

![[Cyber Kill Chain Image 4.png]]
Pour accéder au système, un attaquant doit exploiter la vulnérabilité. Dans cette phase, "Megatron" a fait preuve d'un peu de créativité - il a créé deux courriels de phishing, l'un contenant un lien de phishing vers une fausse page de connexion à Office 365 et l'autre contenant une pièce jointe macro qui exécuterait un ransomware lorsque la victime l'ouvrirait. "Megatron" a réussi à mettre en œuvre ses exploits et à amener deux victimes à cliquer sur le lien malveillant et à ouvrir le fichier malveillant.

Après avoir accédé au système, l'acteur malveillant peut exploiter les vulnérabilités du logiciel, du système ou du serveur pour élever ses privilèges ou se déplacer latéralement dans le réseau. Selon CrowdStrike, le déplacement latéral fait référence aux techniques qu'un acteur malveillant utilise après avoir obtenu un accès initial à la machine de la victime pour se déplacer plus profondément dans un réseau afin d'obtenir des données sensibles.
***
À ce stade, l'attaquant peut également utiliser un "exploit du jour zéro". Selon FireEye, "l'exploit du jour zéro ou la vulnérabilité du jour zéro est un exploit inconnu dans la nature qui expose une vulnérabilité dans un logiciel ou un matériel et peut créer des problèmes compliqués bien avant que quelqu'un ne se rende compte que quelque chose ne va pas. Un exploit "zero-day" ne laisse AUCUNE possibilité de détection au départ".

Ce sont des exemples de la manière dont un attaquant procède à l'exploitation :

- La victime déclenche l'exploit en ouvrant la pièce jointe au courriel ou en cliquant sur un lien malveillant.
- Utilisation d'un exploit de type "zero-day".
- Exploiter les vulnérabilités logicielles, matérielles ou même humaines.
- Un attaquant déclenche l'exploitation des vulnérabilités basées sur le serveur.
***
## Installation

![[Cyber Kill Chain Image 5.png]]
Comme vous l'avez appris lors de la phase d'armement, la porte dérobée permet à un attaquant de contourner les mesures de sécurité et de dissimuler l'accès.Une porte dérobée est également appelée point d'accès.

Une fois que l'attaquant a accédé au système, il voudra y accéder à nouveau s'il perd la connexion, s'il est détecté et que l'accès initial lui est retiré, ou si le système est corrigé par la suite. Il n'y aura plus accès. C'est à ce moment-là que l'attaquant doit installer une porte dérobée persistante. <mark style="background: #FF5582A6;">Une porte dérobée persistante</mark> (**Persistent** **Backdoor**)permet à l'attaquant d'accéder au système qu'il a compromis dans le passé. Vous pouvez consulter la salle de persistance Windows sur TryHackMe pour apprendre comment un attaquant peut obtenir la persistance sur Windows.
***
La persistance peut être obtenue grâce à:

- Installation d'un shell web sur le serveur web. Un shell web est un script malveillant écrit dans des langages de programmation de développement web tels que ASP, PHP ou JSP, utilisé par un attaquant pour conserver l'accès au système compromis. En raison de la simplicité du shell web et du formatage des fichiers (.php, .asp, .aspx, .jsp, etc.), il peut être difficile de le détecter et il peut être considéré comme bénin. Vous pouvez consulter cet excellent article publié par Microsoft sur les différentes attaques par shell web.
- Installation d'une porte dérobée sur la machine de la victime. Par exemple, l'attaquant peut utiliser Meterpreter pour installer une porte dérobée sur la machine de la victime.Meterpreter est une charge utile du Metasploit Framework qui fournit un shell interactif à partir duquel un attaquant peut interagir avec la machine de la victime à distance et exécuter le code malveillant.
- Création ou modification des services Windows. Cette technique est connue sous le nom de T1543.003 sur MITRE ATT&CK (MITRE ATT&CK® est une base de connaissances sur les tactiques et les techniques des adversaires basées sur des scénarios réels). Un pirate peut créer ou modifier les services Windows pour exécuter régulièrement les scripts malveillants ou les charges utiles dans le cadre de la persistance. Un pirate peut utiliser des outils tels que sc.exe (sc.exe permet de créer, de démarrer, d'arrêter, d'interroger ou de supprimer n'importe quel service Windows) et Reg pour modifier les configurations des services. Il peut également masquer la charge utile malveillante en utilisant un nom de service connu pour être lié au système d'exploitation ou à un logiciel légitime.
- Ajouter l'entrée aux "clés d'exécution" de la charge utile malveillante dans le registre ou le dossier de démarrage. Ainsi, la charge utile s'exécutera chaque fois que l'utilisateur se connectera à l'ordinateur. Selon MITRE ATT&CK, il existe un dossier de démarrage pour les comptes d'utilisateurs individuels et un dossier de démarrage pour l'ensemble du système qui sera vérifié quel que soit le compte d'utilisateur qui se connecte.

Au cours de cette phase, l'attaquant peut également utiliser la technique du <mark style="background: #FFF3A3A6;">**Timestomping**</mark> pour éviter d'être détecté par l'enquêteur judiciaire et pour faire apparaître le logiciel malveillant comme faisant partie d'un programme légitime. La technique du Timestomping permet à un attaquant de modifier les horodatages du fichier, y compris les heures de modification, d'accès, de création et de changement.
***
## Command & Control - C2

![[Cyber Kill Chain Image 6.png]]
Après avoir obtenu la persistance et exécuté le logiciel malveillant sur la machine de la victime, "Megatron" ouvre le canal C2 (commande et contrôle) par l'intermédiaire du logiciel malveillant afin de contrôler et de manipuler la victime à distance. Ce terme est également connu sous le nom de **C&C** ou **C2** **Beaconing**. Il s'agit d'un type de communication malveillante entre un serveur C&C et un logiciel malveillant sur l'hôte infecté. L'hôte infecté communique en permanence avec le serveur C&C ; c'est aussi de là que vient le terme "beaconing".

Le point d'accès compromis communique avec un serveur externe mis en place par un pirate afin d'établir un canal de commande et de contrôle. Une fois la connexion établie, l'attaquant a le contrôle total de la machine de la victime. Jusqu'à récemment, IRC (Internet Relay Chat) était le canal C2 traditionnel utilisé par les attaquants. Ce n'est plus le cas, car les solutions de sécurité modernes peuvent facilement détecter le trafic IRC malveillant.
***
Les canaux C2 les plus courants utilisés par les adversaires de nos jours :

- Les protocoles HTTP sur le port 80 et HTTPS sur le port 443 - ce type de balisage mélange le trafic malveillant avec le trafic légitime et peut aider l'attaquant à échapper aux pare-feu.
- DNS (serveur de noms de domaine). La machine infectée envoie constamment des requêtes DNS au serveur DNS appartenant à l'attaquant. Ce type de communication C2 est également connu sous le nom de tunnel DNS.

Il est important de noter qu'un adversaire ou un autre hôte compromis peut être le propriétaire de l'infrastructure C2.
***
## Actions on Objectives (Exfiltration)

![[Cyber Kill Chain Image 7.png]]
Après avoir traversé les six phases de l'attaque, "Megatron" peut enfin atteindre ses objectifs, c'est-à-dire agir sur les objectifs initiaux. Avec un accès direct au clavier, l'attaquant peut réaliser les actions suivantes :

- Procéder à une escalade des privilèges (obtenir un accès élevé, tel qu'un accès d'administrateur de domaine, à partir d'un poste de travail en exploitant la mauvaise configuration).
- Reconnaissance interne (par exemple, un attaquant peut interagir avec un logiciel interne pour en découvrir les vulnérabilités).
- Mouvement latéral dans l'environnement de l'entreprise.
- Collecter et exfiltrer des données sensibles.
- Suppression des sauvegardes et des copies fantômes. Shadow Copy est une technologie Microsoft qui permet de créer des copies de sauvegarde, des instantanés de fichiers informatiques ou de volumes.
- Écraser ou corrompre des données.
***

# Résumé

La Cyber Kill Chain a été développée par Lockheed Martin et se concentre sur les étapes que les attaquants suivent pour mener une attaque. Ce modèle est principalement axé sur les attaques basées sur des logiciels malveillants (malware) et se compose de sept étapes :

1. **Reconnaissance** : L'attaquant collecte des informations sur la cible, identifiant les vulnérabilités potentielles.
2. **Armement** : L'attaquant prépare une charge utile (payload) malveillante, par exemple, en créant un virus ou un cheval de Troie.
3. **Livraison** : La charge utile est livrée à la cible via des moyens comme des emails de phishing, des fichiers infectés, etc.
4. **Exploitation** : Le malware s'exécute en exploitant une vulnérabilité sur la machine cible.
5. **Installation** : Le malware s'installe sur le système cible pour établir une persistance.
6. **Commande et contrôle (C2)** : Le malware contacte le serveur de commande et de contrôle de l'attaquant pour recevoir des instructions.
7. **Actions sur objectifs** : L'attaquant commence à réaliser ses objectifs, tels que le vol de données, le sabotage, etc.

La Cyber Kill Chain est un modèle linéaire et est principalement utile pour comprendre les attaques classiques, où les attaquants suivent un chemin relativement prévisible.