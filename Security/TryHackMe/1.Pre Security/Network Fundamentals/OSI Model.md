---
created: 13-août-2024 - 15:02
tags:
  - OSI
---

# OSI Model

Apprendre le cadre fondamental de la mise en réseau qui détermine les différentes étapes du traitement des données sur un réseau.
***

## Modèle OSI, Kézako ?

Le modèle OSI (ou <mark style="background: #FF5582A6;">Open Systems Interconnection</mark> model) est un modèle absolument fondamental utilisé dans les réseaux. Ce modèle critique fournit un cadre dictant la manière dont tous les dispositifs en réseau enverront, recevront et interpréteront les données.

L'un des principaux avantages du modèle OSI est que les appareils peuvent avoir des fonctions et des conceptions différentes sur un réseau tout en communiquant avec d'autres appareils. Les données envoyées sur un réseau qui respecte l'uniformité du modèle OSI peuvent être comprises par d'autres appareils.

Le modèle OSI se compose de sept couches (<mark style="background: #FFB8EBA6;">Layers</mark>), illustrées dans le diagramme ci-dessous. Chaque couche a un ensemble différent de responsabilités et est organisée de la couche 7 à la couche 1. À chaque couche individuelle que les données traversent, des processus spécifiques ont lieu et des éléments d'information sont ajoutés à ces données.

Toutefois, pour l'instant, il nous suffit de comprendre que ce processus s'appelle l'<mark style="background: #FFB86CA6;">encapsulation</mark> et de savoir à quoi ressemble le modèle OSI

![[OSI Model.svg]]
***
## Layer 7 - Application

![[Layer 7 - Application.svg]]

La couche application du modèle OSI est la couche qui vous est la plus familière. Cette familiarité s'explique par le fait que la couche application est la couche dans laquelle les protocoles et les règles sont en place pour déterminer comment l'utilisateur doit interagir avec les données envoyées ou reçues.

Les applications courantes telles que les clients de messagerie, les navigateurs ou les logiciels de navigation sur les serveurs de fichiers comme FileZilla fournissent une GUI (<mark style="background: #FFB86CA6;">Graphical User Interface</mark>) permettant aux utilisateurs d'interagir avec les données envoyées ou reçues. 

Protocoles:

- **<mark style="background: #FFB8EBA6;">DNS</mark> (Domain Name System)**: Traduit les noms de domaine en adresses IP.
- **<mark style="background: #FF5582A6;">HTTP/HTTPS</mark> (Hypertext Transfer Protocol / Secure)**: Utilisé pour la navigation web.
- **<mark style="background: #FFB86CA6;">FTP</mark> (File Transfer Protocol)**: Utilisé pour le transfert de fichiers.
- **<mark style="background: #FFF3A3A6;">SMTP</mark> (Simple Mail Transfer Protocol)**: Utilisé pour l'envoi d'e-mails.
- **<mark style="background: #BBFABBA6;">POP3/IMAP</mark> (Post Office Protocol 3 & Internet Message Access Protocol)**: Utilisés pour la réception d'e-mails.
- **<mark style="background: #ADCCFFA6;">Telnet/SSH</mark> (Secure Shell)**: Utilisés pour l'accès à distance aux systèmes.

Ces protocoles facilitent les interactions utilisateur et permettent aux applications de communiquer sur un réseau.
***

## Layer 6 - Presentation

![[Layer 6 - Presntation.svg]]La couche 6 du modèle OSI est la couche dans laquelle la normalisation commence à s'opérer. Les développeurs de logiciels peuvent développer différemment un logiciel tel qu'un client de messagerie, mais les données doivent toujours être traitées de la même manière, quel que soit le mode de fonctionnement du logiciel.

<mark style="background: #FF5582A6;">Cette couche agit comme un traducteur</mark> pour les données en provenance et à destination de la couche application (layer 7). L'ordinateur récepteur comprendra également les données envoyées à un ordinateur dans un format donné et destinées à un autre format. Par exemple, lorsque vous envoyez un courrier électronique, l'autre utilisateur peut avoir un autre client de courrier électronique que vous, mais le contenu du courrier électronique devra toujours s'afficher de la même manière.

