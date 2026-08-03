---
created: 02-septembre-2024 - 09:52
tags:
  - PyramidOfPain
---

# Pyramid Of Pain

Apprenez ce qu'est la pyramide de la douleur et comment utiliser ce modèle pour déterminer le niveau de difficulté que rencontrera un adversaire pour modifier les indicateurs qui lui sont associés, ainsi que sa campagne.
***

### Introduction

La **pyramide de la douleur** est un modèle conceptuel élaboré par l'expert en sécurité David J. Bianco pour illustrer l'impact de la perturbation de différents types d'indicateurs de l'adversaire dans le domaine de la cybersécurité. La pyramide classe ces indicateurs en six niveaux en fonction de leur difficulté à être détectés par les défenseurs et du niveau de douleur qu'ils causent aux attaquants lorsqu'ils sont perturbés.
***

### The 6 Levels of Pain

Voici un aperçu de chaque niveau, du plus bas (le plus facile à détecter) au plus haut (le plus difficile à détecter)
![[Pyramid of Pain Image.jpg]]
***
#### 1.Hash Values (Trivial)

Selon Microsoft, la valeur de hachage est une valeur numérique de longueur fixe qui identifie les données de manière unique. Une valeur de hachage est le résultat d'un algorithme de hachage. Voici quelques-uns des algorithmes de hachage les plus courants :

- MD5
- SHA-1
- SHA-2

Un hachage n'est pas considéré comme cryptographiquement sûr si deux fichiers ont la même valeur de hachage ou le même condensé.

Les professionnels de la sécurité utilisent généralement les valeurs de hachage pour mieux comprendre un échantillon spécifique de logiciel malveillant, un fichier malveillant ou suspect, et comme moyen d'identifier et de référencer de manière unique l'artefact malveillant.

Vous avez probablement lu des rapports sur les ransomwares dans le passé, où les chercheurs en sécurité fournissaient les hachages liés aux fichiers malveillants ou suspects utilisés à la fin du rapport.Vous pouvez consulter le rapport DFIR et les blogs de recherche sur les menaces de FireEye si vous souhaitez en voir un exemple.

Différents outils en ligne peuvent être utilisés pour effectuer des recherches de hachage, comme VirusTotal et Metadefender Cloud - OPSWAT.

**VirusTotal**:
![[VirusTotal Image.png]]

**MetaDefender Cloud - OPSWAT**
![[MetaDefender Cloud Image.png]]

Comme vous l'avez peut-être remarqué, il est très facile de repérer un fichier malveillant si nous disposons de la valeur de hachage dans notre arsenal.Cependant, en tant qu'attaquant, il est trivial de modifier un fichier, ne serait-ce que d'un seul bit, ce qui produirait une valeur de hachage différente. Compte tenu du grand nombre de variantes et d'exemples de logiciels malveillants ou de rançongiciels connus, il peut s'avérer difficile de détecter les menaces en utilisant les hachages de fichiers comme indicateurs de compromission (IOC).
***

#### 2.IP Adresses (Easy)

Dans la pyramide de la douleur, les adresses IP sont indiquées par la couleur verte. Vous vous demandez peut-être pourquoi et à quoi vous pouvez associer la couleur verte ?

Du point de vue de la défense, la connaissance des adresses IP utilisées par un adversaire peut s'avérer précieuse. Une tactique de défense courante consiste à bloquer, à abandonner ou à refuser les requêtes entrantes provenant d'adresses IP sur votre paramètre ou votre pare-feu externe. Cette tactique n'est souvent pas à l'épreuve des balles, car il est facile pour un adversaire expérimenté de se rétablir en utilisant simplement une nouvelle adresse IP publique.

L'utilisation de Fast Flux est l'un des moyens par lesquels un adversaire peut rendre difficile l'exécution d'un blocage d'IP.

Selon Akamai, Fast Flux est une technique DNS utilisée par les botnets pour dissimuler les activités de phishing, de proxy web, de diffusion de logiciels malveillants et de communication de logiciels malveillants derrière des hôtes compromis agissant comme des proxys. L'objectif de l'utilisation du réseau Fast Flux est de rendre la communication entre les logiciels malveillants et leur serveur de commande et de contrôle (C&C) difficile à découvrir par les professionnels de la sécurité.

