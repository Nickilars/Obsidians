---
created: 16-septembre-2025 - 12:58
status:
tags:
  - Incident/Response
  - Fundamentals
---

## Introduction to Incident Response
---

Imaginez que vous viviez dans une rue très peu sûre et que vous possédiez de nombreux objets de valeur chez vous. Vous envisageriez certainement d'installer un gardien de sécurité et quelques caméras de vidéosurveillance dans votre maison. Cacher les objets de valeur dans une pièce souterraine secrète est une bonne idée si un intrus parvient à s'introduire dans la maison. Ce sont là des mesures que vous prévoyez pour assurer la sécurité de votre maison, avant même qu'une attaque ne se produise.

Outre ces mesures proactives, avez-vous déjà réfléchi à ce qui se passerait si quelqu'un parvenait à contourner vos mécanismes de sécurité externes et à pénétrer dans votre maison ? Vous devez également prendre plusieurs autres mesures après une attaque contre votre maison.

Transposons ce qui précède dans le domaine numérique. Vous avez peut-être entendu parler d'une cyberattaque contre une organisation qui lui a fait perdre des milliers de dollars. Plusieurs cas de ce type sont signalés quotidiennement sur Internet. On les appelle des incidents de cybersécurité. Tout comme dans le scénario ci-dessus, où vous avez planifié la sécurité de votre maison, les incidents de cybersécurité nécessitent également une certaine planification et des ressources pour éviter des pertes énormes.

La réponse aux incidents gère un incident du début à la fin. Du déploiement de mesures de sécurité dans plusieurs domaines pour prévenir les incidents à la lutte contre ceux-ci et à la minimisation de leur impact, la réponse aux incidents est une ligne directrice exhaustive.

## What are Incidents?
---

Plusieurs processus différents s'exécutent sur vos appareils informatiques, par exemple les ordinateurs portables, les téléphones mobiles, etc. Certains de ces processus sont interactifs, ce qui signifie que vous effectuez des actions, par exemple jouer à un jeu ou regarder une vidéo. D'autres processus non interactifs s'exécutent en arrière-plan et ne nécessitent aucune interaction de votre part. Ils sont simplement nécessaires au bon fonctionnement de votre appareil. Ces deux types de processus génèrent plusieurs événements. Quoi qu'ils fassent, un événement est enregistré pour chaque action effectuée.

Les événements sont générés en grand nombre et régulièrement. En effet, de nombreux processus s'exécutent sur un appareil, chacun effectuant différentes tâches de routine et générant de nombreux événements. Ces événements peuvent parfois indiquer que quelque chose de grave se passe sur votre appareil. Comment vérifier ces nombreux événements et voir s'ils indiquent une activité destructive ? Il existe des solutions de sécurité pour résoudre ce problème. Ces événements sont intégrés dans les solutions de sécurité sous forme de journaux, et celles-ci peuvent y détecter des activités nuisibles. Cela a considérablement facilité notre travail ! Mais attendez un instant : le véritable défi se pose après que la solution de sécurité a signalé ces activités.

---
Ainsi, lorsqu'une solution de sécurité détecte un événement ou un groupe d'événements associés à une activité potentiellement dangereuse, elle déclenche une alerte. L'équipe de sécurité analyse ensuite ces alertes. Certaines de ces alertes peuvent être des faux positifs, tandis que d'autres sont des vrais positifs. Les alertes qui signalent quelque chose de dangereux mais qui ne sont pas nuisibles sont appelées faux positifs. En revanche, les alertes qui signalent quelque chose de nuisible et qui sont réellement dangereuses sont appelées vrais positifs. L'exemple ci-dessous vous permettra de mieux comprendre ce concept :

- **Faux positif** : une solution de sécurité a déclenché une alerte concernant un transfert important de données d'un système vers une adresse IP externe. Après avoir analysé cette alerte, l'équipe de sécurité a découvert que le système en question était en train d'effectuer une sauvegarde vers un service de stockage dans le cloud, ce qui était à l'origine de l'alerte. Il s'agit d'un faux positif.

