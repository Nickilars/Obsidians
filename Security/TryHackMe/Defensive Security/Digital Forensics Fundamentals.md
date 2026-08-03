---
created: 16-septembre-2025 - 11:48
status:
tags:
  - Forensic
  - Fundamentals
---

## Introduction au Forensics Digital
---

La Forensics consiste à appliquer des méthodes et des procédures pour enquêter sur des crimes et les résoudre. La branche de la criminalistique qui enquête sur les cybercrimes est connue sous le nom de criminalistique numérique. Le cybercrime désigne toute activité criminelle menée sur ou à l'aide d'un appareil numérique. Plusieurs outils et techniques sont utilisés pour enquêter de manière approfondie sur les appareils numériques après un crime afin de trouver et d'analyser des preuves en vue de poursuites judiciaires.

Les appareils numériques ont résolu bon nombre de nos problèmes. Il suffit désormais d'envoyer un SMS ou de passer un appel pour communiquer partout dans le monde. Cependant, outre le fait qu'ils facilitent notre quotidien, l'utilisation massive des appareils numériques a également entraîné une augmentation des crimes numériques, appelés cybercrimes. Divers types de crimes sont commis à l'aide d'appareils numériques.

Prenons l'exemple d'une descente de police chez un braqueur de banque, effectuée avec un mandat de perquisition en bonne et due forme. Plusieurs appareils numériques, notamment un ordinateur portable, un téléphone portable, un disque dur et une clé USB, ont été trouvés au domicile du braqueur. Les forces de l'ordre ont confié l'affaire à l'équipe de police scientifique numérique. Celle-ci a recueilli les preuves en toute sécurité et mené une enquête approfondie dans son laboratoire équipé d'outils d'investigation numérique. Les preuves suivantes ont été trouvées sur les appareils numériques :

- Une carte numérique de la banque a été trouvée sur l'ordinateur portable du suspect, qu'il avait conservée pour planifier le braquage.
- Un document indiquant l'entrée de la banque et les issues de secours a été trouvé sur le disque dur du suspect.
- Un document sur le disque dur répertoriait tous les contrôles de sécurité physique de la banque. Le suspect avait élaboré des plans pour contourner les mesures de sécurité.
- Certains fichiers multimédias, notamment des photos et des vidéos des précédents braquages du suspect, se trouvaient dans l'ordinateur portable du suspect.
- Après avoir mené une enquête approfondie sur le téléphone portable du suspect, certains groupes de discussion illégaux et des enregistrements d'appels liés au braquage de la banque ont également été trouvés.

Toutes ces preuves ont aidé les forces de l'ordre dans le cadre de la procédure judiciaire relative à cette affaire. Ce scénario examine une affaire du début à la fin. Certaines procédures sont suivies par l'équipe de criminalistique numérique lors de la collecte, du stockage, de l'analyse et de la communication des preuves.

## Digital Forensics Methodology
---

L'équipe de criminalistique numérique traite divers cas qui nécessitent différents outils et techniques. Cependant, l'Institut national des normes et technologies (NIST) définit un processus général pour chaque cas. Le NIST travaille à la définition de framework pour différents domaines technologiques, y compris la cybersécurité, où il présente le processus de criminalistique numérique en quatre phases.
![[Pasted image 20250916115735.png]]
1. **Collecte** : La première phase de l'investigation numérique consiste à collecter des données. Il est essentiel d'identifier tous les appareils à partir desquels les données peuvent être collectées. En général, un enquêteur peut trouver des ordinateurs personnels, des ordinateurs portables, des appareils photo numériques, des clés USB, etc. sur la scène du crime. Il est également nécessaire de s'assurer que les données originales ne sont pas altérées lors de la collecte des preuves et de conserver un document approprié contenant les détails des éléments collectés. Nous aborderons également les procédures d'acquisition des preuves dans les tâches à venir.
2. **Examen** : les données collectées peuvent submerger les enquêteurs en raison de leur volume. Ces données doivent généralement être filtrées et les données intéressantes doivent être extraites. Par exemple, en tant qu'enquêteur, vous avez collecté tous les fichiers multimédias d'un appareil photo numérique sur la scène du crime. Vous n'avez peut-être besoin que de certains de ces fichiers, car vous vous intéressez uniquement à ceux enregistrés à une date et une heure spécifiques. Ainsi, lors de la phase d'examen, vous filtrerez les fichiers multimédias correspondant à la période requise et les transférerez à la phase suivante. De même, vous n'avez peut-être besoin que des données d'un utilisateur spécifique dans un système contenant de nombreux comptes utilisateurs. La phase d'examen vous aide à filtrer ces données particulières en vue de leur analyse.
3. **Analyse** : Il s'agit d'une phase critique. Les enquêteurs doivent désormais analyser les données en les corrélant avec plusieurs éléments de preuve afin de tirer des conclusions. L'analyse dépend du scénario de l'affaire et des données disponibles. Elle vise à extraire les activités pertinentes pour l'affaire de manière chronologique.
4. **Rapport** : Au cours de la dernière phase de l'investigation numérique, un rapport détaillé est préparé. Ce rapport contient la méthodologie de l'enquête et les conclusions détaillées tirées des preuves recueillies. Il peut également contenir des recommandations. Ce rapport est présenté aux forces de l'ordre et à la direction générale. Il est important d'inclure des résumés exécutifs dans le rapport, compte tenu du niveau de compréhension de toutes les parties destinataires.

