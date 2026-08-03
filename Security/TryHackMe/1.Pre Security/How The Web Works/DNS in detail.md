---
created: 15-août-2024 - 13:18
tags:
  - DNS
---

# DNS in detail

Apprenez comment fonctionne le DNS et comment il vous aide à accéder aux services internet.
***
## Qu'est ce que le DNS ?

Le DNS (<mark style="background: #FF5582A6;">Domain Name System</mark>) est un moyen simple de communiquer avec des appareils sur l'internet sans avoir à se souvenir de chiffres complexes.

Tout comme chaque maison possède une adresse unique pour l'envoi direct du courrier, chaque ordinateur sur l'internet possède sa propre adresse unique pour communiquer avec lui, appelée adresse IP. Une adresse IP se présente comme suit : 104.26.10.229, 4 séries de chiffres allant de 0 à 255 séparés par un point.

Lorsque vous souhaitez visiter un site web, il n'est pas vraiment pratique de se souvenir de cet ensemble compliqué de chiffres, et c'est là que le DNS peut vous aider. Ainsi, au lieu de vous souvenir de 104.26.10.229, vous pouvez vous souvenir du nom du site comme google.com ou encore netflix.com.
***
## Domain Hierarchy

![[DNS Image.png]]
***
### TLD (Top-Level Domain)

Un TLD est la partie la plus à droite d'un nom de domaine. Ainsi, par exemple, le TLD google.com est .com. Il existe deux types de TLD : les <mark style="background: #FFB86CA6;">gTLD (Generic Top Level)</mark> et les <mark style="background: #FFF3A3A6;">ccTLD (Country Code Top Level Domain)</mark>. Historiquement, un gTLD était censé indiquer à l'utilisateur la finalité du nom de domaine ; par exemple, un .com est destiné à des fins commerciales, un .org à une organisation, un .edu à l'éducation et un .gov à l'administration. Et un ccTLD était utilisé à des fins géographiques, par exemple, .ca pour les sites basés au Canada, .co.uk pour les sites basés au Royaume-Uni, etc. En raison de cette demande, on assiste à un afflux de nouveaux gTLD, tels que .online , .club , .website , .biz et bien d'autres encore. Pour une liste complète de plus de 2000 TLD.
***
### Second-Level Domain

Si l'on prend l'exemple de google.com, la partie .com est le TLD, et google est le domaine de second niveau. Lors de l'enregistrement d'un nom de domaine, le domaine de second niveau est limité à 63 caractères + le TLD et ne peut utiliser que les lettres a-z, 0-9 et les traits d'union (il ne peut pas commencer ou se terminer par des traits d'union ou avoir des traits d'union consécutifs).
***
### Subdomain

Un sous-domaine se trouve sur le côté gauche du domaine de deuxième niveau et est séparé par un point ; par exemple, dans le nom admin.google.com, la partie admin est le sous-domaine. Un nom de sous-domaine a les mêmes restrictions de création qu'un domaine de second niveau, étant limité à 63 caractères et ne pouvant utiliser que les lettres a-z, 0-9 et les traits d'union (ne peut commencer ou se terminer par des traits d'union ou avoir des traits d'union consécutifs). Vous pouvez utiliser plusieurs sous-domaines séparés par des points pour créer des noms plus longs, tels que jupiter.servers.google.com. Mais la longueur doit être limitée à 253 caractères ou moins. Il n'y a pas de limite au nombre de sous-domaines que vous pouvez créer pour votre nom de domaine.
***
## Record Types

Le DNS n'est cependant pas réservé aux sites web, et il existe de nombreux types d'enregistrements DNS. Nous allons passer en revue quelques-uns des plus courants que vous êtes susceptible de rencontrer.
***
### A Record

Ces enregistrements correspondent à des adresses IPv4, par exemple 104.26.10.229 
***
### AAAA Record 

Ces enregistrements correspondent à des adresses IPv6, par exemple 2606:4700:20::681a:be5
***
### CNAME Record

