---
created: 15-août-2024 - 16:12
tags:
  - HTTP/HTTPS
---

# HTTP en Details

Découvrez comment demander un contenu à un serveur web à l'aide du protocole HTTP.
***
## What is HTTP(S) ?
***
### HTTP (HyperText Transfer Protocol)

Le protocole HTTP est utilisé chaque fois que vous consultez un site web. Il a été développé par Tim Berners-Lee et son équipe entre 1989 et 1991. <mark style="background: #FF5582A6;">HTTP est l'ensemble des règles utilisées pour communiquer avec les serveurs web afin de transmettre les données des pages web, qu'il s'agisse de HTML, d'images, de vidéos, etc.</mark>
***
### HTTPS (HyperText Transfer Protocol Secure)

HTTPS est la version sécurisée de HTTP. Les données HTTPS sont cryptées, ce qui empêche non seulement les gens de voir les données que vous recevez et envoyez, mais vous donne également l'assurance que vous parlez au bon serveur web et non à quelque chose qui se fait passer pour lui.
***
## Requests & Responses

Lorsque vous accédez à un site web, votre navigateur doit adresser des requêtes à un serveur web pour obtenir des ressources telles que du HTML ou des images, et télécharger les réponses. Avant cela, vous devez indiquer au navigateur comment et où accéder à ces ressources, et c'est là que les URL sont utiles.
***
### Qu'est ce qu'une URL ?

Si vous avez utilisé internet, vous avez déjà utilisé une URL. Une URL est principalement une instruction sur la manière d'accéder à une ressource sur l'internet. L'image ci-dessous montre à quoi ressemble un URL avec toutes ses caractéristiques (il n'utilise pas toutes les caractéristiques dans chaque requête).

![[HTTP_Request Image.png]]
**Sheme**: Renseigne sur quel protocole est utilisé pour acceder à la resource (HTTP/HTTPS, FTP)

**User**: Certain service nécessitent une authentification pout se connecter, vous pouvez insérer un nom d'utilisateur et un mot de passe dans l'URL pour vous connecter.

**Host**: Le nom de domaine ou l'adresse IP du serveur auquel vous voulez acceder.

**Port**: Le port auquel vous allez vous connecter, généralement 80 pour HTTP et 443 pour HTTPS, mais il peut être hébergé sur n'importe quel port entre 1 et 65535.

**Path**: Le nom du fichier ou l'adresse où se trouve la ressource à acceder.

**Query String**: Informations supplémentaires pouvant être envoyées au chemin d'accès demandé. Par exemple, /blog?id=1 indique au chemin d'accès des blogs que vous souhaitez recevoir l'article de blog portant l'identifiant 1.

**Fragment**: Il s'agit d'une référence à un endroit de la page demandée. Elle est généralement utilisée pour les pages à long contenu et peut être directement liée à une certaine partie de la page, de sorte que l'utilisateur puisse la voir dès qu'il accède à la page.
***
### Faire une requête

Il est possible d'adresser une requête à un serveur web avec une seule ligne "GET / HTTP/1.1"

![[Request Image.png]]
Mais pour une expérience web beaucoup plus riche, vous devrez également envoyer d'autres données. Ces autres données sont envoyées dans ce que l'on appelle les en-têtes, qui contiennent des informations supplémentaires à fournir au serveur web avec lequel vous communiquez, mais nous en parlerons plus en détail dans la tâche En-tête.
***
## Méthodes HTTP

**Get**: Requête servant à obtenir des informations du serveur.
**Post**: Requête servant à envoyer des informations au serveur pour créer un nouvel enregistrement.
**PUT**: Requête servant à  mettre à jour des informations.
**DELETE**: Requête servantà supprimer des informations/enregistrements d'un serveur web.
***
## HTTP Status Codes


|                                    |                                                                                                                                                                                                    |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **100-199 - Information Response** | Ces codes sont envoyés pour indiquer au client que la première partie de sa demande a été acceptée et qu'il doit continuer à envoyer le reste de sa demande. Ces codes ne sont plus très courants. |
| **200-299 - Success**              | Cette série de codes d'état est utilisée pour indiquer au client que sa demande a été acceptée.                                                                                                    |
| **300-399 - Redirection**          | Ils sont utilisés pour rediriger la demande du client vers une autre ressource. Il peut s'agir d'une autre page web ou d'un autre site web.                                                        |
| **400-499 - Client Errors**        | Utilisé pour informer le client qu'il y a eu une erreur dans sa demande.                                                                                                                           |
| **500-599 - Server Errors**        | Elle est réservée aux erreurs qui se produisent du côté du serveur et indique généralement un problème majeur avec le serveur qui traite la demande.                                               |
***
### Common HTTP Status Codes

