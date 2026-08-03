---
created: 13-août-2024 - 12:13
tags:
  - WWW
  - Internet
  - IP
  - Network
  - MAC
  - ICMP
  - IPv4
  - IPv6
---

# Qu'est ce qu'un réseau ?

Commencez à apprendre les principes fondamentaux des réseaux informatiques dans ce module interactif de taille réduite.
***
## Qu'est ce qu'un réseau ?

<mark style="background: #FF5582A6;">Les réseaux sont simplement des choses reliées entre elles</mark>.

Par exemple, votre cercle d'amis : vous êtes tous liés par des intérêts, des passe-temps, des compétences et autres similaires. On trouve des réseaux dans tous les domaines de la vie :

- le système de transport public d'une ville
- les infrastructures telles que le réseau électrique national pour l'électricité
- la rencontre et la salutation de vos voisins
- les systèmes postaux pour l'envoi de lettres et de colis

Mais plus spécifiquement, en informatique, la mise en réseau est la même idée, juste dispersée dans des dispositifs technologiques. Prenons l'exemple de votre téléphone : si vous l'avez, c'est pour accéder à des choses. Nous verrons comment ces appareils communiquent entre eux et les règles qui en découlent.

En informatique, un réseau peut être constitué de deux appareils ou de milliards d'appareils. Ces appareils vont de votre ordinateur portable et de votre téléphone aux caméras de sécurité, en passant par les feux de signalisation et même l'agriculture !

Les réseaux font partie intégrante de notre vie quotidienne. Qu'il s'agisse de recueillir des données météorologiques, de fournir de l'électricité aux foyers ou même de déterminer qui a la priorité sur une route.

Parce que les réseaux font partie intégrante de la vie moderne, la mise en réseau est un concept essentiel à comprendre en matière de cybersécurité.

Les réseaux se présentent sous toutes les formes et toutes les tailles.
***
##  Qu'est ce que l'internet ?

<mark style="background: #FF5582A6;">L'internet est un réseau géant qui se compose d'un très grand nombre de petits réseaux en son sein.</mark>

La première itération de l'internet a été réalisée dans le cadre du projet ARPANET à la fin des années 1960. Ce projet, financé par le ministère de la défense des États-Unis, a été le premier réseau documenté en action. Toutefois, ce n'est qu'en 1989 que <mark style="background: #BBFABBA6;">Tim Berners-Lee</mark> a inventé l'internet tel que nous le connaissons en créant le World Wide Web (WWW). Ce n'est qu'à partir de ce moment que l'internet a commencé à être utilisé comme un référentiel pour le stockage et le partage d'informations, comme c'est le cas aujourd'hui.

Comme indiqué précédemment, l'internet est constitué d'un grand nombre de petits réseaux reliés entre eux.
Ces petits réseaux sont appelés réseaux privés, tandis que les réseaux reliant ces petits réseaux sont appelés réseaux publics -- ou Internet !

![[internet2.png]]

Pour résumer, un réseau peut être de deux types :

- un réseau privé
- un réseau public

Les appareils utiliseront un ensemble d'étiquettes pour s'identifier sur un réseau.
***
## Identification des périphériques sur un réseau

Pour communiquer et maintenir l'ordre, les appareils doivent être à la fois identifiés et identifiables sur un réseau. À quoi cela sert-il si vous ne savez pas à qui vous parlez à la fin de la journée ?

Les appareils d'un réseau sont très semblables aux humains en ce sens que nous disposons de deux moyens d'identification :

- notre nom
- nos empreintes digitales

Nous pouvons changer de nom par acte notarié, mais nous ne pouvons pas changer d'empreintes digitales. Chaque être humain a ses propres empreintes digitales, ce qui signifie que même s'il change de nom, il conserve une identité. Les appareils ont la même chose : deux moyens d'identification, dont l'un est perméable. Ces moyens sont les suivants :

- une adresse IP
- une adresse MAC (Media Access Control) - comparable à un numéro de série.
***
### Adresse IP

Une adresse IP (Internet Protocol) permet d'identifier un hôte sur un réseau pendant un certain temps, cette adresse IP pouvant ensuite être associée à un autre appareil sans que l'adresse IP ne change.

![[IP Adress.png]]

