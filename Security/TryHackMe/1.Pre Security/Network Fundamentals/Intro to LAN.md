---
created: 13-août-2024 - 13:55
tags:
  - Network
  - LAN
  - ARP
  - DHCP
  - Switch
  - Router
  - SubNetwork
  - MAC
  - IP
---

# Intro to LAN

Découvrez quelques-unes des technologies et des conceptions qui alimentent les réseaux privés.
***

## Introduction à la topologie des LAN
***

### Topologies des réseaux locaux (LAN - Local Area Network)


Au fil des ans, diverses conceptions de réseaux ont été expérimentées et mises en œuvre. Dans le domaine des réseaux, le terme "topologie" fait référence à la conception ou à l'aspect du réseau en question. Voici les avantages et les inconvénients de ces topologies.


![[LAN Star.png]]

#### Topologie en étoile

Le principe de base d'une topologie en étoile est que les appareils sont connectés individuellement par l'intermédiaire d'un dispositif central de mise en réseau, tel qu'un commutateur ou un concentrateur. Cette topologie est la plus répandue aujourd'hui en raison de sa fiabilité et de son évolutivité - malgré son coût.

Toute information envoyée à un appareil dans cette topologie est transmise via l'appareil central auquel il est connecté. Voici quelques-uns des avantages et des inconvénients de cette topologie :

- Comme elle nécessite davantage de câblage et l'achat d'équipements de réseau dédiés, elle est plus onéreuse que les autres topologies. Toutefois, malgré ce surcoût, cette topologie présente des avantages significatifs. Par exemple, cette topologie est beaucoup plus évolutive par nature, ce qui signifie qu'il est très facile d'ajouter des dispositifs supplémentaires à mesure que la demande pour le réseau augmente.
- Malheureusement, plus le réseau évolue, plus il faut de maintenance pour le maintenir en état de marche. Cette dépendance accrue à l'égard de la maintenance peut également rendre la résolution des problèmes beaucoup plus difficile. En outre, la topologie en étoile est toujours sujette à des défaillances, même si celles-ci sont réduites. Par exemple, si le matériel centralisé qui connecte les appareils tombe en panne, ces appareils ne seront plus en mesure d'envoyer ou de recevoir des données. Heureusement, ces dispositifs matériels centralisés sont souvent robustes.
***

![[LAN Bus.png]]

#### Topologie en bus

Ce type de connexion repose sur une connexion unique, appelée câble BackBone (Dorsal). Ce type de topologie est similaire à la feuille d'un arbre dans le sens où les appareils (feuilles) partent de l'endroit où se trouvent les branches de ce câble. 

Étant donné que toutes les données destinées à chaque appareil voyagent le long du même câble, celui-ci est très rapidement susceptible de devenir lent et engorgé si les appareils de la topologie demandent simultanément des données. Ce goulot d'étranglement entraîne également des difficultés de dépannage, car il devient rapidement difficile d'identifier le périphérique qui rencontre des problèmes, les données empruntant toutes le même chemin.

Cela dit, les topologies en bus sont l'une des topologies les plus faciles et les plus rentables à mettre en place en raison de leurs coûts, tels que le câblage ou l'équipement de réseau dédié utilisé pour connecter ces périphériques.

Enfin, un autre inconvénient de la topologie en bus est qu'il y a peu de redondance en place en cas de défaillance. Cet inconvénient est dû au fait qu'il y a un seul point de défaillance le long du câble de base. En cas de rupture de ce câble, les appareils ne peuvent plus recevoir ou transmettre de données sur le bus.
***

![[Lan Ring.png]]

#### Topologie en anneau

La topologie en anneau (également connue sous le nom de token topology) présente quelques similitudes. Les appareils tels que les ordinateurs sont connectés directement les uns aux autres pour former une boucle, ce qui signifie qu'il y a peu de câblage nécessaire et moins de dépendance à l'égard d'un matériel dédié comme dans une topologie en étoile.

Une topologie en anneau fonctionne en envoyant des données à travers la boucle jusqu'à ce qu'elles atteignent l'appareil destinataire, en utilisant d'autres appareils le long de la boucle pour acheminer les données. Il est intéressant de noter que, dans cette topologie, un appareil n'envoie les données reçues d'un autre appareil que s'il n'en a pas à envoyer lui-même. Si l'appareil a des données à envoyer, il enverra d'abord ses propres données avant d'envoyer celles d'un autre appareil. 

Comme les données ne circulent que dans un seul sens dans cette topologie, il est assez facile de résoudre les problèmes qui se posent.

