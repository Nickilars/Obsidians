---
created: 02-septembre-2024 - 11:37
tags:
  - UnifiedKillChain
---

# Unified Kill Chain

Le framework "Unified Kill Chain"  établit les phases d'une attaque et un moyen d'identifier et d'atténuer les risques pour les actifs informatiques.
***
## What is a kill chain  ?

D'origine militaire, le terme "Kill Chain" est utilisé pour expliquer les différentes étapes d'une attaque. Dans le domaine de la cybersécurité, une "Kill Chain" est utilisée pour décrire la méthodologie/le chemin que les attaquants, tels que les pirates ou les APT (Advanced Persitent Threats), utilisent pour approcher et pénétrer dans une cible.

Par exemple, un attaquant qui scanne, exploite une vulnérabilité web et escalade les privilèges constitue une "kill chain".

L'objectif est de comprendre la "kill chain" d'un attaquant afin que des mesures défensives puissent être mises en place pour protéger préventivement un système ou perturber la tentative d'un attaquant.
***
## What is "Threat Modelling"

Dans le contexte de la cybersécurité, la **modélisation des menaces** ou **Threat Modelling** est une série d'étapes visant à améliorer la sécurité d'un système. La modélisation des menaces consiste à identifier les risques et se résume essentiellement à ce qui suit :

