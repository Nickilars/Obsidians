---
created: 13-août-2024 - 16:38
tags:
  - Network
  - Packets
  - Frames
---

# Packets & Frames

Comprendre comment les données sont divisées en petits morceaux et transmises à un autre appareil par l'intermédiaire d'un réseau
***
## Que sont les Packets et les Frames ?

Les Packets et les Frames sont de petits éléments de données qui, lorsqu'ils sont réunis, forment un élément d'information ou un message plus important. Cependant, il s'agit de deux choses différentes dans le modèle OSI. Une Frame se situe à la couche 2 - la couche de liaison de données, ce qui signifie qu'il n'y a pas d'informations telles que les adresses IP. C'est un peu comme si vous mettiez une enveloppe dans une enveloppe et que vous l'envoyiez. La première enveloppe sera le Packet que vous enverrez, mais une fois qu'elle sera ouverte, l'enveloppe à l'intérieur existera toujours et contiendra des données (il s'agit d'une Frame).

Ce processus s'appelle l'<mark style="background: #FF5582A6;">encapsulation</mark>, dont nous avons parlé dans la salle 3 : le modèle OSI. À ce stade, on peut supposer que lorsque nous parlons d'adresses IP, nous parlons de Packets. Lorsque les informations d'encapsulation sont supprimées, il s'agit de la Frame elle-même.

Les Packets sont un moyen efficace de communiquer des données à travers des dispositifs en réseau. Comme ces données sont échangées en petits morceaux, il y a moins de risques de goulots d'étranglement sur un réseau que de gros messages envoyés en une seule fois.

Par exemple, lors du chargement d'une image à partir d'un site web, cette image n'est pas envoyée à votre ordinateur dans son intégralité, mais plutôt par petits morceaux où elle est reconstruite sur votre ordinateur.

Les paquets ont différentes structures qui dépendent du type de paquet envoyé. Les réseaux sont pleins de normes et de protocoles qui agissent comme un ensemble de règles sur la façon dont le paquet est traité sur un appareil. Avec des milliards d'appareils connectés à l'internet, les choses peuvent rapidement se gâter s'il n'y a pas de normalisation

Exemple avec notre protocole Internet. <mark style="background: #FFB86CA6;">Un packet utilisant ce protocole comporte un ensemble de headers qui contiennent des informations supplémentaires sur les données envoyées sur le réseau</mark>.
***
## TCP/IP (The Three-way Handshake)

**TCP** (ou Transmission Control Protocol) est une autre des règles utilisées dans les réseaux

Ce protocole est très similaire au modèle OSI. Le protocole TCP/IP se compose de quatre couches et n'est sans doute qu'une version résumée du modèle OSI. Ces couches sont les suivantes :

- Application
- Transport
- Internet
- Network Interface

De manière très similaire au fonctionnement du modèle OSI, des informations sont ajoutées à chaque couche du modèle TCP au fur et à mesure que le morceau de données (ou paquet) la traverse. Comme vous vous en souvenez peut-être, ce processus est connu sous le nom d'<mark style="background: #FF5582A6;">encapsulation</mark>, tandis que l'inverse de ce processus est la <mark style="background: #FF5582A6;">décapsulation</mark>.

L'une des caractéristiques du TCP est qu'il est **basé sur la connexion**, ce qui signifie que <mark style="background: #BBFABBA6;">le TCP doit établir une connexion entre un client et un dispositif agissant en tant que serveur avant que les données ne soient envoyées</mark>.

C'est pourquoi le TCP garantit que toutes les données envoyées seront reçues à l'autre bout. Ce processus s'appelle "The Three-way Handshake".
avantages et les inconvénients du TCP :

| Avantages du TCP                                                                                             | Inconveniant du TCP                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Garanti l'intégrité des données                                                                              | Nécessite une connection fiable entre deux appareils. Si un petit morceau de données n'est pas reçu, l'ensemble du morceau de données ne peut pas être utilisé et doit être renvoyé |
| Permet la synchronisation de deux appareils pour éviter l'inondation (flood) de donnée sans le mauvais ordre | Une connection lente peut engorger (BottleNeck) un autres appareil car la connexion sera réservée sur l'autre appareil pendant toute la durée de la connexion                       |
| Execute beaucoup plus de processus pour assurer la fiabilité                                                 |                                                                                                                                                                                     |