Les fonctions de sécurité telles que le cryptage des données (comme <mark style="background: #FFB86CA6;">HTTPS</mark> lors de la visite d'un site sécurisé) interviennent à ce niveau.

Protocoles:

- **SSL/TLS (Secure Sockets Layer / Transport Layer Security) :** Utilisé pour chiffrer les communications, souvent en conjonction avec des protocoles de la couche application comme HTTPS.
- **MIME (Multipurpose Internet Mail Extensions) :** Utilisé pour coder les fichiers multimédias (images, vidéos, etc.) afin qu'ils puissent être envoyés par e-mail.
- **XDR (External Data Representation) :** Utilisé pour convertir les données entre différentes architectures de machines, en garantissant la compatibilité lors de l'échange d'informations.
- **ASN.1 (Abstract Syntax Notation One) :** Un standard pour représenter, encoder, et décoder des données, souvent utilisé dans les systèmes de télécommunications et de sécurité.

Ces protocoles gèrent les aspects liés à la présentation des données, s'assurant qu'elles sont dans un format approprié pour la couche application ou pour la transmission à travers le réseau.
***

## Layer 5 - Session

![[Layer 5 - Session.svg]]

Une fois que les données ont été correctement traduites ou formatées à partir de la couche de présentation (Layer 6), la couche de session (layer 5) commence à établir une connexion avec l'autre ordinateur auquel les données sont destinées. <mark style="background: #FF5582A6;">Lorsqu'une connexion est établie, une session est créée.</mark> Tant que la connexion est active, la session l'est également.

La couche session (layer 5) synchronise les deux ordinateurs pour s'assurer qu'ils sont sur la même longueur d'onde avant l'envoi et la réception des données. Une fois ces vérifications effectuées, la couche session commence à diviser les données envoyées en plus petits morceaux et à envoyer ces morceaux (<mark style="background: #FF5582A6;">packets</mark>) un par un. Cette division est utile car, en cas de perte de connexion, seuls les morceaux qui n'ont pas encore été envoyés devront être renvoyés, et non l'ensemble des données (comme pour le chargement d'un fichier de sauvegarde dans un jeu vidéo).

Il convient de noter que les sessions sont uniques, ce qui signifie que les données ne peuvent pas être transférées d'une session à l'autre, mais en fait, seulement à travers chaque session.

Protocoles:

- **NetBIOS (Network Basic Input/Output System) :** Permet la communication entre applications sur différents ordinateurs au sein d'un réseau local, en établissant des sessions pour l'échange de données.
- **RPC (Remote Procedure Call) :** Permet à un programme d'exécuter une procédure ou une fonction sur un autre ordinateur, en établissant une session pour cette interaction.
- (**PPTP (Point-to-Point Tunneling Protocol) :** Utilisé pour implémenter des réseaux privés virtuels (VPN), en établissant des tunnels qui nécessitent des sessions gérées pour assurer la connexion.)
- (**SCP (Session Control Protocol) :** Moins commun, il est utilisé pour contrôler la session dans certains réseaux.)

Ces protocoles gèrent les connexions continues ou les "sessions" entre les applications, assurant que la communication est correctement maintenue, synchrone et coordonnée.
***

## Layer 4 - Transport

![[Layer 4 - Transport.svg]]

La couche 4 du modèle OSI joue un rôle essentiel dans la transmission des données sur un réseau et peut être un peu difficile à comprendre. Lorsque des données sont envoyées entre des appareils, elles suivent l'un des deux protocoles différents qui sont déterminés en fonction de plusieurs facteurs :

- TCP
- UDP

***
### TCP

Commençons par le TCP (<mark style="background: #FF5582A6;">Transmission Control Protocol</mark>). Comme son nom l'indique, ce protocole est conçu dans un souci de fiabilité et de garantie. Ce protocole réserve une connexion constante entre les deux appareils pendant le temps nécessaire à l'envoi et à la réception des données.

De plus, le TCP intègre le contrôle des erreurs dans sa conception. C'est grâce au contrôle des erreurs que le TCP peut garantir que les données envoyées à partir des petits morceaux de la couche session (couche 5) ont été reçues et réassemblées dans le même ordre.

|                                                                                                            |                                                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Avantages du TCP**                                                                                       | **Inconvénients du TCP**                                                                                                                                     |
| Garantit l'exactitude des données.                                                                         | Nécessite une connexion fiable entre les deux appareils. Si un petit morceau de données n'est pas reçu, tout le morceau de données ne peut pas être utilisé. |
| Capable de synchroniser deux appareils afin d'éviter qu'ils ne soient inondés l'un par l'autre de données. | Une connexion lente peut engorger un autre appareil, car la connexion sera réservée sur l'ordinateur récepteur pendant toute la durée de la connexion.       |
| Exécute beaucoup plus de processus pour assurer la fiabilité.                                              | Le TCP est nettement plus lent que l'UDP parce que les appareils qui utilisent ce protocole ont plus de travail à effectuer.                                 |

![[TCP - Image.svg]]
***
### UDP

Passons maintenant au protocole UDP (<mark style="background: #FF5582A6;">User Datagram Protocol</mark>). Ce protocole est loin d'être aussi avancé que son frère, le protocole TCP. Il ne dispose pas des nombreuses fonctionnalités offertes par le protocole TCP, telles que le contrôle des erreurs et la fiabilité. En fait, toutes les données envoyées via UDP sont envoyées à l'ordinateur, qu'elles y parviennent ou non. Il n'y a pas de synchronisation entre les deux appareils ni de garantie ; il suffit d'espérer et de croiser les doigts.

|                                                                                                                                         |                                                                                                          |
| --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Avantages de l'UDP**                                                                                                                  | **Inconvénients de l'UDP**                                                                               |
| L'UDP est beaucoup plus rapide que le TCP.                                                                                              | UDP ne se préoccupe pas de savoir si les données sont reçues.                                            |
| UDP laisse à la couche application (logiciel utilisateur) le soin de décider s'il y a lieu de contrôler la vitesse d'envoi des paquets. | En ce sens, il est très flexible pour les développeurs de logiciels.                                     |
| UDP ne réserve pas une connexion continue sur un appareil comme le fait TCP.                                                            | Cela signifie que des connexions instables se traduisent par une mauvaise expérience pour l'utilisateur. |

![[UDP - Image.svg]]
***
## Layer 3 - Network

![[Layer 3 - Network.svg]]

La troisième couche du modèle OSI (couche réseau) est celle où s'opère la magie du routage et du réassemblage des données (de ces petits morceaux au plus gros). Tout d'abord, le routage détermine simplement le chemin le plus optimal pour l'envoi de ces morceaux de données.

Bien que certains protocoles de cette couche déterminent exactement le chemin "optimal" que les données doivent emprunter pour atteindre un appareil, leur existence n'est connue qu'à ce stade du module de mise en réseau. En bref, ces protocoles comprennent l'OSPF (<mark style="background: #FF5582A6;">Open Shortest Path First</mark>) et le RIP (<mark style="background: #FF5582A6;">Routing Information Protocol</mark>). Les facteurs qui déterminent l'itinéraire emprunté sont les suivants :

- Quel est le chemin le plus court ? C'est-à-dire, qu'il comporte le moins d'appareils que le paquet doit traverser.
- Quel est le chemin le plus fiable ? Des paquets ont-ils déjà été perdus sur ce chemin ?
- Quel chemin dispose de la connexion physique la plus rapide ? Par exemple, l'un des chemins utilise-t-il une connexion en cuivre (plus lente) ou une fibre (beaucoup plus rapide) ?

À cette couche, tout est traité par le biais d'adresses IP telles que 192.168.1.100. Les appareils tels que les routeurs capables de délivrer des paquets à l'aide d'adresses IP sont connus sous le nom d'appareils de couche 3, car ils sont capables de travailler à la troisième couche du modèle OSI.

![[Layer 3 - image_2.svg]]

Protocoles:

- **OSPF (Open Shortest Path First)**
- **RIP (Routing Information Protocol)**
- **IP (Internet Protocol)**
- **ICMP (Internet Control Message Protocol)**
***
## Layer 2 - Data link

![[Layer 2 - image.svg]]
La couche **Data link** se concentre sur l'adressage physique de la transmission. Elle reçoit un paquet de la couche réseau (y compris l'adresse IP de l'ordinateur distant) et y ajoute l'adresse physique MAC (<mark style="background: #FF5582A6;">Media Access Control</mark>) du point de réception. Chaque ordinateur connecté au réseau est équipé d'une carte d'interface réseau (<mark style="background: #FF5582A6;">NIC ou **N**etwork **I**nterface **C**ard</mark>) qui possède une adresse MAC unique pour l'identifier.

Les adresses MAC sont définies par le fabricant et littéralement gravées dans la carte ; elles ne peuvent pas être modifiées - bien qu'elles puissent être usurpées (Spoof). Lorsque des informations sont envoyées sur un réseau, c'est en fait l'adresse physique qui est utilisée pour identifier l'endroit exact où envoyer les informations.

En outre, la couche Data link a pour tâche de présenter les données dans un format adapté à la transmission.
***
## Layer 1 - Physical

![[Layer 1 - Image.svg]]
Cette couche est l'une des plus faciles à comprendre. En termes simples, elle fait référence aux composants physiques du matériel utilisé dans les réseaux et c'est la couche la plus basse que vous trouverez. Les appareils utilisent des signaux électriques pour transférer des données entre eux dans un système de numérotation binaire (1 et 0).
***
# Notes

![[Data Image.jpg]]