1. Identifier les systèmes et les applications qui doivent être sécurisés et la fonction qu'ils remplissent dans l'environnement. Par exemple, le système est-il essentiel aux opérations normales et contient-il des informations sensibles telles que des informations de paiement ou des adresses ?
2. Évaluer les vulnérabilités et les faiblesses de ces systèmes et applications et la manière dont elles pourraient être exploitées.
3. Créer un plan d'action pour sécuriser ces systèmes et applications contre les vulnérabilités mises en évidence
4. Mettre en place des politiques visant à empêcher ces vulnérabilités de se reproduire lorsque cela est possible (par exemple, mettre en œuvre un cycle de développement logiciel (SDLC) pour une application ou former les employés à la sensibilisation à l'hameçonnage).
***
La modélisation des menaces est une procédure importante pour réduire les risques au sein d'un système ou d'une application, car elle crée une vue d'ensemble de haut niveau des actifs informatiques d'une organisation (un actif informatique est un logiciel ou un matériel ou assets en anglais) et des procédures pour résoudre les vulnérabilités.

L'UKC peut encourager la modélisation des menaces, car le framework de l'UKC permet d'identifier les surfaces d'attaque potentielles et la manière dont ces systèmes peuvent être exploités.
***
## Introducting the Unified Kill Chain

Pour poursuivre sur la lancée de la tâche précédente, l'Unified Kill Chain, publiée en 2017, vise à compléter (et non à concurrencer) d'autres cadres de kill chain en matière de cybersécurité, tels que l'ATT&CK de Lockheed Martin et de MITRE.

Selon l'UKC, une attaque se déroule en 18 phases : Elles vont de la reconnaissance à l'exfiltration de données, en passant par la compréhension des motivations de l'attaquant. Ces phases ont été regroupées dans cette salle en quelques domaines d'intérêt par souci de concision, qui seront détaillés dans les tâches restantes.

Parmi les principaux avantages de l'UKC par rapport aux cadres traditionnels de la chaîne de la mort en matière de cybersécurité, on peut citer le fait qu'il est moderne et extrêmement détaillé (rappel : il comporte officiellement 18 phases, alors que d'autres cadres n'en comportent qu'une petite poignée).

![[Unified Kill Chain Image 1.png]]
***
## Phase: In (Initial Foothhold)

L'objectif principal de cette série de phases est de permettre à un pirate d'accéder à un système ou à un environnement en réseau.

Un attaquant utilisera de nombreuses tactiques pour rechercher dans le système des vulnérabilités potentielles qui peuvent être exploitées pour prendre pied dans le système. Par exemple, une tactique courante consiste à utiliser la reconnaissance d'un système pour découvrir les vecteurs d'attaque potentiels (tels que les applications et les services).

![[Unified Kill Chain Image 2.png]]
Cette série de phases tient également compte du fait qu'un attaquant crée une forme de persistance (comme des fichiers ou un processus qui permet à l'attaquant de se connecter à la machine à tout moment). Enfin, l'UKC tient compte du fait que les attaquants utilisent souvent une combinaison des tactiques énumérées ci-dessus.

Nous examinerons les différentes phases de cette section de l'UKC dans les rubriques ci-dessous :

### Reconnaissance (**[MITRE Tactic TA0043](https://attack.mitre.org/tactics/TA0043/)**)

Cette phase de l'UKC décrit les techniques employées par un adversaire pour recueillir des informations sur sa cible. Cela peut se faire par le biais d'une reconnaissance passive et active. Les informations recueillies au cours de cette phase sont utilisées tout au long des étapes ultérieures de l'UKC (comme la prise de pied initiale).

Les informations recueillies au cours de cette phase peuvent inclure:

- Découvrir les systèmes et les services qui fonctionnent sur la cible ; ces informations sont utiles pour les phases d'armement et d'exploitation de la présente section.
- Trouver des listes de contacts ou des listes d'employés dont l'identité peut être usurpée ou utilisée dans une attaque d'ingénierie sociale ou d'hameçonnage.
- Recherche de références potentielles qui pourraient être utiles à des stades ultérieurs, tels que le pivotement ou l'accès initial.
- La compréhension de la topologie du réseau et des autres systèmes en réseau peut également servir de pivot.

### Weaponization (**[MITRE Tactic TA0001](https://attack.mitre.org/tactics/TA0001/)**)

Cette phase de l'UKC décrit la mise en place par l'adversaire de l'infrastructure nécessaire à l'exécution de l'attaque. Il peut s'agir, par exemple, d'un serveur de commande et de contrôle ou d'un système capable d'attraper des "reverse shells" et de livrer des charges utiles au système.

### Social Engineering (**[MITRE Tactic TA0001](https://attack.mitre.org/tactics/TA0001/)**)

Cette phase de l'UKC décrit les techniques qu'un adversaire peut employer pour manipuler les employés afin qu'ils accomplissent des actions qui contribueront à l'attaque de l'adversaire. Par exemple, une attaque d'ingénierie sociale pourrait inclure :

- Amener un utilisateur à ouvrir une pièce jointe malveillante.
- Usurper l'identité d'une page web et demander à l'utilisateur de saisir ses données d'identification.
- Appeler ou visiter la cible et se faire passer pour un utilisateur (par exemple, demander la réinitialisation d'un mot de passe) ou être en mesure d'accéder à des zones d'un site auxquelles l'attaquant n'aurait pas pu accéder auparavant (par exemple, se faire passer pour un ingénieur des services publics).
### Exploitation (**[MITRE Tactic TA0002](https://attack.mitre.org/tactics/TA0002/)**)

Cette phase de l'UKC décrit comment un attaquant tire parti des faiblesses ou des vulnérabilités présentes dans un système. L'UKC définit l'"exploitation" comme l'utilisation abusive de vulnérabilités pour exécuter du code. Par exemple :

- Téléchargement et exécution d'un reverse shell sur une application web.
- Interférer avec un script automatisé sur le système pour exécuter du code.
- Abuser de la vulnérabilité d'une application web pour exécuter du code sur le système sur lequel elle s'exécute.

### Persistence (**[MITRE Tactic TA0003](https://attack.mitre.org/tactics/TA0003/)**)

Cette phase de l'UKC est plutôt courte et simple. Plus précisément, cette phase de l'UKC décrit les techniques utilisées par un adversaire pour conserver l'accès à un système sur lequel il a pris pied. Par exemple :

- Création d'un service sur le système cible qui permettra à l'attaquant de reprendre l'accès.
- Ajout du système cible à un serveur de commande et de contrôle où les commandes peuvent être exécutées à distance à tout moment.
- Laisser d'autres formes de portes dérobées qui s'exécutent lorsqu'une certaine action se produit sur le système (par exemple, un shell inversé s'exécute lorsqu'un administrateur système se connecte).

### Defence Evasion (**[MITRE Tactic TA0005](https://attack.mitre.org/tactics/TA0005/)**)

La section "Evasion de la défense" de l'UKC est l'une des phases les plus utiles de l'UKC. Cette phase est spécifiquement utilisée pour comprendre les techniques utilisées par un adversaire pour échapper aux mesures défensives mises en place dans le système ou le réseau. Par exemple, il peut s'agir de

- Pare-feu d'application web.
- Pare-feu de réseau.
- Systèmes antivirus sur la machine cible.
- Systèmes de détection d'intrusion.

### Command & Control (**[MITRE Tactic TA0011](https://attack.mitre.org/tactics/TA0011/)**)

La phase "commandement et contrôle" de l'UKC combine les efforts déployés par l'adversaire au cours de la phase "armement" de l'UKC pour établir des communications entre l'adversaire et le système cible.

Un adversaire peut établir le commandement et le contrôle d'un système cible pour atteindre ses objectifs d'action. Par exemple, l'adversaire peut

- Exécuter des commandes.
- Voler des données, des identifiants et d'autres informations.
- Utiliser le serveur contrôlé pour pivoter vers d'autres systèmes sur le réseau.

### Pivoting (**[MITRE Tactic TA0008](https://attack.mitre.org/tactics/TA0008/)**)

Le "pivotage" est la technique utilisée par un adversaire pour atteindre d'autres systèmes au sein d'un réseau qui ne sont pas accessibles autrement (par exemple, ils ne sont pas exposés à l'internet). Il existe souvent de nombreux systèmes dans un réseau qui ne sont pas directement accessibles et qui contiennent souvent des données précieuses ou dont la sécurité est plus faible.

Par exemple, un adversaire peut accéder à un serveur web accessible au public pour attaquer d'autres systèmes qui se trouvent dans le même réseau (mais qui ne sont pas accessibles via l'internet).