Les packets TCP contiennent une varieté d'information connue comme les Headers ajouter pendant l'encapsulation.
Voici quelques exemples des ces headers:

| Header                 | Description                                                                                                                                                                                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Source Port            | Cette valeur est le port ouvert par l'expéditeur pour envoyer le paquet TCP. Cette valeur est choisie au hasard (parmi les ports de 0 à 65535 qui ne sont pas déjà utilisés à ce moment-là).                                                                              |
| Destination Port       | Cette valeur est le numéro de port qu'une application ou un service exécute sur l'hôte distant (celui qui reçoit les données) ; par exemple, un serveur web fonctionnant sur le port 80. Contrairement au port source, cette valeur n'est pas choisie au hasard.          |
| Source IP              | Il s'agit de l'adresse IP de l'appareil qui envoie le paquet.                                                                                                                                                                                                             |
| Destination IP         | Il s'agit de l'adresse IP de l'appareil auquel le paquet est destiné.                                                                                                                                                                                                     |
| Sequence Number        | Lors d'une connexion, le premier élément de données transmis reçoit un numéro aléatoire.                                                                                                                                                                                  |
| Acknowledgement Number | Lorsqu'un numéro de séquence a été attribué à une donnée, le numéro de la donnée suivante sera le numéro de séquence + 1.                                                                                                                                                 |
| Checksum               | C'est cette valeur qui assure l'intégrité du TCP. Un calcul mathématique est effectué et le résultat est mémorisé. Lorsque l'appareil récepteur effectue le calcul mathématique, les données doivent être corrompues si le résultat est différent de ce qui a été envoyé. |
| Data                   | C'est dans cet en-tête que sont stockées les données, c'est-à-dire les octets d'un fichier transmis.                                                                                                                                                                      |
| Flag                   | Cet en-tête détermine comment le paquet doit être traité par l'un ou l'autre appareil pendant le processus de prise de contact. Des flags spécifiques déterminent des comportements spécifiques.                                                                          |
Ensuite, le "Three Hand-way Shake", qui est le terme utilisé pour établir une connexion entre deux appareils. Le "Three Hand-way Shake" communique à l'aide de quelques messages spéciaux, dont les principaux sont présentés dans le tableau ci-dessous :