- **Vrai positif** : une solution de sécurité a déclenché une alerte concernant une tentative d'hameçonnage visant l'un des utilisateurs de l'organisation. Après avoir analysé cette alerte, l'équipe de sécurité a découvert que l'e-mail était un e-mail d'hameçonnage envoyé à cet utilisateur dans le but de compromettre le système. C'est ce qu'on appelle un vrai positif.

Ces alertes vraies positives sont parfois appelées « incidents ». En supposant que l'alerte soit désormais classée comme un incident, l'étape suivante consiste à attribuer un niveau de gravité à l'incident. Imaginez que vous faites partie de l'équipe de sécurité et que vous recevez plusieurs incidents simultanément. Quel incident choisiriez-vous de traiter en premier ? C'est là que la notion de gravité des incidents prend tout son sens. Les incidents peuvent être classés comme faibles, moyens, élevés ou critiques en fonction de leur impact potentiel. Les incidents de gravité critique sont toujours prioritaires, suivis des incidents de gravité élevée, et ainsi de suite.

## Types of Incidents
---

Les gens ont tendance à qualifier toute activité nuisible associée au monde numérique de tentative de piratage. Cela peut être vrai, mais c'est très générique en termes de cybersécurité. Les incidents de sécurité peuvent être de différents types. Dans les tâches ci-dessus, nous avons vu un exemple d'alerte véritablement positive, qui est devenue un incident après analyse par l'équipe de sécurité. Cet incident était lié à un e-mail de phishing, qui contenait probablement une pièce jointe malveillante. Si elle avait été téléchargée dans le système, cette pièce jointe aurait pu avoir des conséquences néfastes. Il s'agit là d'un type d'incident parmi d'autres. Il existe plusieurs autres types d'incidents. Ces types d'incidents peuvent se produire indépendamment ou simultanément chez une même victime.

- **Infections Malware  (logiciels malveillants)** : un malware est un programme malveillant qui peut endommager un système, un réseau ou une application. La majorité des incidents sont liés à des infections par des logiciels malveillants.  Il existe différents types de logiciels malveillants, chacun ayant un potentiel unique de causer des dommages. Les infections par des logiciels malveillants sont principalement causées par des fichiers qui peuvent être des textes, des documents, des fichiers exécutables, etc.![[Pasted image 20250916131653.png]]
---
- **Security Breaches (Violations de la sécurité)** : les violations de la sécurité surviennent lorsqu'une personne non autorisée accède à des données confidentielles (des informations que nous ne voulons pas qu'elle voie ou détienne).  Les violations de la sécurité revêtent une importance capitale, car de nombreuses entreprises dépendent de leurs données confidentielles, qui ne doivent être accessibles qu'au personnel autorisé.![[Pasted image 20250916131756.png]]
---
- **Data leaks (Fuites de données)** : les data leaks sont des incidents au cours desquels des informations confidentielles appartenant à un individu ou à une organisation sont divulguées à des entités non autorisées. De nombreux pirates utilisent les fuites de données pour nuire à la réputation de leurs victimes ou pour les menacer et obtenir ce qu'ils veulent d'elles. Contrairement aux violations de sécurité, les fuites de données peuvent également être causées involontairement par des erreurs humaines ou des configurations incorrectes.![[Pasted image 20250916131920.png]]
---
- **Insider Attacks (Attaques internes)** : les incidents provenant de l'intérieur d'une organisation sont appelés « attaques internes ». Imaginez un employé mécontent qui infecte l'ensemble du réseau à l'aide d'une clé USB lors de son dernier jour de travail. Il s'agit là d'un exemple d'attaque interne. Toute personne au sein de votre organisation qui lance intentionnellement une attaque entre dans cette catégorie. Ces attaques peuvent être dangereuses, car un initié a toujours un accès plus important aux ressources qu'un étranger.![[Pasted image 20250916132006.png]]
---
- **Denial Of Service Attack (DOS ou Attaques par déni de service)** : la disponibilité est l'un des trois piliers de la cybersécurité. Les solutions de sécurité défensives et les personnes chargées de la sécurité recherchent en permanence des moyens de protéger les informations ; elles veillent à ce que les données soient accessibles à tous simultanément. En effet, il est inutile de protéger quelque chose qui n'est pas accessible. Les attaques par déni de service, ou attaques DoS, sont des incidents au cours desquels l'attaquant inonde un système/réseau/application de fausses requêtes, le rendant finalement indisponible pour les utilisateurs légitimes. Cela se produit en raison de l'épuisement des ressources disponibles pour traiter les requêtes.![[Pasted image 20250916132101.png]]

