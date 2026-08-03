---
created: 08-août-2024 - 09:16
tags:
  - Javascript
  - API
  - BOM
---

# Browser Object Model
***
Le BOM est une sorte de « super API » elle-même composée de plusieurs API dont certaines sont elles mêmes composées de plusieurs API et etc.

A la base du BOM, nous avons l’interface Window qui représente une fenêtre de navigateur contenant une page ou un document.

<mark style="background: #FFF3A3A6;">L’objet Window implémente l’interface Window.</mark> Cet objet est supporté par tous les navigateurs et tous les objets globaux, variables globales et fonctions globales appartiennent automatiquement à cet objet (c’est-à-dire sont des enfants de cet objet).

Dans un navigateur utilisant des onglets, comme Firefox, chaque onglet contient son propre objet Window.

Cet objet Window est un objet dit « implicite » : nous n’aurons généralement pas besoin de le mentionner de manière explicite pour utiliser les méthodes (ou fonctions globales) et propriétés (ou variables globales) lui appartenant.
***
Les objets suivants appartiennent au BOM et sont tous des enfants de Window :

- L’objet <mark style="background: #FFB8EBA6;">Navigator</mark> qui représente l’état et l’identité du navigateur et qu’on va utiliser avec l’API `Geolocation` ;
- L’objet <mark style="background: #FF5582A6;">History</mark> qui permet de manipuler l’historique de navigation du navigateur
- L’objet <mark style="background: #FFB86CA6;">Location</mark> qui fournit des informations relatives à l’URL de la page courante ;
- L’objet <mark style="background: #FFF3A3A6;">Screen</mark> qui nous permet d’examiner les propriétés de l’écran qui affiche la fenêtre courante ;
- L’objet <mark style="background: #BBFABBA6;">Document</mark> et le DOM dans son ensemble que nous étudierons en détail dans la suite.