---
created: 27-août-2024 - 11:24
tags:
---

# Burp Suite: The Basics

Une introduction à l'utilisation de Burp Suite pour le pentesting d'applications web.
***
## What is Burp Suite

En substance, Burp Suite est un Framework basé sur Java conçu pour servir de solution complète pour effectuer des tests de pénétration des applications web. Il est devenu l'outil standard de l'industrie pour les évaluations pratiques de la sécurité des applications web et mobiles, y compris celles qui reposent sur des interfaces de programmation d'applications (API).

En termes simples, Burp Suite capture et permet de manipuler l'ensemble du trafic HTTP/HTTPS entre un navigateur et un serveur web. Cette capacité fondamentale constitue l'épine dorsale du framework. En interceptant les requêtes, les utilisateurs ont la possibilité de les acheminer vers divers composants du framework de Burp Suite, que nous explorerons dans les sections suivantes. La possibilité d'intercepter, de visualiser et de modifier les requêtes web avant qu'elles n'atteignent le serveur cible ou même de manipuler les réponses avant qu'elles ne soient reçues par notre navigateur fait de Burp Suite un outil inestimable pour les tests manuels d'applications web.
***
Burp Suite est disponible en différentes éditions. Pour nos besoins, nous nous concentrerons sur l'édition communautaire de Burp Suite, qui est accessible gratuitement pour une utilisation non commerciale dans les limites légales. Toutefois, il convient de noter que Burp Suite propose également les éditions Professional et Enterprise, qui offrent des fonctionnalités avancées et requièrent une licence :

1. **Burp Suite Professional** est une version sans restriction de Burp Suite Community. Elle comprend des fonctionnalités telles que :
	- Un scanner de vulnérabilité automatisé.
	- Un fuzzer/brute-forcer qui n'est pas limité en taux.
	- Sauvegarde des projets pour une utilisation future et la génération de rapports.
	- Une API intégrée pour permettre l'intégration avec d'autres outils.
	- Accès illimité à l'ajout de nouvelles extensions pour une plus grande fonctionnalité.
	- Accès au collaborateur Burp Suite (qui fournit un collecteur de requêtes unique, hébergé par l'entreprise elle-même ou fonctionnant sur un serveur appartenant à Portswigger).

En résumé, Burp Suite Professional est un outil très puissant, ce qui en fait un choix privilégié pour les professionnels du secteur.
***
2. **Burp Suite Enterprise**, contrairement aux éditions communautaire et professionnelle, est principalement utilisé pour l'analyse en continu. Il dispose d'un scanner automatisé qui recherche périodiquement les vulnérabilités des applications web, de la même manière que des outils tels que Nessus effectuent un balayage automatisé de l'infrastructure. Contrairement aux autres éditions, qui permettent des attaques manuelles à partir d'une machine locale, Burp Suite Enterprise réside sur un serveur et analyse en permanence les applications web cibles à la recherche de vulnérabilités potentielles.
![[Burp Suite Enterprise Image.png]]
***
## Features of Burp Community

Bien que Burp Suite Community offre un ensemble de fonctionnalités plus limité que l'édition professionnelle, elle fournit néanmoins une gamme impressionnante d'outils très utiles pour les tests d'applications web. Examinons quelques-unes de ses principales caractéristiques :

- **Proxy** : Le Burp Proxy est l'aspect le plus connu de la suite Burp. Il permet d'intercepter et de modifier les demandes et les réponses lors de l'interaction avec les applications web.
- **Répétiteur** : Une autre fonction bien connue. Repeater permet de capturer, de modifier et de renvoyer plusieurs fois la même requête. Cette fonctionnalité est particulièrement utile pour créer des payloads par essais et erreurs (par exemple, dans SQLi - Structured Query Language Injection) ou pour tester la fonctionnalité d'un point d'accès à la recherche de vulnérabilités.
- **Intruder** : Malgré les limitations de taux de Burp Suite Community, Intruder permet de pulvériser les points de terminaison avec des requêtes. Il est couramment utilisé pour les attaques par force brute ou le floutage des points de terminaison.
- **Décodeur** : Le décodeur offre un service précieux pour la transformation des données. Il peut décoder les informations capturées ou coder les charges utiles avant de les envoyer à la cible. Bien qu'il existe d'autres services à cet effet, l'utilisation du décodeur au sein de la suite Burp peut s'avérer très efficace.
- **Comparer** : Comme son nom l'indique, Comparer permet de comparer deux données au niveau du mot ou de l'octet. Bien qu'il ne s'agisse pas d'une exclusivité de Burp Suite, la possibilité d'envoyer des segments de données potentiellement importants directement à un outil de comparaison à l'aide d'un simple raccourci clavier accélère considérablement le processus.
- **Séquenceur** : Le séquenceur est généralement utilisé pour évaluer le caractère aléatoire des jetons, tels que les valeurs des cookies de session ou d'autres données censées être générées de manière aléatoire. Si l'algorithme utilisé pour générer ces valeurs n'est pas sûr, il peut ouvrir la voie à des attaques dévastatrices.

Au-delà des fonctionnalités intégrées, la base de code Java de Burp Suite facilite le développement d'extensions pour améliorer les fonctionnalités du cadre. Ces extensions peuvent être écrites en Java, en Python (à l'aide de l'interpréteur Java Jython) ou en Ruby (à l'aide de l'interpréteur Java JRuby). Le module Burp Suite Extender permet de charger rapidement et facilement des extensions dans le framework, tandis que la place de marché, connue sous le nom de BApp Store, permet de télécharger des modules tiers. Bien que certaines extensions nécessitent une licence professionnelle pour être intégrées, il existe encore un nombre considérable d'extensions disponibles pour Burp Community. Par exemple, le module Logger++ permet d'étendre la fonctionnalité de journalisation intégrée à Burp Suite.
***
## 