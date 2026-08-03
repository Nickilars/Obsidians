---
created: 19-août-2024 - 10:54
tags:
  - Website
---

# How Websites Work

Pour exploiter un site web, il faut d'abord savoir comment ils sont créés.
***
## Expositions des Données Sensibles

L'exposition de données sensibles se produit lorsqu'un site web ne protège pas correctement (ou ne supprime pas) les informations sensibles en clair destinées à l'utilisateur final ; ces informations se trouvent généralement dans le code source frontal d'un site.

Nous savons aujourd'hui que les sites web sont construits à l'aide de nombreux éléments HTML (balises), que nous pouvons tous voir simplement en "consultant la source de la page". Un développeur de site web peut avoir oublié de supprimer les identifiants de connexion, les liens cachés vers des parties privées du site web ou d'autres données sensibles affichées en HTML ou en JavaScript.

Les informations sensibles peuvent être exploitées pour renforcer l'accès d'un attaquant à différentes parties d'une application web. Par exemple, il pourrait y avoir des commentaires HTML avec des identifiants de connexion temporaires, et si vous regardiez le code source de la page et trouviez cela, vous pourriez utiliser ces identifiants pour vous connecter ailleurs dans l'application (ou pire, pour accéder à d'autres composants backend du site).

<mark style="background: #FF5582A6;">Lorsque vous évaluez les problèmes de sécurité d'une application web, l'une des premières choses à faire est d'examiner le code source de la page pour voir si vous pouvez trouver des identifiants de connexion exposés ou des liens cachés.</mark>
***
## HTML Injection

L'injection HTML est une vulnérabilité qui se produit lorsque des données utilisateur non filtrées sont affichées sur la page. Si un site web ne parvient pas à assainir les entrées de l'utilisateur (filtrer tout texte "malveillant" qu'un utilisateur saisit sur un site web) et que ces entrées sont utilisées sur la page, un pirate peut injecter du code HTML dans un site web vulnérable.

La vérification des entrées est très importante pour la sécurité d'un site web, car les informations saisies par un utilisateur sur un site web sont souvent utilisées dans d'autres fonctionnalités frontales et dorsales. Une vulnérabilité que vous explorerez dans un autre laboratoire est l'injection de base de données, où vous pouvez manipuler une requête de consultation de base de données pour vous connecter en tant qu'un autre utilisateur en contrôlant l'entrée qui est directement utilisée dans la requête - mais pour l'instant, concentrons-nous sur l'injection HTML (qui est côté client).

Lorsqu'un utilisateur a le contrôle de l'affichage de ses données, il peut soumettre du code HTML (ou JavaScript) et le navigateur l'utilisera sur la page, ce qui permet à l'utilisateur de contrôler l'apparence et la fonctionnalité de la page.

![[HTML Injection Image.svg]]
L'image ci-dessus montre comment un formulaire transmet du texte à la page. Tout ce que l'utilisateur saisit dans le champ "Quel est votre nom" est transmis à une fonction JavaScript et transmis à la page, ce qui signifie que si l'utilisateur ajoute son propre HTML ou JavaScript dans le champ, il est utilisé dans la fonction sayHi et ajouté à la page - cela signifie que vous pouvez ajouter votre propre HTML (comme une balise <h1>) et que votre entrée sera transmise sous forme de HTML pur.

La règle générale est de ne jamais faire confiance aux données saisies par l'utilisateur. Pour éviter les entrées malveillantes, le développeur du site web doit assainir tout ce que l'utilisateur saisit avant de l'utiliser dans la fonction JavaScript ; dans ce cas, le développeur peut supprimer toutes les balises HTML.