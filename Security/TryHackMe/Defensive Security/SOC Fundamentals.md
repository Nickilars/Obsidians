---
created: 16-septembre-2025 - 10:34
status:
tags:
  - SOC
  - Fundamentals
---

## Introduction au SOC
---

La technologie a rendu nos vies plus efficaces, mais cette efficacité s'accompagne d'une plus grande responsabilité. Les craintes actuelles sont bien loin de l'exploitation des actifs physiques. Les données critiques, appelées secrets, ne sont plus stockées dans des fichiers physiques. Les organisations transportent des tonnes de données confidentielles dans leurs réseaux et leurs systèmes. Toute perturbation, perte ou modification non autorisée de ces données peut leur causer d'énormes dommages. Les acteurs malveillants découvrent et exploitent quotidiennement de nouvelles vulnérabilités dans ces réseaux et systèmes, ce qui devient une préoccupation majeure en matière de cybersécurité. Les pratiques de sécurité traditionnelles peuvent s'avérer insuffisantes pour prévenir bon nombre de ces menaces. Il est important de consacrer une équipe entière à la gestion de la sécurité de votre organisation.

Un SOC (Security Operations Center) est une installation dédiée gérée par une équipe de sécurité spécialisée. Cette équipe a pour objectif de surveiller en permanence le réseau et les ressources d'une organisation et d'identifier les activités suspectes afin de prévenir tout dommage. Cette équipe travaille 24 heures sur 24, 7 jours sur 7.

## Objectif et composants
---

La principale mission de l'équipe SOC est de maintenir intactes les fonctions de <mark style="background: #FF5582A6;">détection</mark> et de <mark style="background: #ADCCFFA6;">réponse</mark>. L'équipe SOC dispose de certaines ressources sous la forme de solutions de sécurité qui l'aident à atteindre cet objectif. Ces solutions intègrent l'ensemble du réseau de l'entreprise et tous les systèmes afin de les surveiller à partir d'un emplacement centralisé. Une surveillance continue est nécessaire pour détecter et répondre à tout incident de sécurité.

### Détection