|                                  |                                                                                                                                                                                                                          |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **200 - OK**                     | La demande a été traitée avec succès.                                                                                                                                                                                    |
| **201 - Created**                | Une ressource a été créée (par exemple un nouvel utilisateur ou un nouvel article de blog).                                                                                                                              |
| **301 - Moved Permanently**      | Cela redirige le navigateur du client vers une nouvelle page web ou indique aux moteurs de recherche que la page a été déplacée ailleurs et qu'il faut la rechercher à la place.                                         |
| **302 - Found**                  | Similaire à la redirection permanente ci-dessus, mais comme son nom l'indique, il ne s'agit que d'un changement temporaire et il peut être modifié à nouveau dans un avenir proche.                                      |
| **400 - Bad Request**            | Cela indique au navigateur que quelque chose n'est pas correct ou manque dans sa demande. Il peut parfois être utilisé si la ressource du serveur web demandée attend un certain paramètre que le client n'a pas envoyé. |
| **401 - Not Authorised**         | Vous n'êtes pas autorisé à consulter cette ressource tant que vous n'avez pas obtenu l'autorisation de l'application web, le plus souvent au moyen d'un nom d'utilisateur et d'un mot de passe.                          |
| **403 - Forbidden**              | Vous n'êtes pas autorisé à consulter cette ressource, que vous soyez connecté ou non.                                                                                                                                    |
| **405 - Method Not Allowed**     | La ressource n'autorise pas cette méthode de requête, par exemple, vous envoyez une requête GET à la ressource /create-account alors qu'elle attendait plutôt une requête POST.                                          |
| **404 - Page Not Found**         | La page/ressource demandée n'existe pas.                                                                                                                                                                                 |
| **500 - Internal Service Error** | Le serveur a rencontré une erreur dans votre requête qu'il ne sait pas comment traiter correctement.                                                                                                                     |
| **503 - Service Unavailable**    | Ce serveur ne peut pas traiter votre demande car il est soit surchargé, soit en panne pour maintenance.                                                                                                                  |
***
## Headers

Les en-têtes sont des données supplémentaires que vous pouvez envoyer au serveur web lors de vos requêtes. 

Bien qu'aucun en-tête ne soit strictement nécessaire lors d'une requête HTTP, il vous sera difficile d'afficher correctement un site web.

### Commun Request Headers

Il s'agit d'en-têtes envoyés par le client (généralement votre navigateur) au serveur.

**Host** : Certains serveurs web hébergent plusieurs sites web. En fournissant les en-têtes host, vous pouvez donc indiquer au serveur le site web dont vous avez besoin, sinon vous ne recevrez que le site web par défaut du serveur. 

**User-Agent** : Il s'agit du logiciel de votre navigateur et de son numéro de version. En indiquant au serveur web votre logiciel de navigation, vous l'aidez à formater le site web correctement pour votre navigateur, et certains éléments HTML, JavaScript et CSS ne sont disponibles que dans certains navigateurs. 

**Content-Length** : Lors de l'envoi de données à un serveur web, par exemple dans un formulaire, la longueur du contenu indique au serveur web la quantité de données attendues dans la requête web. Le serveur peut ainsi s'assurer qu'il ne manque aucune donnée.

**Accept-Encoding** : Indique au serveur web quels types de méthodes de compression le navigateur prend en charge afin de réduire la taille des données à transmettre sur l'internet.

**Cookie** : Données envoyées au serveur pour l'aider à se souvenir de vos informations (voir la tâche sur les cookies pour plus d'informations).
***
### Commun Responses Headers

Il s'agit des en-têtes qui sont renvoyés au client par le serveur après une requête.

**Set-Cookie** : Informations à stocker qui sont renvoyées au serveur web à chaque demande (voir la tâche cookies pour plus d'informations).

**Cache-Control** : Durée de stockage du contenu de la réponse dans le cache du navigateur avant qu'il ne la demande à nouveau.

**Content-Type** : Il indique au client le type de données renvoyées, c'est-à-dire HTML, CSS, JavaScript, images, PDF, vidéo, etc. Grâce à l'en-tête content-type, le navigateur sait comment traiter les données.

**Content-Encoding** : La méthode utilisée pour compresser les données afin de les rendre plus petites lorsqu'elles sont envoyées sur l'internet.
***
## Cookies

Vous avez probablement déjà entendu parler des cookies, qui sont de petits éléments de données stockés sur votre ordinateur. Les cookies sont enregistrés lorsque vous recevez un en-tête "Set-Cookie" d'un serveur web. Ensuite, à chaque nouvelle requête, vous renvoyez les données du cookie au serveur web. Le protocole HTTP étant sans état (il ne garde pas trace des requêtes précédentes), les cookies peuvent être utilisés pour rappeler au serveur web qui vous êtes, certains paramètres personnels du site web ou si vous avez déjà visité le site web. Examinons un exemple de requête HTTP :

![[Cookies image.png]]
Les cookies peuvent être utilisés à de nombreuses fins, mais ils servent le plus souvent à l'authentification des sites web. La valeur du cookie n'est généralement pas une chaîne en texte clair dans laquelle le mot de passe est visible, mais un jeton (code secret unique difficile à deviner par l'homme).

