---
created: 15-août-2024 - 11:43
tags:
  - Network
  - VPN
  - Firewall
---

# Extanding Your Network

Découvrez certaines des technologies utilisées pour étendre les réseaux à l'internet et leurs motivations.
***
## Introduction au transfert de port

La redirection de port est un élément essentiel de la connexion des applications et des services à l'internet. Sans transfert de port, les applications et les services tels que les serveurs web ne sont disponibles que pour les appareils situés dans le même réseau direct.

Prenons l'exemple du réseau ci-dessous. Au sein de ce réseau, le serveur dont l'adresse IP est "192.168.1.10" exécute un serveur web sur le port 80. Seuls les deux autres ordinateurs de ce réseau pourront y accéder (c'est ce qu'on appelle un intranet).

![[Intra Image.svg]]

Si l'administrateur souhaite que le site web soit accessible au public (via Internet), il doit mettre en place une redirection de port, comme dans le diagramme ci-dessous :

![[WebServer Image.svg]]

Avec cette conception, le réseau n° 2 pourra désormais accéder au serveur web fonctionnant sur le réseau n° 1 en utilisant l'adresse IP publique du réseau n° 1 (82.62.51.70).

Il est facile de confondre le transfert de port avec les comportements d'un pare-feu. Toutefois, à ce stade, il suffit de comprendre que la redirection de port ouvre des ports spécifiques (rappelons le fonctionnement des paquets). En comparaison, les pare-feu déterminent si le trafic peut passer par ces ports (même si ces ports sont ouverts par la redirection de port).
***
## Firewall (Pare-feu)

Un pare-feu est un dispositif au sein d'un réseau chargé de déterminer quel trafic est autorisé à entrer et à sortir. Il s'agit en quelque sorte d'un dispositif de sécurité frontalier pour un réseau. Un administrateur peut configurer un pare-feu pour autoriser ou refuser l'entrée ou la sortie du trafic sur un réseau en fonction de nombreux facteurs tels que :

