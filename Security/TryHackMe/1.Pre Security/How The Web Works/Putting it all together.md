---
created: 19-août-2024 - 11:05
tags:
---

# Putting it all together

Apprenez comment tous les composants individuels du web fonctionnent ensemble pour vous permettre d'accéder à vos sites web préférés.
***
## Mettre le tout ensemble

Les modules précédents vous ont appris qu'il se passe beaucoup de choses dans les coulisses lorsque vous demandez une page web dans votre navigateur.

En résumé, lorsque vous demandez un site web, votre ordinateur doit connaître l'<mark style="background: #FF5582A6;">adresse IP</mark> du serveur auquel il doit s'adresser ; pour cela, il utilise le <mark style="background: #FFB86CA6;">DNS</mark>. Votre ordinateur communique ensuite avec le <mark style="background: #FFF3A3A6;">serveur web</mark> à l'aide d'un ensemble spécial de commandes appelé <mark style="background: #BBFABBA6;">protocole HTTP</mark> ; le serveur web renvoie alors des fichiers <mark style="background: #ABF7F7A6;">HTML, JavaScript, CSS, des images</mark>, etc. que votre navigateur utilise ensuite pour formater et afficher correctement le site web.
***
## Les Autres Composants
***
### Load Balancers

Lorsque le trafic d'un site web commence à devenir très important ou qu'il s'agit d'une application nécessitant une haute disponibilité, un seul serveur web peut ne plus suffire. Les équilibreurs de charge (<mark style="background: #FF5582A6;">"Load Balancers"</mark>)offrent deux fonctions principales : ils garantissent que les sites web à fort trafic peuvent supporter la charge et ils assurent le basculement si un serveur ne répond plus.

Lorsque vous sollicitez un site web avec un équilibreur de charge, celui-ci reçoit d'abord votre demande, puis la transmet à l'un des multiples serveurs qui se trouvent derrière lui. L'équilibreur de charge utilise différents algorithmes pour l'aider à décider quel est le meilleur serveur pour traiter la demande. Parmi ces algorithmes, citons le <mark style="background: #BBFABBA6;">"round-robin"</mark>, qui envoie la demande à chaque serveur à tour de rôle, ou le <mark style="background: #FFF3A3A6;">"weighted"</mark>, qui vérifie le nombre de demandes qu'un serveur est en train de traiter et l'envoie au serveur le moins occupé.

Les équilibreurs de charge effectuent également des contrôles périodiques avec chaque serveur pour s'assurer qu'ils fonctionnent correctement ; c'est ce qu'on appelle un contrôle de santé (<mark style="background: #FF5582A6;">**health check**</mark>). Si un serveur ne répond pas correctement ou ne répond pas, l'équilibreur de charge cesse d'envoyer du trafic jusqu'à ce qu'il réponde à nouveau correctement.

![[Other components Image.svg]]

***
### CDN

Un CDN (<mark style="background: #FF5582A6;">Content Delivery Networks</mark>) peut être une excellente ressource pour réduire le trafic sur un site web très fréquenté. Il vous permet d'héberger des fichiers statiques de votre site web, tels que JavaScript, CSS, images, vidéos, et de les héberger sur des milliers de serveurs dans le monde entier. Lorsqu'un utilisateur demande l'un des fichiers hébergés, le CDN détermine où se trouve physiquement le serveur le plus proche et envoie la demande à cet endroit plutôt qu'à l'autre bout du monde.
***
### Databases

Les sites web ont souvent besoin d'un moyen de stocker des informations pour leurs utilisateurs. Les serveurs web peuvent communiquer avec des bases de données pour stocker et rappeler des données. Les bases de données peuvent aller d'un simple fichier texte à des grappes complexes de plusieurs serveurs, ce qui leur confère rapidité et résilience. Vous rencontrerez quelques bases de données courantes : MySQL, MSSQL, MongoDB, Postgres, et bien d'autres encore ; chacune possède ses propres caractéristiques.
***
### WAF