Toutefois, il s'agit d'une arme à double tranchant, car ce n'est pas un moyen efficace de faire circuler les données sur un réseau, puisqu'elles peuvent devoir passer par de nombreux dispositifs avant d'atteindre le dispositif prévu.

Enfin, les topologies en anneau sont moins sujettes aux goulets d'étranglement, comme dans une topologie en bus, car de grandes quantités de trafic ne circulent pas sur le réseau à un moment donné. La conception de cette topologie signifie toutefois qu'une défaillance telle qu'un câble coupé ou un appareil cassé entraînera la rupture de l'ensemble du réseau.
***

### Switch

Les commutateurs  ou "Switch"sont des dispositifs dédiés au sein d'un réseau, conçus pour regrouper plusieurs autres dispositifs tels que des ordinateurs, des imprimantes ou tout autre dispositif capable de fonctionner en réseau via Ethernet. Ces différents appareils se branchent sur le port d'un switch. Les switch se trouvent généralement dans les grands réseaux tels que les entreprises, les écoles ou les réseaux de taille similaire, où il y a de nombreux appareils à connecter au réseau. Les switch peuvent connecter un grand nombre d'appareils grâce à des ports de 4, 8, 16, 24, 32 et 64 sur lesquels les appareils peuvent se brancher.

Les switch sont beaucoup plus efficaces que leurs homologues moins performants (Hubs/repeters). Les switch gardent la trace de l'appareil connecté à chaque port. Ainsi, lorsqu'ils reçoivent un paquet, au lieu de répéter ce paquet sur chaque port comme le ferait un hub, ils l'envoient simplement à la cible prévue, ce qui réduit le trafic sur le réseau.

![[LAN Switch.png]]
***

### Router

Le rôle d'un routeur est de connecter des réseaux et de transmettre des données entre eux. Pour ce faire, il utilise le routage (d'où le nom de routeur !). 

Le routage est l'appellation donnée au processus de circulation des données sur les réseaux, qui consiste à créer un chemin entre les réseaux afin que les données puissent être acheminées avec succès.

Le routage consiste à créer un chemin entre les réseaux afin que ces données puissent être acheminées avec succès. Le routage est utile lorsque les appareils sont connectés par de nombreux chemins, comme dans l'exemple du diagramme ci-dessous.

![[LAN Router.png]]
***

## Introduction au sous-réseau (Subnetting)


Comme nous l'avons vu tout au long de ce module, les réseaux peuvent prendre toutes les formes et toutes les tailles, de la plus petite à la plus grande. <mark style="background: #FFB86CA6;">Le sous-réseau est le terme utilisé pour diviser un réseau en réseaux plus petits et miniatures à l'intérieur de celui-ci</mark>. C'est comme si vous découpiez un gâteau pour vos amis. Il n'y a qu'une certaine quantité de gâteau à distribuer, mais tout le monde en veut une part. Le sous-réseau consiste à décider qui a droit à quelle part et à réserver une part de ce gâteau métaphorique.

Prenons l'exemple d'une entreprise ; vous aurez différents départements tels que :

- Comptabilité
- Finance 
- Ressources humaines

![[Subnetting.png]]

Si, dans la vie réelle, vous savez où envoyer les informations au bon service, les réseaux ont eux aussi besoin de le savoir. Les administrateurs réseau utilisent le sous-réseau pour catégoriser et assigner des parties spécifiques d'un réseau en conséquence.

Le sous-réseau est réalisé en divisant le nombre d'hôtes qui peuvent tenir dans le réseau, représenté par un nombre appelé masque de sous-réseau.

![[IP Adress.png]]

Les sous-réseaux utilisent les adresses IP de trois manières différentes :

- <mark style="background: #FF5582A6;">Identifier l'adresse réseau</mark>
- <mark style="background: #FFB86CA6;">Identifier l'adresse hôte</mark>
- <mark style="background: #FFF3A3A6;">Identifier la passerelle par défaut</mark>

Divisons ces trois éléments pour comprendre leurs objectifs dans le tableau ci-dessous :