Au cours de la phase de collecte, nous avons vu que divers éléments de preuve peuvent être trouvés sur la scène du crime. L'analyse de ces multiples catégories de preuves nécessite divers outils et techniques. Il existe différents types de criminalistique numérique, chacun ayant ses propres méthodes de collecte et d'analyse. Certains des types les plus courants sont énumérés ci-dessous.
![[Pasted image 20250916120210.png]]
- **Informatique légale** : le type le plus courant d'investigation numérique est l'informatique légale, qui consiste à enquêter sur les ordinateurs, les appareils les plus couramment utilisés dans les crimes.
- **Criminalistique mobile** : la criminalistique mobile consiste à enquêter sur les appareils mobiles et à extraire des preuves telles que les enregistrements d'appels, les SMS, les localisations GPS, etc.
- **Criminalistique réseau** : ce domaine de la criminalistique couvre les enquêtes au-delà des appareils individuels. Il inclut l'ensemble du réseau. La majorité des preuves trouvées dans les réseaux sont les journaux de trafic réseau.
- **Criminalistique des bases de données** : de nombreuses données critiques sont stockées dans des bases de données dédiées. La criminalistique des bases de données enquête sur toute intrusion dans ces bases de données qui entraîne une modification ou une exfiltration de données.
- **Criminalistique du cloud** : la criminalistique du cloud est le type de criminalistique qui consiste à enquêter sur les données stockées sur une infrastructure cloud. Ce type de criminalistique peut parfois s'avérer délicat pour les enquêteurs, car il y a peu de preuves sur les infrastructures cloud.
- **Criminalistique des e-mails** : les e-mails, qui constituent le moyen de communication le plus courant entre professionnels, sont devenus un élément important de la criminalistique numérique. Les e-mails font l'objet d'enquêtes afin de déterminer s'ils font partie de campagnes de phishing ou de fraude.

## Evidence Acquisition
---

L'acquisition de preuves est une tâche cruciale. L'équipe médico-légale doit collecter toutes les preuves en toute sécurité sans altérer les données originales. Les méthodes d'acquisition de preuves pour les appareils numériques dépendent du type d'appareil numérique. Cependant, certaines pratiques générales doivent être respectées lors de l'acquisition des preuves. Examinons quelques-unes des plus importantes.

### Autorisation appropriée
L'équipe médico-légale doit obtenir l'autorisation des autorités compétentes avant de collecter des données. Les preuves collectées sans autorisation préalable peuvent être jugées irrecevables par un tribunal. Les preuves médico-légales contiennent des données privées et sensibles appartenant à une organisation ou à un individu. Il est essentiel d'obtenir une autorisation appropriée avant de collecter ces données afin de mener l'enquête dans le respect des limites fixées par la loi.

### Chaîne de conservation
Imaginez qu'une équipe d'enquêteurs recueille toutes les preuves sur la scène du crime et que certaines d'entre elles disparaissent après quelques jours ou subissent des modifications. Dans ce scénario, personne ne peut être tenu responsable, car il n'existe aucun processus approprié pour documenter les propriétaires des preuves. Ce problème peut être résolu en conservant un document de chaîne de contrôle. Une chaîne de contrôle est un document officiel contenant tous les détails des preuves. Certains des détails clés sont énumérés ci-dessous :

- Description des preuves (nom, type).
- Nom des personnes qui ont recueilli les preuves.
- Date et heure de la collecte des preuves.
- Lieu de stockage de chaque élément de preuve.
- Heures d'accès et enregistrement individuel des personnes qui ont accédé aux preuves.

Cela permet de créer une piste de preuves appropriée et contribue à leur conservation. Le document de chaîne de conservation peut être utilisé pour prouver l'intégrité et la fiabilité des preuves admises au tribunal.