---
Tous ces incidents ont le potentiel unique d'avoir un impact négatif sur la victime. Ces incidents ne peuvent être comparés en termes de gravité de leur impact. En effet, un incident particulier peut être désastreux pour une organisation, tandis qu'il peut causer des dommages mineurs à une autre. Par exemple, XYZ Corp. peut ne pas être fortement touchée par une fuite de données, car les informations qu'elle stocke peuvent être inutiles pour quiconque. Cependant, elle peut subir une perte massive en cas d'attaque par déni de service (DoS) sur son site web principal, car ses services dépendent de ce site web.

## Incident Response Process
---

Nous avons vu, précédemment,  différents types d'incidents. Il peut parfois être difficile de gérer divers incidents dans un environnement. En raison de la nature distincte des incidents dans les organisations, il devrait exister un processus structuré pour la réponse aux incidents. Les framework de réponse aux incidents nous aident à cet égard. Il s'agit d'approches génériques à suivre dans tout incident pour une réponse efficace. Nous aborderons les deux frameworks de réponse aux incidents largement utilisés : SANS et NIST.

SANS et NIST sont des organisations populaires qui contribuent à la cybersécurité. SANS propose divers cours et certifications en matière de cybersécurité, tandis que NIST a joué un rôle dans l'élaboration de normes et de lignes directrices pour la cybersécurité. SANS et NIST ont tous deux des frameworks de réponse aux incidents assez similaires.

---
### SANS Framework

Le framework de réponse aux incidents SANS comporte 6 phases, que l'on peut appeler « PICERL » pour les mémoriser facilement.

| Phase           | Explanation                                                                                                                                                                                                                                                                                                                                                              | Example                                                                                                                                                                                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Preparation     | Il s'agit de la première phase. La phase de préparation comprend la mise en place des ressources nécessaires pour gérer un incident. Ces ressources comprennent la création d'équipes d'intervention en cas d'incident, la mise en place d'un plan d'intervention approprié et le déploiement des solutions de sécurité nécessaires pour lutter contre les incidents.ts. | Organiser des formations de sensibilisation pour les employés sur les e-mails de phishing. Les e-mails de phishing sont des e-mails frauduleux envoyés par des pirates malveillants qui peuvent vous inciter à effectuer des actions susceptibles de provoquer un incident. |
| Identification  | La phase d'identification consiste à rechercher tout comportement anormal pouvant indiquer un incident. Cela implique l'utilisation de diverses solutions et techniques de sécurité pour surveiller les événements anormaux.mal events.                                                                                                                                  | L'équipe de sécurité remarque qu'une quantité importante de données est envoyée depuis l'un des hôtes. Après analyse, il s'avère que celui-ci a été compromis après le téléchargement d'un fichier malveillant provenant d'une pièce jointe d'un e-mail de phishing.        |
| Containment     | Une fois qu'un incident a été identifié, l'étape suivante consiste à le contenir. Cela signifie minimiser l'impact de l'attaque. Pour ce faire, on isole généralement la machine victime, on désactive les comptes utilisateurs compromis, etc. etc.                                                                                                                     | L'équipe de sécurité isole l'hôte du réseau afin de minimiser l'impact et d'empêcher l'attaquant de passer à d'autres systèmes en exploitant l'hôte compromis.                                                                                                              |
| Eradication     | Comme son nom l'indique, cette phase consiste à éliminer la menace de l'environnement attaqué. La menace peut être de n'importe quelle nature. La phase d'éradication garantit que l'environnement concerné est propre, et nous pouvons alors passer à la phase de récupération.                                                                                         | Une analyse approfondie des logiciels malveillants a été effectuée sur le système afin de supprimer les logiciels malveillants de l'hôte.<br>                                                                                                                               |
| Recovery        | La phase de reprise est très importante dans cette chaîne. Elle consiste à restaurer les systèmes affectés à partir d'une sauvegarde ou à les reconstruire. Les systèmes restaurés sont ensuite testés et prêts à être utilisés.                                                                                                                                         | L'hôte compromis a été reconfiguré et les données exfiltrées ont été restaurées à partir de la sauvegarde.                                                                                                                                                                  |
| Lessons Learned | Il s'agit également d'une partie importante du cycle de vie de la réponse aux incidents. Les lacunes dans la détection et l'analyse de l'incident sont identifiées et documentées, ce qui contribue à améliorer le processus global lors d'incidents futurs.                                                                                                             | Organiser une réunion post-incident afin d'analyser les causes profondes de l'incident et d'améliorer la sécurité pour prévenir de futures attaques.                                                                                                                        |
![[Pasted image 20250916133117.png]]