|                 |                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                                              |               |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| **Type**        | **Purpose**                                                                                                                                                | **Explanation**                                                                                                                                                                                                                                                                                                                              | **Example**   |
| Network Address | Cette adresse identifie le début du réseau réel et est utilisée pour identifier l'existence d'un réseau.                                                   | Par exemple, un appareil ayant l'adresse IP 192.168.1.100 sera sur le réseau identifié par 192.168.1.0.                                                                                                                                                                                                                                      | 192.168.1.0   |
| Host Address    | Une adresse IP est utilisée ici pour identifier un appareil sur le sous-réseau                                                                             | Par exemple, un appareil aura l'adresse réseau 192.168.1.1.                                                                                                                                                                                                                                                                                  | 192.168.1.100 |
| Default Gateway | L'adresse de la passerelle par défaut est une adresse spéciale attribuée à un périphérique du réseau capable d'envoyer des informations à un autre réseau. | Toutes les données qui doivent être envoyées à un appareil qui n'est pas sur le même réseau (c'est-à-dire qui n'est pas sur 192.168.1.0) seront envoyées à cet appareil. Ces appareils peuvent utiliser n'importe quelle adresse d'hôte, mais ils utilisent généralement la première ou la dernière adresse d'hôte d'un réseau (.1 ou .254). | 192.168.1.254 |

Dans les petits réseaux, comme à la maison, vous serez sur un seul sous-réseau car il est peu probable que vous ayez besoin de plus de 254 appareils connectés en même temps.

Cependant, dans les entreprises et les bureaux, il y a beaucoup plus d'appareils (PC, imprimantes, caméras et capteurs), et c'est là que le sous-réseau prend place.

Le sous-réseau offre une série d'avantages, notamment :

- <mark style="background: #FF5582A6;">Efficacité</mark>
- <mark style="background: #BBFABBA6;">Sécurité</mark>
- <mark style="background: #ADCCFFA6;">Contrôle total</mark>

Nous verrons plus tard comment le sous-réseau offre ces avantages, mais pour l'instant, tout ce qu'il faut comprendre, c'est l'élément de sécurité qu'il comporte. Prenons l'exemple d'un café typique dans la rue. Ce café aura deux réseaux :

1. Un pour les employés, les caisses enregistreuses et les autres appareils de l'établissement
2. Un autre pour le grand public, qui l'utilisera comme hotspot.

Le sous-réseau vous permet de séparer ces deux cas d'utilisation l'un de l'autre, tout en bénéficiant d'une connexion à des réseaux plus vastes tels que l'internet.
***

## Protocole ARP

Les appareils peuvent avoir deux identifiants : Une adresse MAC et une adresse IP, l'ARP (Adress Resolution Protocol) est la technologie qui permet aux appareils de s'identifier sur un réseau.

Le protocole ARP permet simplement à un appareil d'associer son adresse MAC à une adresse IP sur le réseau. Chaque appareil d'un réseau tient un registre des adresses MAC associées à d'autres appareils.

Lorsqu'un appareil souhaite communiquer avec un autre, il envoie une diffusion à l'ensemble du réseau à la recherche de l'appareil en question. Les appareils peuvent utiliser le protocole ARP pour trouver l'adresse MAC (et donc l'identifiant physique) d'un appareil pour la communication.
***

### Comment l'ARP fonctionne ?

Chaque appareil au sein d'un réseau dispose d'un registre dans lequel il stocke des informations, appelé cache. Dans le contexte du protocole ARP, ce cache stocke les identifiants des autres appareils du réseau.

Afin de mettre en correspondance ces deux identifiants (adresse IP et adresse MAC), le protocole ARP envoie deux types de messages :

- Requête ARP
- Réponse ARP 

Lorsqu'une requête ARP est envoyée, un message est diffusé sur le réseau aux autres appareils demandant : "Quelle est l'adresse MAC qui possède cette adresse IP ?". Lorsque les autres appareils reçoivent ce message, ils ne répondent que s'ils possèdent cette adresse IP et envoient une réponse ARP avec son adresse MAC. L'appareil demandeur peut maintenant se souvenir de cette correspondance et la stocker dans son cache ARP pour une utilisation ultérieure. Ce processus est illustré dans le diagramme ci-dessous :

![[MAC & IP.png]]
***

## Le Protocol DHCP

Les adresses IP peuvent être attribuées soit manuellement, en les entrant physiquement dans un appareil, soit automatiquement et le plus souvent en utilisant un serveur DHCP (<mark style="background: #FF5582A6;">Dynamic Host Configuration Protocol</mark>).

Lorsqu'un appareil se connecte à un réseau, s'il n'a pas déjà reçu une adresse IP manuellement, il envoie une demande (DHCP Discover) pour voir s'il y a des serveurs DHCP sur le réseau. Le serveur DHCP répond alors en fournissant une adresse IP que l'appareil peut utiliser (DHCP Offer).

L'appareil envoie ensuite une réponse confirmant qu'il veut l'adresse IP offerte (DHCP Request) et, enfin, le serveur DHCP envoie une réponse confirmant que l'opération a été effectuée et que l'appareil peut commencer à utiliser l'adresse IP (DHCP ACK).

![[DCHP Protocol.png]]
***