- <mark style="background: #FF5582A6;">Détecter les vulnérabilités</mark> : une vulnérabilité est une faiblesse qu'un pirate peut exploiter pour effectuer des actions dépassant son niveau d'autorisation. Une vulnérabilité peut être découverte dans le logiciel (système d'exploitation et programmes) de n'importe quel appareil, tel qu'un serveur ou un ordinateur. Par exemple, le SOC peut découvrir un ensemble d'ordinateurs MS Windows qui doivent être corrigés contre une vulnérabilité spécifique publiée. À proprement parler, les vulnérabilités ne relèvent pas nécessairement de la responsabilité du SOC ; cependant, les vulnérabilités non corrigées affectent le niveau de sécurité de l'ensemble de l'entreprise.
- <mark style="background: #FF5582A6;">Détecter les activités non autorisées</mark> : prenons le cas où un pirate informatique a découvert le nom d'utilisateur et le mot de passe d'un des employés et les a utilisés pour se connecter au système de l'entreprise. Il est essentiel de détecter rapidement ce type d'activité non autorisée avant qu'elle ne cause des dommages. De nombreux indices, tels que la localisation géographique, peuvent nous aider à la détecter.
- <mark style="background: #FF5582A6;">Détecter les violations de politique</mark> : une politique de sécurité est un ensemble de règles et de procédures créées pour aider à protéger une entreprise contre les menaces de sécurité et garantir la conformité. Ce qui est considéré comme une violation varie d'une entreprise à l'autre ; il peut s'agir, par exemple, du téléchargement de fichiers multimédias piratés ou de l'envoi de fichiers confidentiels de l'entreprise de manière non sécurisée.
- <mark style="background: #FF5582A6;">Détecter les intrusions</mark> : les intrusions désignent les accès non autorisés aux systèmes et aux réseaux. Un scénario possible serait qu'un pirate exploite avec succès notre application web. Un autre scénario serait qu'un utilisateur visite un site malveillant et que son ordinateur soit infecté.

### Réponse

- <mark style="background: #ADCCFFA6;">Assistance dans la réponse aux incidents</mark> : dès qu'un incident est détecté, certaines mesures sont prises pour y répondre. Cette réponse consiste notamment à minimiser son impact et à analyser ses causes profondes. L'équipe SOC aide également l'équipe chargée de la réponse aux incidents à mettre en œuvre ces mesures.

Un SOC repose sur trois piliers. Grâce à ces piliers, une équipe SOC gagne en maturité et détecte et réagit efficacement aux différents incidents. Ces piliers sont "People" (les personnes), "Process" (les processus) et "Technology" (la technologie).
![[Pasted image 20250916110219.png]]

Les personnes, les processus et les technologies coexistent dans un environnement SOC. Une équipe de professionnels travaillant sur des outils de sécurité de pointe dans le cadre de processus appropriés est ce qui caractérise un environnement SOC mature.

## People
---

Indépendamment de l'évolution de l'automatisation de la plupart des tâches de sécurité, les personnes travaillant dans un SOC resteront toujours importantes. Une solution de sécurité peut générer de nombreux signaux d'alerte dans un environnement SOC, ce qui peut causer beaucoup de bruit.

Imaginez que vous faites partie d'une équipe de pompiers et que vous disposez d'un logiciel centralisé qui regroupe toutes les alarmes incendie de la ville. Supposons que vous receviez simultanément de nombreuses notifications d'incendie, toutes provenant d'endroits différents. Lorsque vous vous rendez sur place, votre équipe constate que la plupart d'entre elles ont été déclenchées par une fumée excessive provenant de la cuisine. Au final, tous ces efforts auront été une perte de temps et de ressources.

Dans un SOC, avec des solutions de sécurité mises en place sans intervention humaine, vous finirez par vous concentrer sur des problèmes moins pertinents. Il y a toujours des personnes qui aident la solution de sécurité à identifier les activités réellement dangereuses et à permettre une réponse rapide.

Ces personnes sont connues sous le nom de SOC team. Cette équipe a les rôles et responsabilités suivants.
![[Pasted image 20250916110556.png]]

- <mark style="background: #ADCCFFA6;">Analyste SOC (niveau 1)</mark> : tout ce qui est détecté par la solution de sécurité passe d'abord par ces analystes. Ce sont les premiers à intervenir en cas de détection. Les analystes SOC de niveau 1 effectuent un triage de base des alertes afin de déterminer si une détection spécifique est dangereuse. Ils signalent également ces détections par les canaux appropriés.
- <mark style="background: #FFF3A3A6;">Analyste SOC (niveau 2)</mark> : alors que le niveau 1 effectue l'analyse de premier niveau, certaines détections peuvent nécessiter une enquête plus approfondie. Les analystes de niveau 2 les aident à approfondir les enquêtes et à corréler les données provenant de plusieurs sources afin d'effectuer une analyse appropriée.
- <mark style="background: #FF5582A6;">Analyste SOC (niveau 3)</mark> : les analystes de niveau 3 sont des professionnels expérimentés qui recherchent de manière proactive tout indicateur de menace et apportent leur soutien dans les activités de réponse aux incidents. Les détections critiques signalées par les analystes de niveau 1 et 2 sont souvent des incidents de sécurité qui nécessitent des réponses détaillées, notamment le confinement, l'éradication et la récupération. C'est là que l'expérience des analystes de niveau 3 s'avère utile.
- <mark style="background: #D2B3FFA6;">Ingénieur sécurité</mark> : tous les analystes travaillent sur des solutions de sécurité. Ces solutions doivent être déployées et configurées. Les ingénieurs sécurité déploient et configurent ces solutions de sécurité afin d'assurer leur bon fonctionnement.
- <mark style="background: #CACFD9A6;">Ingénieur détection</mark> : les règles de sécurité sont la logique qui sous-tend les solutions de sécurité afin de détecter les activités nuisibles. Les analystes de niveau 2 et 3 créent souvent ces règles, tandis que l'équipe SOC peut parfois également faire appel à un ingénieur détection de manière indépendante pour assumer cette responsabilité.
- <mark style="background: #FFB8EBA6;">Responsable SOC</mark> : le responsable SOC gère les processus suivis par l'équipe SOC et fournit un soutien. Le responsable SOC reste également en contact avec le RSSI (responsable de la sécurité des systèmes d'information) de l'organisation afin de lui fournir des informations actualisées sur la posture et les efforts actuels de l'équipe SOC en matière de sécurité.
## Process
---