Un WAF (<mark style="background: #FF5582A6;">"Web Application Firewall"</mark>) se situe entre votre requête web et le serveur web ; son objectif principal est de protéger le serveur web contre le piratage ou les attaques par déni de service. Il analyse les requêtes web pour détecter les techniques d'attaque courantes et vérifier si la requête provient d'un véritable navigateur plutôt que d'un robot. Il vérifie également si un nombre excessif de requêtes web est envoyé en utilisant ce que l'on appelle la limitation de débit, qui n'autorise qu'un certain nombre de requêtes d'une IP par seconde. Si une demande est considérée comme une attaque potentielle, elle est abandonnée et n'est jamais envoyée au serveur web.

![[WAF Image.svg]]
***
## Fonctionnement des Serveurs Web

### Qu'est ce qu'un serveur web ?

Un serveur web est un logiciel qui écoute les connexions entrantes et utilise ensuite le protocole HTTP pour fournir du contenu web à ses clients. Les logiciels de serveur web les plus courants sont Apache, Nginx, IIS et NodeJS. Un serveur web délivre des fichiers à partir de ce que l'on appelle son répertoire racine, qui est défini dans les paramètres du logiciel. Par exemple, Nginx et Apache partagent le même emplacement par défaut de /var/www/html dans les systèmes d'exploitation Linux, et IIS utilise C:\inetpub\wwwroot pour les systèmes d'exploitation Windows. Ainsi, par exemple, si vous demandez le fichier http://www.example.com/picture.jpg, il enverra le fichier /var/www/html/picture.jpg depuis son disque dur local.
***
### Hôtes Virtuels

Les serveurs web peuvent héberger plusieurs sites web avec des noms de domaine différents ; pour ce faire, ils utilisent des hôtes virtuels. Le logiciel du serveur web vérifie le nom d'hôte demandé dans les en-têtes HTTP et le compare à ses hôtes virtuels (les hôtes virtuels ne sont que des fichiers de configuration textuels). S'il trouve une correspondance, le site web correct sera fourni. Si aucune correspondance n'est trouvée, le site web par défaut sera fourni à la place.

Les hôtes virtuels peuvent avoir leur répertoire racine mappé à différents endroits sur le disque dur. Par exemple, one.com est mappé sur /var/www/website_one, et two.com est mappé sur /var/www/website_two.

Il n'y a pas de limite au nombre de sites web différents que vous pouvez héberger sur un serveur web.
***
### Contenu Static VS Dynamique

Le contenu statique, comme son nom l'indique, est un contenu qui ne change jamais. Les exemples les plus courants sont les images, le javascript, le CSS, etc., mais il peut également s'agir de HTML qui ne change jamais. En outre, il s'agit de fichiers qui sont directement servis par le serveur web sans qu'aucune modification ne leur soit apportée.

Le contenu dynamique, quant à lui, est un contenu qui peut changer en fonction des demandes. Prenons l'exemple d'un blog. La page d'accueil du blog affiche les dernières entrées. Si un nouvel article est créé, la page d'accueil est alors mise à jour avec le dernier article, ou un deuxième exemple pourrait être une page de recherche sur un blog. En fonction du mot recherché, différents résultats seront affichés.

Ces modifications sont effectuées dans ce que l'on appelle le "backend", à l'aide de langages de programmation et de script. On parle de backend parce que tout ce qui est fait l'est dans les coulisses. Vous ne pouvez pas consulter la source HTML des sites web et voir ce qui se passe dans le backend, alors que le HTML est le résultat du traitement du backend. Tout ce que vous voyez dans votre navigateur s'appelle le Frontend.
***
### Language Backend & Scripting

Il n'y a pas beaucoup de limites à ce qu'un langage backend peut réaliser, et c'est ce qui rend un site web interactif pour l'utilisateur. Quelques exemples de ces langages (sans ordre particulier :p) sont PHP, Python, Ruby, NodeJS, Perl et bien d'autres. Ces langages peuvent interagir avec des bases de données, appeler des services externes, traiter des données provenant de l'utilisateur, et bien plus encore. Un exemple très basique de PHP serait que vous demandiez le site web http://example.com/index.php?name=adam

Si index.php était construit comme ceci :

```PHP
<html><body>Hello <?php echo $_GET["name"]; ?></body></html>
```

Il enverrait le message suivant au client :

```html
<html><body>Hello adam</body></html>
```

Vous remarquerez que le client ne voit aucun code PHP car il se trouve dans le backend. Cette interactivité pose de nombreux problèmes de sécurité pour les applications web qui n'ont pas été créées de manière sécurisée, comme vous l'apprendrez dans les modules suivants.