- D'où vient le trafic (le pare-feu a-t-il reçu l'ordre d'accepter ou de refuser le trafic en provenance d'un réseau spécifique ?)
- Quelle est la destination du trafic ? (a-t-on demandé au pare-feu d'accepter ou de refuser le trafic destiné à un réseau spécifique ?)
- À quel port le trafic est-il destiné ? (le pare-feu a-t-il été configuré pour accepter/refuser le trafic destiné au port 80 uniquement ?)
- Quel est le protocole utilisé par le trafic ? (a-t-on demandé au pare-feu d'accepter ou de refuser le trafic UDP, TCP ou les deux ?)

Les pare-feu procèdent à l'inspection des paquets pour déterminer les réponses à ces questions.

Il existe des pare-feu de toutes les formes et de toutes les tailles. Qu'il s'agisse d'équipements dédiés (souvent présents dans les grands réseaux comme les entreprises) capables de gérer une grande quantité de données, de routeurs résidentiels (comme chez vous !) ou de logiciels tels que Snort, les pare-feu peuvent être classés en 2 à 5 catégories.

Le tableau ci-dessous présente les deux principales catégories de pare-feu :

|                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Firewall Category** | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Stateful              | Ce type de pare-feu utilise l'ensemble des informations d'une connexion ; plutôt que d'inspecter un paquet individuel, il détermine le comportement d'un dispositif sur la base de l'ensemble de la connexion.<br><br>Ce type de pare-feu consomme beaucoup de ressources par rapport aux pare-feu sans état, car la prise de décision est dynamique. Par exemple, un pare-feu pourrait autoriser les premières parties d'un échange TCP qui échouerait par la suite.<br><br>Si une connexion en provenance d'un hôte est mauvaise, il bloquera l'ensemble du dispositif.                                                                                                      |
| Stateless             | Ce type de pare-feu utilise un ensemble statique de règles pour déterminer si des paquets individuels sont acceptables ou non. Par exemple, un appareil qui envoie un mauvais paquet ne signifie pas nécessairement que l'appareil entier est bloqué.<br><br>Bien que ces pare-feux utilisent beaucoup moins de ressources que les autres, ils sont beaucoup plus stupides. Par exemple, ces pare-feu ne sont efficaces qu'en fonction des règles qu'ils définissent.<br><br>Toutefois, ces pare-feu sont très utiles lorsqu'ils reçoivent de grandes quantités de trafic en provenance d'un ensemble d'hôtes (comme dans le cas d'une attaque par déni de service distribué). |
|                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
***
## VPN Basics

Un réseau privé virtuel (ou VPN pour **V**irtual **P**rivate **N**etwork en abrégé) est une technologie qui permet à des appareils situés sur des réseaux distincts de communiquer en toute sécurité en créant un chemin dédié entre eux sur l'internet (appelé tunnel). Les appareils connectés à l'intérieur de ce tunnel forment leur propre réseau privé.

Par exemple, seuls les appareils d'un même réseau (comme ceux d'une entreprise) peuvent communiquer directement. Cependant, un VPN permet à deux bureaux d'être connectés. Prenons le schéma ci-dessous, où il y a trois réseaux :

![[VPN image.svg]]
1. Réseau #1 (Office #1)
2. Réseau #2 (Office #2)
3. Réseau #3 (Deux appareils connecté via un VPN)

Les appareils connectés sur le réseau n° 3 font toujours partie du réseau n° 1 et du réseau n° 2, mais ils se regroupent pour créer un réseau privé (réseau n° 3) sur lequel seuls les appareils connectés via ce VPN peuvent communiquer.

Le tableau ci-dessous présente quelques-uns des autres avantages offerts par un VPN :

| **Bénéfices**                                                                   | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Permet de connecter des réseaux situés dans des lieux géographiques différents. | Par exemple, une entreprise disposant de plusieurs bureaux trouvera les VPN avantageux, car ils permettent d'accéder à des ressources telles que les serveurs/infrastructures à partir d'un autre bureau.                                                                                                                                                                                                                                                                                                                                                                 |
| Offre une protection de la vie privée.                                          | La technologie VPN utilise le cryptage pour protéger les données. Cela signifie qu'elles ne peuvent être comprises que par les appareils à partir desquels elles ont été envoyées et ceux auxquels elles sont destinées, ce qui signifie que les données ne sont pas vulnérables au reniflage.                                                                                                                                                                                                                                                                            |
| Offre l'anonymat.                                                               | Ce cryptage est utile dans les endroits où le réseau WiFi est public et où aucun cryptage n'est fourni par le réseau. Vous pouvez utiliser un VPN pour éviter que votre trafic ne soit vu par d'autres personnes.                                                                                                                                                                                                                                                                                                                                                         |
|                                                                                 | Les journalistes et les militants dépendent des VPN pour rendre compte en toute sécurité des problèmes mondiaux dans les pays où la liberté d'expression est contrôlée.<br><br>Généralement, votre trafic peut être vu par votre FAI et d'autres intermédiaires et, par conséquent, être suivi.<br><br>Le niveau d'anonymat fourni par un VPN dépend de la manière dont les autres appareils du réseau respectent la vie privée. Par exemple, un VPN qui enregistre toutes vos données/historiques est essentiellement le même que de ne pas utiliser un VPN à cet égard. |
***
## LAN Networking Device

***
### Qu'est ce qu'un routeur ?

Le rôle d'un routeur (Router en anglais) est de connecter les réseaux et de faire passer les données entre eux. Pour ce faire, il utilise le routage (Routing).

Le routage est le nom donné au processus de circulation des données sur les réseaux. Cela consiste à créer un chemin entre les réseaux afin que ces données puissent être acheminées avec succès. Les routeurs fonctionnent à la couche 3 du modèle OSI. Ils sont souvent dotés d'une interface interactive (comme un site web ou une console) qui permet à l'administrateur de configurer diverses règles telles que le transfert de port ou le pare-feu.

Le routage est utile lorsque des appareils sont connectés par plusieurs chemins, comme dans l'exemple de diagramme ci-dessous, où le chemin le plus optimal est emprunté :

![[Router Image.svg]]Les routeurs sont des appareils spécialisés qui n'ont pas les mêmes fonctions que les commutateurs (Switches).


Nous pouvons voir que le réseau de l'ordinateur A est connecté au réseau de l'ordinateur B par deux routeurs au milieu. La question est de savoir quel chemin sera emprunté. Différents protocoles décideront de la voie à suivre, mais les facteurs suivants sont à prendre en compte :

- Quel est le chemin le plus court ?
- Quel est le chemin le plus fiable ?
- Quel est le chemin le plus rapide (par exemple, cuivre ou fibre) ?
***
### Qu'est ce qu'un commutateur (Switch)


<mark style="background: #FFB86CA6;">Un commutateur est un dispositif de réseau dédié chargé de fournir un moyen de connexion à plusieurs appareils</mark>. Les commutateurs peuvent faciliter la connexion de nombreux appareils (de 3 à 63) à l'aide de câbles Ethernet.

<mark style="background: #BBFABBA6;">Les commutateurs peuvent fonctionner à la fois à la couche 2 et à la couche 3 du modèle OSI</mark>. Toutefois, ces deux couches sont exclusives dans le sens où les commutateurs de la couche 2 ne peuvent pas fonctionner à la couche 3.

Prenons, par exemple, un commutateur de couche 2 dans le diagramme ci-dessous. Ces commutateurs transmettent des frames (il ne s'agit plus de packets puisque le protocole IP a été supprimé) aux appareils connectés à l'aide de leur adresse MAC.

![[Switch Image.svg]]
Ces commutateurs sont les seuls responsables de l'envoi des trames au bon appareil.

Passons maintenant aux commutateurs de la couche 3. Ces commutateurs sont plus sophistiqués que ceux de la couche 2, car ils peuvent assumer certaines des responsabilités d'un routeur. En effet, ces commutateurs envoient des frames aux appareils (comme le fait la couche 2) et acheminent les packets vers d'autres appareils à l'aide du protocole IP.

Examinons le diagramme ci-dessous d'un commutateur de couche 3 en action. Nous pouvons voir qu'il y a deux adresses IP :

- 192.168.1.1
- 192.168.2.1

Une technologie appelée VLAN (<mark style="background: #FF5582A6;">Virtual Local Area Network</mark>) permet de diviser virtuellement des appareils spécifiques au sein d'un réseau. Cette séparation signifie qu'ils peuvent tous bénéficier d'éléments tels qu'une connexion à l'internet, mais qu'ils sont traités séparément. Cette séparation du réseau est un gage de sécurité, car elle signifie que des règles en place déterminent la manière dont des appareils spécifiques communiquent entre eux. Cette séparation est illustrée dans le diagramme ci-dessous :

![[Switch Image_2.svg]]
Dans le contexte du diagramme ci-dessus, le "service des ventes" et le "service de la comptabilité" pourront accéder à l'internet, mais ne pourront pas communiquer entre eux (bien qu'ils soient connectés au même commutateur).
***