Ces enregistrements correspondent à un autre nom de domaine, par exemple la boutique en ligne de TryHackMe a pour sous-domaine store.tryhackme.com, qui renvoie un enregistrement CNAME shops.shopify.com. Une autre requête DNS serait alors adressée à shops.shopify.com pour déterminer l'adresse IP.
***
### MX Record

Ces enregistrements résolvent l'adresse des serveurs qui gèrent le courrier électronique pour le domaine que vous interrogez. Par exemple, la réponse d'un enregistrement MX pour tryhackme.com ressemblerait à alt1.aspmx.l.google.com. Ces enregistrements sont également accompagnés d'un indicateur de priorité. Il indique au client dans quel ordre essayer les serveurs, ce qui est parfait si le serveur principal tombe en panne et que le courrier électronique doit être envoyé à un serveur de secours.
***
### TXT Record

Les enregistrements TXT sont des champs de texte libre où n'importe quelle donnée textuelle peut être stockée. Les enregistrements TXT ont de multiples usages, mais les plus courants sont la liste des serveurs autorisés à envoyer des courriels au nom du domaine (ce qui peut aider à lutter contre le spam et les courriels usurpés). Ils peuvent également être utilisés pour vérifier la propriété du nom de domaine lors de l'inscription à des services tiers.
***
## Making a Request
***
### Que se passe-t-il quand vous faîtes une requête DNS ?

1. Lorsque vous demandez un nom de domaine, votre ordinateur vérifie d'abord son cache local pour voir si vous avez déjà consulté l'adresse récemment ; si ce n'est pas le cas, une demande est adressée à votre serveur DNS récursif.
2. <mark style="background: #FF5582A6;">Un serveur DNS récursif</mark> est généralement fourni par votre fournisseur d'accès, mais vous pouvez également choisir le vôtre. Ce serveur dispose également d'un cache local des noms de domaine récemment consultés. Si un résultat est trouvé localement, il est renvoyé à votre ordinateur et votre demande s'arrête là (ce qui est courant pour les services populaires et très demandés tels que Google, Facebook, Twitter). Si la demande ne peut être trouvée localement, un voyage commence pour trouver la réponse correcte, en commençant par les serveurs DNS racine de l'internet.
3. Les serveurs racine constituent l'épine dorsale DNS de l'internet ; leur tâche consiste à vous rediriger vers le bon serveur de domaine de premier niveau, en fonction de votre demande. Si, par exemple, vous demandez www.tryhackme.com, le serveur racine reconnaîtra le domaine de premier niveau .com et vous renverra vers le serveur de domaine de premier niveau qui traite les adresses .com.
4. Le serveur TLD (Top-Level Domain) contient des enregistrements indiquant où trouver le serveur faisant autorité pour répondre à la requête DNS. Le serveur faisant autorité est souvent également connu sous le nom de serveur de noms pour le domaine. Par exemple, le serveur de noms pour tryhackme.com est kip.ns.cloudflare.com et uma.ns.cloudflare.com. Vous trouverez souvent plusieurs serveurs de noms pour un nom de domaine afin de servir de sauvegarde au cas où l'un d'entre eux tomberait en panne.
5. Un serveur DNS faisant autorité est le serveur responsable du stockage des enregistrements DNS pour un nom de domaine particulier et où toutes les mises à jour des enregistrements DNS de votre nom de domaine sont effectuées. Selon le type d'enregistrement, l'enregistrement DNS est ensuite renvoyé au serveur DNS récursif, où une copie locale sera mise en cache pour les demandes futures, puis retransmise au client initial qui a fait la demande. Les enregistrements DNS sont tous assortis d'une valeur TTL (Time To Live). Cette valeur est un nombre représenté en secondes pendant lesquelles la réponse doit être sauvegardée localement jusqu'à ce que vous deviez la consulter à nouveau. La mise en cache permet d'éviter de devoir effectuer une requête DNS à chaque fois que l'on communique avec un serveur.
***