| Step | Message | Descrition                                                                                                                                                                                                                                                                                            |
| ---- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | SYN     | Un message SYN est le paquet initial envoyé par un client pendant la poignée de main. Ce paquet est utilisé pour initier une connexion et synchroniser les deux appareils.                                                                                                                            |
| 2    | SYN/ACK | Un message SYN est le paquet initial envoyé par un client pendant la poignée de main. Ce paquet est utilisé pour initier une connexion et synchroniser les deux appareils.                                                                                                                            |
| 3    | ACK     | Le paquet d'accusé de réception peut être utilisé par le client ou le serveur pour confirmer qu'une série de messages/paquets a été reçue avec succès.                                                                                                                                                |
| 4    | DATA    | Une fois la connexion établie, les données (telles que les octets d'un fichier) sont envoyées via le message "DATA".                                                                                                                                                                                  |
| 5    | FIN     | Ce paquet est utilisé pour fermer proprement (correctement) la connexion une fois qu'elle est terminée.                                                                                                                                                                                               |
| #    | RST     | Ce paquet met brusquement fin à toute communication. Il s'agit du dernier recours et indique qu'il y a eu un problème au cours du processus. Par exemple, si le service ou l'application ne fonctionne pas correctement, ou si le système présente des défauts tels que des ressources insuffisantes. |
Voici ci-dessous un processus normal de poignée de main à trois voies entre Alice et Bob. Dans la réalité, il s'agit d'un échange entre deux appareils.

![[UDP Image.svg]]Toute donnée envoyée reçoit une séquence de nombres aléatoires et est reconstruite en utilisant cette séquence de nombres et en l'incrémentant de 1. Les deux ordinateurs doivent se mettre d'accord sur la même séquence de nombres pour que les données soient envoyées dans l'ordre correct. Cet ordre est convenu au cours de trois étapes :

- <mark style="background: #FFB86CA6;">SYN</mark> - Client : Voici mon numéro de séquence initial (ISN) à **SYN**chroniser avec (0)
- <mark style="background: #FFF3A3A6;">SYN/ACK</mark> - Serveur : Voici mon numéro de séquence initial (ISN) à **SYN**chroniser avec (5 000), et je reconnais (**ACK**nowledge) votre séquence de numéros initiaux (0)
- <mark style="background: #BBFABBA6;">ACK</mark> - Client : Je reconnais votre numéro de séquence initial (ISN) de (5 000), voici des données qui correspondent à mon ISN+1 (0 + 1).
***
### TCP fermeture d'une connexion

Expliquons rapidement le processus de fermeture d'une connexion par TCP. Tout d'abord, TCP ferme une connexion lorsqu'un appareil a déterminé que l'autre appareil a reçu toutes les données.

Étant donné que TCP réserve des ressources système sur un appareil, il est préférable de fermer les connexions TCP dès que possible.

Pour initier la fermeture d'une connexion TCP, l'appareil envoie un paquet "FIN" à l'autre appareil, qui accuser réception de ce paquet. L'autre appareil devra également accuser réception de ce paquet.
***
## UDP/IP

**UDP** pour <mark style="background: #FF5582A6;">"**U**ser **D**atagram **P**rotocol"</mark>  est un autre protocole utilisé des données entre machine.

Contrairement à son frère TCP. l'UDP est un protocole sans état qui ne nécessite pas de connexion constante entre les deux appareils pour que les données puissent être envoyées. Par exemple, il n'y a pas de poignée de main, ni de synchronisation entre les deux appareils.

Rappelez-vous certaines des comparaisons faites à propos de ces deux protocoles dans la salle 3 : "Modèle OSI". Le protocole UDP est utilisé dans les situations où les applications peuvent tolérer la perte de données (comme le streaming vidéo ou le chat vocal) ou dans les scénarios où une connexion instable n'est pas une fin en soi. 

Voici les avantages et les inconvénients de l'UDP :

| **Advantages of UDP**<br>                                                                                                   | **Disadvantages of UDP**                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Est beaucoup plus rapide que le TCP.                                                                                        | Ne se préoccupe pas de savoir si les données sont reçues ou non.                                         |
| Laisse à l'application (logiciel utilisateur) le soin de décider s'il y a lieu de contrôler la vitesse d'envoi des paquets. | En ce sens, il est très flexible pour les développeurs de logiciels.                                     |
| Ne réserve pas une connexion continue sur un appareil comme le fait le TCP.                                                 | Cela signifie que des connexions instables se traduisent par une mauvaise expérience pour l'utilisateur. |
|                                                                                                                             |                                                                                                          |
Comme mentionné, aucun processus n'a lieu lors de l'établissement d'une connexion entre deux appareils. Cela signifie que l'on ne se préoccupe pas de savoir si les données sont reçues ou non, et qu'il n'y a pas de garanties telles que celles offertes par le protocole TCP, comme l'intégrité des données.

Les paquets UDP sont beaucoup plus simples que les paquets TCP et comportent moins d'en-têtes. Cependant, les deux protocoles partagent certains en-têtes standard dont les suivants:

| **Header**          | **Description**                                                                                                                                                                                                                                                  |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Time to Live (TTL)  | Ce champ définit un délai d'expiration pour le paquet, de sorte qu'il n'encombre pas votre réseau s'il ne parvient jamais à atteindre un hôte ou à s'échapper !                                                                                                  |
| Source Address      | L'adresse IP de l'appareil à partir duquel le paquet est envoyé, afin que les données sachent où retourner.                                                                                                                                                      |
| Destination Address | L'adresse IP de l'appareil auquel le paquet est envoyé afin que les données sachent où se rendre ensuite.                                                                                                                                                        |
| Source Port         | Cette valeur est le port ouvert par l'expéditeur pour envoyer le paquet UDP. Cette valeur est choisie au hasard (parmi les ports de 0 à 65535 qui ne sont pas déjà utilisés à ce moment-là).                                                                     |
| Destination Port    | Cette valeur est le numéro de port qu'une application ou un service exécute sur l'hôte distant (celui qui reçoit les données) ; par exemple, un serveur web fonctionnant sur le port 80. Contrairement au port source, cette valeur n'est pas choisie au hasard. |
| Data                | C'est dans cet en-tête que sont stockées les données, c'est-à-dire les octets d'un fichier transmis.                                                                                                                                                             |
|                     |                                                                                                                                                                                                                                                                  |
Rappelons que l'UDP est sans état. Aucun accusé de réception n'est envoyé au cours d'une connexion.

Ci-dessous, nous voyons une connexion UDP normale entre Alice et Bob. Dans la réalité, il s'agit d'une connexion entre deux appareils.

![[TCP Image.svg]]
***
## Ports 101

Les ports, qui portent bien leur nom, sont un point essentiel pour l'échange de données. Pensez à un port comme un port fluvial. Les navires qui souhaitent accoster au port devront se rendre dans un emplacement compatible avec les dimensions et les installations du navire. Lorsque le navire s'aligne, il se connecte à un emplacement du port. Ainsi, un paquebot de croisière ne peut pas s'amarrer à un emplacement destiné à un navire de pêche et vice versa.

Ces ports déterminent ce qui peut se garer et où - si l'appareil n'est pas compatible, il ne peut pas se garer ici. Les dispositifs de mise en réseau utilisent également des ports pour appliquer des règles strictes lorsqu'ils communiquent les uns avec les autres. Lorsqu'une connexion a été établie, toutes les données envoyées ou reçues par un appareil sont envoyées via ces ports. En informatique, les ports sont des valeurs numériques comprises entre 0 et 65535 (65 535).

Les ports pouvant être compris entre 0 et 65535, on risque rapidement de ne plus savoir quelle application utilise quel port. Un port fluvial occupé, c'est le chaos ! Heureusement, nous associons les applications, les logiciels et les comportements à un ensemble de règles standard. Par exemple, en imposant que toutes les données d'un navigateur web soient envoyées sur le port 80, les développeurs de logiciels peuvent concevoir un navigateur web tel que Google Chrome ou Firefox pour qu'il interprète les données de la même manière.

Cela signifie que tous les navigateurs web partagent désormais une règle commune : les données sont envoyées sur le port 80. L'aspect, la convivialité et la facilité d'utilisation des navigateurs sont laissés à l'appréciation du concepteur ou de l'utilisateur.

Si la règle standard pour les données web est le port 80, quelques autres protocoles se sont vu attribuer une règle standard. Tout port compris entre 0 et 1024 (1 024) est appelé port commun. Nous allons explorer quelques-uns de ces autres protocoles ci-dessous :

| **Protocol**                                                       | **Port Number** | **Description**                                                                                                                                                                                          |
| ------------------------------------------------------------------ | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **F**ile **T**ransfer **P**rotocol (**FTP**)                       | 21              | Ce protocole est utilisé par une application de partage de fichiers construite sur un modèle client-serveur, ce qui signifie que vous pouvez télécharger des fichiers à partir d'un emplacement central. |
| **S**ecure **Sh**ell (**SSH**)<br>                                 | 22              | Ce protocole est utilisé pour se connecter en toute sécurité aux systèmes via une interface textuelle de gestion.                                                                                        |
| **H**yper**T**ext Transfer Protocol (**HTTP**)                     | 80              | Ce protocole est à l'origine du World Wide Web (WWW) ! Votre navigateur l'utilise pour télécharger le texte, les images et les vidéos des pages web.                                                     |
| **H**yper**T**ext **T**ransfer **P**rotocol **S**ecure (**HTTPS**) | 443             | Ce protocole fait exactement la même chose que le précédent, mais en utilisant le cryptage de manière sécurisée.                                                                                         |
| **S**erver **M**essage **B**lock (**SMB**)                         | 445             | Ce protocole est similaire au protocole de transfert de fichiers (FTP) ; cependant, outre les fichiers, SMB vous permet de partager des périphériques tels que des imprimantes.                          |
| **R**emote **D**esktop **P**rotocol (**RDP**)                      | 3389            | Ce protocole est un moyen sûr de se connecter à un système à l'aide d'une interface visuelle (par opposition aux limitations textuelles du protocole SSH).                                               |
|                                                                    |                 |                                                                                                                                                                                                          |
Nous n'avons abordé que brièvement les protocoles les plus courants en matière de cybersécurité. Pour plus d'informations, vous pouvez consulter le tableau des 1024 ports les plus courants -> http://www.vmaxx.net/techinfo/ports.htm.