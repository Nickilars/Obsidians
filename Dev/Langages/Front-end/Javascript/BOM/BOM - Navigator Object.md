---
created: 08-août-2024 - 11:48
tags:
  - BOM
  - OOP
  - Javascript
---
# Navigator Object
## Présentation de l’objet Navigator
***
L’objet Navigator va nous donner des informations sur le navigateur de vos visiteurs en soi ainsi que sur les préférences enregistrées (langue, etc.). C’est également ce qu’on appelle le « user agent ».

Attention cependant ici aux informations récupérées : celles-ci proviennent de l’utilisateur et ne sont donc jamais totalement fiables.

De plus, vous devrez demander une autorisation à l’utilisateur avant de récupérer certaines de ces informations.

On va pouvoir récupérer un objet Navigator en utilisant la propriété navigator de Windo`.
***
## Les propriétés et méthodes de Navigator
***
On va pouvoir utiliser différentes propriétés définies dans d’autres objets à partir de l’objet Navigator. Ces propriétés vont nous donner des informations utiles sur le user agent de nos visiteurs.

Les propriétés les plus intéressantes vont être les suivantes :

- <mark style="background: #FF5582A6;">Language</mark> : retourne la langue définie dans le navigateur ;
- <mark style="background: #BBFABBA6;">Geolocation</mark> : retourne un objet `Geolocation` qui peut être utilisé pour définir la localisation de l’utilisateur ;
- <mark style="background: #ADCCFFA6;">CookieEnabled</mark> : détermine si les cookies sont autorisés ou non et retourne <mark style="background: #BBFABBA6;">true</mark> ou <mark style="background: #FF5582A6;">false</mark> ;

Notez par ailleurs que Navigator possède également des propriétés suivantes :

- AppName : retourne le nom du navigateur ;
- AppCodeName : retourne le nom de code du navigateur ;
- AppVersion : retourne la version du navigateur utilisée ;
- UserAgent : retourne l’en-tête du fichier user-agent envoyé par le navigateur.
***
## L’interface et l’objet Geolocation
***
L’interface `Geolocation` nous permet de géolocaliser (obtenir la position) d’un appareil (ordinateur, tablette ou smartphone).

On va pouvoir utiliser cette interface à travers un objet `Geolocation` qu’on va obtenir à partir de la propriété `geolocation` de l’objet `Navigator`.

L’interface `Geolocation` n’implémente et n’hérite d’aucune propriété. En revanche, elle met trois méthodes à notre disposition qui ne sont disponibles que dans des contextes sécurisés (contextes utilisant l’HTTPS) pour des raisons de sécurité :

- La méthode `getCurrentPosition()` permet d’obtenir la position actuelle de l’appareil en retournant un objet `Position` ;
- La méthode `watchPosition()` permet de définir une fonction de retour qui sera appelée automatiquement dès que la position de l’appareil change. Cette méthode retourne une valeur (un ID) qui va pouvoir être utilisé par la méthode `clearWatch()` pour supprimer la fonctoin de retour définie avec `watchPosition()` ;
- La méthode `clearWatch()` est utilisée pour supprimer la fonction de retour passée à `watchPosition()`.

La méthode `getCurrentPosition()` retourne un objet `Position`. L’interface `Position` ne dispose d’aucune méthode mais implémente deux propriétés :

- Une propriété `coords` qui retourne un objet `Coordinates` avec les cordonnées de position de l’appareil ;
- Une propriété `timestamp` qui représente le moment où la position de l’appareil a été récupérée.

L’interface `Coordinates` ne possède pas de méthodes mais implémente les propriétés suivantes :

- `latitude` qui représente la latitude de l’appareil ;
- `longitude` qui représente la longitude de l’appareil ;
- `altitude` qui représente l’altitude de l’appareil ;
- `accuracy` qui représente le degré de précision (exprimé en mètres) des valeurs renvoyées par les propriétés `latitude` et `longitude` ;
- `altitudeAccuracy` qui représente le degré de précision de la valeur renvoyée par la propriété `altitude` ;
- `heading` qui représente la direction dans laquelle l’appareil se déplace. La valeur renvoyée est une valeur en degrés exprimée par rapport au Nord ;
- `speed` qui représente la vitesse de déplacement de l’appareil ; vitesse exprimée en mètres par seconde.