### Utilisation des bloqueurs d'écriture
Les bloqueurs d'écriture sont un élément essentiel de la boîte à outils de l'équipe de criminalistique numérique. Supposons que vous collectiez des preuves à partir du disque dur d'un suspect et que vous connectiez ce disque dur à la station de travail de criminalistique. Pendant la collecte, certaines tâches en arrière-plan sur la station de travail de criminalistique peuvent modifier les horodatages des fichiers sur le disque dur. Cela peut entraver l'analyse et, au final, produire des résultats incorrects. Supposons que les données aient été collectées à partir du disque dur à l'aide d'un bloqueur d'écriture dans le même scénario. Cette fois-ci, le disque dur du suspect resterait dans son état d'origine, car le bloqueur d'écriture peut empêcher toute altération des preuves.

## Windows Forensics
---

Les types de preuves les plus couramment recueillis sur les scènes de crime sont les ordinateurs de bureau et les ordinateurs portables, car la plupart des activités criminelles impliquent un système personnel. Ces appareils fonctionnent avec différents systèmes d'exploitation. Dans cette tâche, nous aborderons l'acquisition et l'analyse des preuves du système d'exploitation Windows, qui est un système d'exploitation très courant ayant fait l'objet d'enquêtes dans plusieurs affaires.

Dans le cadre de la phase de collecte des données, des images judiciaires du système d'exploitation Windows sont prises. Ces images judiciaires sont des copies bit par bit de l'ensemble du système d'exploitation. Deux catégories différentes d'images judiciaires sont prises à partir d'un système d'exploitation Windows.

- **Image disque** : l'image disque contient toutes les données présentes sur le périphérique de stockage du système (disque dur, SSD, etc.). Ces données sont non volatiles, ce qui signifie qu'elles sont conservées même après le redémarrage du système d'exploitation. Il s'agit par exemple de tous les fichiers tels que les médias, les documents, l'historique de navigation Internet, etc.
- **Image mémoire** : l'image mémoire contient les données présentes dans la mémoire vive (RAM) du système d'exploitation. Cette mémoire est volatile, ce qui signifie que les données seront perdues après la mise hors tension ou le redémarrage du système. Par exemple, pour capturer les fichiers ouverts, les processus en cours d'exécution, les connexions réseau actuelles, etc., l'image mémoire doit être traitée en priorité et prélevée en premier lieu sur le système d'exploitation du suspect ; sinon, tout redémarrage ou arrêt du système entraînerait la suppression de toutes les données volatiles. Lors de la réalisation d'une expertise numérique sur un système d'exploitation Windows, il est très important de collecter les images disque et mémoire.
---
Examinons quelques outils populaires utilisés pour l'acquisition et l'analyse d'images disque et mémoire du système d'exploitation Windows.

- **FTK Imager** : FTK Imager est un outil largement utilisé pour créer des images disque des systèmes d'exploitation Windows. Il offre une interface graphique conviviale permettant de créer des images dans différents formats. Cet outil peut également analyser le contenu d'une image disque. Il peut être utilisé à la fois à des fins d'acquisition et d'analyse.
- **Autopsy** : [Autopsy](https://www.autopsy.com/) est une plateforme open source populaire dédiée à la criminalistique numérique. Un enquêteur peut importer une image disque acquise dans cet outil, qui procédera alors à une analyse approfondie de l'image. Il offre diverses fonctionnalités pendant l'analyse de l'image, notamment la recherche par mot-clé, la récupération de fichiers supprimés, les métadonnées des fichiers, la détection des incohérences d'extension, et bien d'autres encore.
- **DumpIt:** [DumpIt](https://www.toolwar.com/2014/01/dumpit-memory-dump-tools.html) permet de créer une image mémoire à partir d'un système d'exploitation Windows. Cet outil crée des images mémoire à l'aide d'une interface en ligne de commande et de quelques commandes. L'image mémoire peut également être créée dans différents formats.
- **Volatility:** [Volatility](https://volatilityfoundation.org/) est un puissant outil open source permettant d'analyser des images mémoire. Il propose des plugins extrêmement utiles. Chaque artefact peut être analysé à l'aide d'un plugin spécifique. Cet outil prend en charge divers systèmes d'exploitation, notamment Windows, Linux, macOS et Android.

## Practical exercise
---

Linux:
- pdfinfo: Permet de voir les infos liées à un pdf.
- exiftool: Permet de lire les métadata d'une image (modèle de caméera, date et heure, settings lors de la prise d'image et eventuellement coordonées gps)
- | grep "": Permet de trier les infos par le terme de notre choix