Ainsi, le concept principal d'un réseau Fast Flux est d'avoir plusieurs adresses IP associées à un nom de domaine, qui change constamment.Palo Alto a créé un excellent scénario fictif pour expliquer le Fast Flux : "Fast Flux 101 : How Cybercriminals Improve the Resilience of Their Infrastructure to Evade Detection and Law Enforcement Takedowns" (Fast Flux 101 : comment les cybercriminels améliorent la résilience de leur infrastructure pour échapper à la détection et aux démantèlements par les forces de l'ordre)
***
#### 3.Domain Names (Simple)

Les noms de domaine peuvent être considérés comme une simple correspondance entre une adresse IP et une chaîne de texte. Un nom de domaine peut contenir un domaine et un domaine de premier niveau (evilcorp.com) ou un sous-domaine suivi d'un domaine et d'un domaine de premier niveau (tryhackme.evilcorp.com).

Les noms de domaine peuvent être un peu plus difficiles à changer pour les attaquants, car ils devront probablement acheter le domaine, l'enregistrer et modifier les enregistrements DNS. Malheureusement pour les défenseurs, de nombreux fournisseurs de DNS ont des normes peu rigoureuses et proposent des API qui permettent aux pirates de changer de domaine encore plus facilement.
***

#### 4.1 Host Artifacts (Annoying)

Faisons un pas de plus vers la zone jaune.

À ce niveau, l'attaquant se sentira un peu plus ennuyé et frustré si vous parvenez à détecter l'attaque.À ce niveau de détection, l'attaquant devra revenir en arrière et modifier ses outils et méthodologies d'attaque.Cela prend beaucoup de temps à l'attaquant et il devra probablement consacrer davantage de ressources à ses outils d'attaque.

Les artefacts de l'hôte sont les traces ou les éléments observables que les attaquants laissent sur le système, tels que les valeurs de registre, l'exécution de processus suspects, les schémas d'attaque ou les IOC (indicateurs de compromission), les fichiers déposés par des applications malveillantes ou tout ce qui est exclusif à la menace actuelle.
***
#### 4.2 Network Artifacts (Annoying)

Les artefacts de réseau appartiennent également à la zone jaune de la pyramide de la douleur. Cela signifie que si vous pouvez détecter la menace et y répondre, l'attaquant aura besoin de plus de temps pour revenir en arrière et changer ses tactiques ou modifier les outils, ce qui vous donne plus de temps pour répondre et détecter les menaces à venir ou remédier aux menaces existantes.

Un artefact de réseau peut être une chaîne User-Agent, des informations C2 ou des motifs URI suivis par les requêtes HTTP POST. Un attaquant peut utiliser une chaîne User-Agent qui n'a pas été observée dans votre environnement auparavant ou qui semble sortir de l'ordinaire. User-Agent est défini par la RFC2616 comme le champ d'en-tête de requête qui contient les informations sur l'agent utilisateur à l'origine de la requête.

Les artefacts de réseau peuvent être détectés dans les PCAP de Wireshark (fichier contenant les données de paquets d'un réseau) en utilisant un analyseur de protocole réseau tel que TShark ou en explorant la journalisation IDS (système de détection d'intrusion) à partir d'une source telle que Snort.

Requêtes HTTP POST contenant des chaînes de caractères suspectes :
![[Network Artifacts Image 1.png]]

Utilisons TShark pour filtrer les chaînes User-Agent en utilisant la commande suivante :

- tshark --Y http.request -T fields -e http.host -e http.user_agent -r analysis_file.pcap

![[Network Artifacts Image 2.png]]

Voici les chaînes User-Agent les plus courantes trouvées pour le cheval de Troie Emotet Downloader

Si vous pouvez détecter les chaînes User-Agent personnalisées que l'attaquant utilise, vous pourrez peut-être les bloquer, ce qui créera plus d'obstacles et rendra plus difficile sa tentative de compromettre le réseau.
***
#### 5.Tools (Challenging)

À ce stade, nous avons renforcé nos capacités de détection des artefacts. Le pirate abandonnera probablement ses tentatives d'intrusion dans votre réseau ou retournera sur ses pas pour essayer de créer un nouvel outil servant le même objectif. La partie est terminée pour les attaquants, car ils devront investir de l'argent dans la construction d'un nouvel outil (s'ils en sont capables), trouver un outil qui a le même potentiel, ou même suivre une formation pour apprendre à maîtriser un certain outil.

Les attaquants utiliseraient ces utilitaires pour créer des macro-documents malveillants (maldocs) pour des tentatives de spearphishing, une porte dérobée pouvant être utilisée pour établir une infrastructure de commande et de contrôle (C2), tout fichier .EXE et .DLL personnalisé, des charges utiles ou des craqueurs de mots de passe.
***
Les signatures antivirus, les règles de détection et les règles YARA peuvent être des armes redoutables contre les attaquants à ce stade.

MalwareBazaar et Malshare sont de bonnes ressources pour vous permettre d'accéder aux échantillons, aux flux malveillants et aux résultats de YARA - tous ces éléments peuvent s'avérer très utiles dans le cadre de la chasse aux menaces et de la réponse aux incidents.

Pour les règles de détection, SOC Prime Threat Detection Marketplace est une excellente plateforme, où les professionnels de la sécurité partagent leurs règles de détection pour différents types de menaces, y compris les derniers CVE exploités dans la nature par les adversaires.
***
#### 6.TTPs (Tought)

TTPs signifie Tactiques, Techniques et Procédures. Il s'agit de l'ensemble de la matrice ATT&CK de MITRE, c'est-à-dire toutes les étapes suivies par un adversaire pour atteindre son objectif, depuis les tentatives d'hameçonnage jusqu'à la persistance et l'exfiltration des données.

Si vous pouvez détecter les TTP et y répondre rapidement, vous ne laissez pratiquement aucune chance aux adversaires de riposter.Par exemple, si vous pouvez détecter une attaque de type "Pass-the-Hash" à l'aide de la surveillance du journal des événements Windows et y remédier, vous serez en mesure de trouver l'hôte compromis très rapidement et d'arrêter le mouvement latéral à l'intérieur de votre réseau. À ce stade, deux options s'offrent à l'attaquant :

1. Revenir en arrière, faire plus de recherche et de formation, reconfigurer leurs outils personnalisés
2. Abandonner et trouver une autre cible

L'option 2 semble certainement moins gourmande en temps et en ressources.