Nous avons discuté des rôles et des responsabilités des différentes personnes travaillant au sein de l'équipe SOC. Chaque rôle a ses propres processus, tout comme nous avons vu que le rôle des analystes SOC de niveau 1 consiste à être les premiers intervenants pour effectuer le triage des alertes et déterminer si elles sont dangereuses. Examinons quelques processus importants impliqués dans un SOC.

### Triage des alertes

Le triage des alertes est la base du travail de l'équipe SOC. La première réponse à toute alerte consiste à effectuer le triage. Le triage consiste à analyser l'alerte spécifique. Cela permet de déterminer la gravité de l'alerte et nous aide à la hiérarchiser. Le triage des alertes consiste à répondre aux 5 Ws (questions).
![[Pasted image 20250916111915.png]]

Voici quelques questions auxquelles il faut répondre lors du triage d'une alerte.

Alerte : Malware détecté sur l'hôte : GEORGE PC

| 5 Ws            | Answers                                                                                                                                                                                                                                                                 |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What? (Quoi ?)  | Un fichier malveillant a été détécté sur l'un des hôtes du réseau de l'organisation.                                                                                                                                                                                    |
| When? (Quand ?) | Le fichier a été détécté dans le répertoire à 13h20 le 5 Juin 2024.                                                                                                                                                                                                     |
| Where? (Ou ?)   | Le fichier a été détecté dans le répertoire de l'hôte: "GEORGE PC".                                                                                                                                                                                                     |
| Who? (Qui ?)    | Le fichier a été détecté pour l'utilisateur George.                                                                                                                                                                                                                     |
| Why? (Qui ?)    | Après enquête, il a été constaté que le ficheir avait été téléchargé à partir d'un site web vendant des lobiciles piratés. L'enquête menée auprès de l'utilisateur a révélé qu'il avait téléchargé le fichier parce qu'il souhaitait utiliser un logiciel gratuitement. |

## Technology
---

Disposer des personnes et des processus adéquats ne suffirait pas sans solutions de sécurité pour la détection et la réponse. La partie « Technologie » des piliers SOC fait référence aux solutions de sécurité. Ces solutions de sécurité minimisent efficacement les efforts manuels de l'équipe SOC pour détecter et répondre aux menaces.

Le réseau d'une organisation se compose de nombreux appareils et applications. En tant qu'équipe de sécurité, détecter et répondre individuellement aux menaces sur chaque appareil ou application nécessiterait des efforts et des ressources considérables. Les solutions de sécurité centralisent toutes les informations des appareils ou applications présents sur le réseau et automatisent les capacités de détection et de réponse.

Comprenons brièvement certaines de ces solutions de sécurité :

- **SIEM** (Security Information and Event Management) : Outil populaire utilisé dans presque tous les environnements SOC. Cet outil collecte les journaux de divers périphériques réseau, appelés sources de journaux. Des règles de détection sont configurées dans la solution SIEM, qui contient une logique permettant d'identifier les activités suspectes. La solution SIEM nous fournit les détections après les avoir corrélées avec plusieurs sources de journaux et nous alerte en cas de correspondance avec l'une des règles. Les solutions SIEM modernes vont au-delà de cette analyse de détection basée sur des règles, en nous fournissant des analyses du comportement des utilisateurs et des informations sur les menaces. Des algorithmes d'apprentissage automatique viennent compléter ces fonctionnalités afin d'améliorer les capacités de détection.

**Remarque** : la solution SIEM fournit uniquement des capacités de détection dans un environnement SOC.

- **EDR** (Endpoint Detection and Response) : la détection et la réponse au niveau des terminaux fournissent à l'équipe SOC une visibilité détaillée en temps réel et historique des activités des appareils. Elle fonctionne au niveau des terminaux et peut effectuer des réponses automatisées. L'EDR dispose de capacités de détection étendues pour les terminaux, ce qui vous permet de les examiner en détail et de réagir en quelques clics.
- **Pare-feu** (Firewall) : un pare-feu sert uniquement à la sécurité du réseau et agit comme une barrière entre vos réseaux internes et externes (tels qu'Internet). Il surveille le trafic réseau entrant et sortant et filtre tout trafic non autorisé. Le pare-feu dispose également de certaines règles de détection qui nous aident à identifier et à bloquer le trafic suspect avant qu'il n'atteigne le réseau interne.