---

### NIST Framework

Le cadre de réponse aux incidents du NIST est similaire au cadre SANS que nous avons étudié ci-dessus. Le nombre de phases dans ce cadre est réduit à 4.
![[Pasted image 20250916133238.png]]


---
### Comparaison

Voici la comparaison entre les deux :

![[Pasted image 20250916133321.png]]


Les organisations peuvent élaborer leurs processus de réponse aux incidents en suivant ces frameworks. Chaque processus fait l'objet d'un document officiel répertoriant toutes les procédures organisationnelles pertinentes. Le document officiel de réponse aux incidents est appelé « plan de réponse aux incidents ». Ce document structuré décrit l'approche à adopter en cas d'incident. Il est officiellement approuvé par la direction et comprend les procédures à suivre avant, pendant et après un incident.

Les éléments clés de ce plan comprennent (sans s'y limiter) :

- Rôles et responsabilités
- Méthodologie de réponse aux incidents
- Plan de communication avec les parties prenantes, y compris les forces de l'ordre
- Procédure d'escalade à suivre

## Incident Response Techniques
---

Rappelez-vous que nous avons étudié la deuxième phase du cycle de vie de la réponse aux incidents, « Identification » dans SANS et « Détection et analyse » dans NIST. Il est très difficile de rechercher manuellement les comportements anormaux et d'identifier les incidents. Il existe plusieurs solutions de sécurité qui jouent chacune un rôle unique dans la détection des incidents. Certaines d'entre elles ont même la capacité de répondre aux incidents et d'exécuter les autres phases du cycle de vie, telles que le confinement, l'éradication, etc. Vous trouverez ci-dessous une brève explication de certaines de ces solutions :

- SIEM : la solution de gestion des informations et des événements de sécurité (SIEM) collecte tous les journaux importants dans un emplacement centralisé et les corrèle afin d'identifier les incidents.
- AV : l'antivirus (AV) détecte les programmes malveillants connus dans un système et analyse régulièrement votre système à leur recherche.
- EDR : la détection et la réponse aux incidents au niveau des terminaux (EDR) est déployée sur chaque système, le protégeant ainsi contre certaines menaces de niveau avancé. Cette solution peut également contenir et éradiquer la menace.![[Pasted image 20250916133730.png]]

Une fois les incidents identifiés, certaines procédures doivent être suivies, notamment enquêter sur l'étendue de l'attaque, prendre les mesures nécessaires pour éviter d'autres dommages et éliminer le problème à la racine. Ces étapes peuvent varier selon le type d'incident. Dans ce scénario, disposer d'instructions étape par étape pour traiter chaque type d'incident vous permet de gagner beaucoup de temps. Ce type d'instructions est appelé « guide pratique ».

Les **<mark style="background: #FFB86CA6;">Playbooks</mark>** sont des lignes directrices pour une réponse complète aux incidents.

Voici un exemple de playbook pour un incident : e-mail de phishing

1. Informer toutes les parties prenantes de l'incident d'e-mail de phishing
2. Déterminer si l'e-mail était malveillant en analysant son en-tête et son corps
3. Rechercher les pièces jointes éventuelles et les analyser
4. Déterminer si quelqu'un a ouvert les pièces jointes
5. Isoler les systèmes infectés du réseau
6. Bloquer l'expéditeur de l'e-mail.

Les **<mark style="background: #ADCCFFA6;">Runbooks</mark>**, quant à eux, sont des procédures détaillées décrivant étape par étape les mesures spécifiques à prendre lors de différents incidents. Ces mesures peuvent varier en fonction des ressources disponibles pour l'enquête.