<mark style="background: #FF5582A6;">Une adresse IP est un ensemble de nombres divisés en quatre octets.</mark>

La valeur de chaque octet se résume à l'adresse IP de l'appareil sur le réseau. Ce nombre est calculé grâce à une technique connue sous le nom d'adressage IP et de sous-réseau.

Les adresses IP peuvent changer d'un appareil à l'autre, mais qu'elles ne peuvent pas être actives simultanément plus d'une fois au sein d'un même réseau. Les adresses IP suivent un ensemble de normes connues sous le nom de protocoles. Ces protocoles constituent l'épine dorsale des réseaux et obligent de nombreux appareils à communiquer dans la même langue, ce que nous aborderons une autre fois. 

Il convient toutefois de rappeler que les appareils peuvent se trouver aussi bien sur un réseau privé que sur un réseau public. L'adresse publique sert à identifier l'appareil sur l'internet, tandis que l'adresse privée sert à identifier l'appareil parmi d'autres appareils.

Le <mark style="background: #FFB86CA6;">système d'adressage du protocole internet</mark> actuel, appelée <mark style="background: #FFF3A3A6;">IPv4</mark>, utilise un système de numérotation de 2^32 adresses IP (4,29 milliards) .

L'<mark style="background: #FF5582A6;">IPv6</mark> est une nouvelle itération du système d'adressage du protocole internet qui prend en charge jusqu'à 2^128 adresses IP (plus de 340 billions), et elle est plus efficace que l'IPv4 grâce à de nouvelles méthodologies.
***
###  Adresse MAC

Les appareils d'un réseau disposent tous d'une interface réseau physique, qui est une carte à microprocesseur située sur la carte mère de l'appareil. Cette interface réseau se voit attribuer une adresse unique à l'usine où elle a été construite, appelée adresse MAC (Media Access Control). <mark style="background: #FFB86CA6;">L'adresse MAC est un nombre hexadécimal de douze caractères (un système de numérotation en base seize utilisé en informatique pour représenter les nombres) divisé en deux et séparé par deux points</mark>. Ces deux points sont considérés comme des séparateurs.

Par exemple, a4:c3:f0:85:ac:2d. Les six premiers caractères représentent la société qui a fabriqué l'interface réseau, et les six derniers sont un numéro unique.
***
Cependant, il est intéressant de noter que les adresses MAC peuvent être falsifiées ou "usurpées" dans le cadre d'un processus connu sous le nom de spoofing. Ce spoofing se produit lorsqu'un appareil en réseau prétend s'identifier comme un autre à l'aide de son adresse MAC. Lorsque cela se produit, cela peut souvent briser des conceptions de sécurité mal mises en œuvre qui supposent que les appareils qui parlent sur un réseau sont dignes de confiance.

Prenons le scénario suivant : 

- Un pare-feu est configuré pour autoriser toute communication en provenance ou à destination de l'adresse MAC de l'administrateur. Si un appareil prétend ou "spoof" cette adresse MAC, le pare-feu pense alors qu'il reçoit des communications de l'administrateur alors que ce n'est pas le cas. Les lieux tels que les cafés et les hôtels utilisent souvent le contrôle de l'adresse MAC lors de l'utilisation de leur Wi-Fi "invité" ou "public". Cette configuration pourrait offrir de meilleurs services, c'est-à-dire une connexion plus rapide pour un certain prix si vous êtes prêt à payer la redevance par appareil.
***
## Ping (ICMP)

Ping est l'un des outils de réseau les plus fondamentaux dont nous disposons. Il utilise les paquets ICMP (Internet Control Message Protocol) pour déterminer les performances d'une connexion entre des appareils, par exemple si la connexion existe ou si elle est fiable.

Le temps que mettent les paquets ICMP à voyager entre des appareils est mesuré par ping. Cette mesure est effectuée à l'aide d'un paquet d'écho ICMP, puis d'une réponse d'écho ICMP provenant de l'appareil cible.

Les pings peuvent être effectués contre des appareils sur un réseau, comme votre réseau domestique, ou contre des ressources telles que des sites web. Cet outil est facile à utiliser et s'installe sur des systèmes d'exploitation tels que Linux et Windows. La syntaxe pour effectuer un simple ping est ping adresse IP ou URL de site web. Voyons cela en action dans la capture d'écran ci-dessous.

