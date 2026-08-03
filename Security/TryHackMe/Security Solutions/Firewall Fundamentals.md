---
created: "16-septembre-2025 - 16:40"
status: 
tags:
---

## What is the purpose of a firewall
---

Nous avons tous déjà vu des agents de sécurité devant les centres commerciaux, les banques, les restaurants et les maisons. Ces agents sont postés à l'entrée de ces lieux afin de contrôler les personnes qui y entrent ou en sortent. L'objectif de ce contrôle est de s'assurer que personne ne s'introduise sans autorisation. L'agent de sécurité agit comme un rempart entre son secteur et les visiteurs.

Chaque jour, un trafic important circule entre nos appareils numériques et l'Internet auquel ils sont connectés. Que se passerait-il si quelqu'un se faufilait dans ce trafic massif sans se faire prendre ? Nous aurions alors également besoin d'un agent de sécurité pour nos appareils numériques, capable de contrôler les données qui y entrent et en sortent. Cet agent de sécurité est ce que nous appelons un pare-feu (Firewall). Un pare-feu est conçu pour inspecter le trafic entrant et sortant d'un réseau ou d'un appareil numérique. L'objectif est le même que pour l'agent de sécurité posté à l'extérieur d'un bâtiment : ne laisser aucun visiteur non autorisé entrer dans un système ou un réseau. Vous donnez des instructions au pare-feu en lui fournissant des règles à appliquer pour contrôler tout le trafic. Tout ce qui entre ou sort de votre appareil ou de votre réseau passe d'abord par le pare-feu. Le pare-feu autorise ou refuse ce trafic en fonction des règles qu'il applique. La plupart des pare-feu actuels vont au-delà du filtrage basé sur des règles et offrent des fonctionnalités supplémentaires pour protéger votre appareil ou votre réseau du monde extérieur. Nous aborderons tous ces pare-feu et réaliserons des démonstrations pratiques en laboratoire sur certains d'entre eux. 

![[Pasted image 20250916164108.png]]

## Types of Firewalls
---

Le déploiement de pare-feu s'est généralisé dans les réseaux après que les organisations ont découvert leur capacité à filtrer le trafic nuisible de leurs systèmes et réseaux. Plusieurs types de pare-feu ont ensuite été introduits, chacun ayant un objectif unique. Il est également important de noter que différents types de pare-feu fonctionnent sur différentes couches du modèle OSI. Les pare-feu sont classés en plusieurs types.

Examinons quelques-uns des types de pare-feu les plus courants et leur rôle dans le modèle OSI.![[Pasted image 20250916164238.png]]
### Stateless Firewall (Pare-feu sans état)

Ce type de pare-feu fonctionne sur les couches 3 et 4 du modèle OSI et agit uniquement en filtrant les données selon des règles prédéfinies, sans tenir compte de l'état des connexions précédentes. Cela signifie qu'il compare chaque paquet aux règles, qu'il fasse partie ou non d'une connexion légitime. Il ne conserve aucune information sur l'état des connexions précédentes pour prendre des décisions concernant les paquets futurs. De ce fait, ces pare-feu peuvent traiter les paquets rapidement. Cependant, ils ne peuvent pas appliquer de politiques complexes aux données en fonction de leur relation avec les connexions précédentes. Supposons que le pare-feu refuse quelques paquets provenant d'une seule source en fonction de ses règles. Idéalement, il devrait rejeter tous les futurs paquets provenant de cette source, car les paquets précédents n'étaient pas conformes aux règles du pare-feu. Cependant, le pare-feu oublie systématiquement cette information, et les futurs paquets provenant de cette source seront traités comme nouveaux et à nouveau comparés à ses règles.

### Stateful Firewall (Pare-feu avec état)

Contrairement aux pare-feu sans état, ce type de pare-feu va au-delà du filtrage des paquets selon des règles prédéterminées. Il garde également trace des connexions précédentes et les stocke dans une table d'état. Cela ajoute une couche de sécurité supplémentaire en inspectant les paquets en fonction de leur historique de connexions. Les pare-feu avec état fonctionnent aux couches 3 et 4 du modèle OSI. Supposons que le pare-feu accepte quelques paquets provenant d'une adresse source en fonction de ses règles. Dans ce cas, il prendra note de cette connexion dans sa table d'état et autorisera automatiquement tous les futurs paquets pour cette connexion sans les inspecter individuellement. De même, les pare-feu avec état prennent note des connexions pour lesquelles ils refusent quelques paquets et, sur la base de ces informations, ils refusent tous les paquets suivants provenant de la même source.

### Proxy Firewall (Pare-feu proxy)

Le problème avec les pare-feu précédents était leur incapacité à inspecter le contenu d'un paquet. Les pare-feu proxy, ou passerelles au niveau des applications, agissent comme des intermédiaires entre le réseau privé et Internet et fonctionnent sur la couche 7 du modèle OSI. Ils inspectent également le contenu de tous les paquets. Les requêtes effectuées par les utilisateurs d'un réseau sont transmises par ce proxy après inspection et masquées avec leur propre adresse IP afin de garantir l'anonymat des adresses IP internes. Des politiques de filtrage de contenu peuvent être appliquées à ces pare-feu afin d'autoriser ou de refuser le trafic entrant et sortant en fonction de leur contenu.

### Next-Generation Firewall (NGFW) (Pare-feu nouvelle génération)

Il s'agit du type de pare-feu le plus avancé qui fonctionne de la couche 3 à la couche 7 du modèle OSI, offrant une inspection approfondie des paquets et d'autres fonctionnalités qui renforcent la sécurité du trafic réseau entrant et sortant. Il dispose d'un système de prévention des intrusions qui bloque les activités malveillantes en temps réel. Il offre une analyse heuristique en analysant les modèles d'attaques et en les bloquant instantanément avant qu'ils n'atteignent le réseau. Les NGFW ont des capacités de décryptage SSL/TLS, qui inspectent les paquets après les avoir décryptés et corréler les données avec les flux de renseignements sur les menaces afin de prendre des décisions efficaces.

### Characteristics

Le tableau ci-dessous répertorie les caractéristiques de chaque pare-feu, ce qui vous aidera à choisir le pare-feu le mieux adapté à différents cas d'utilisation.

| Firewalls                 | Characteristics                                                                                                                                                                                                                                 |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stateless firewalls       | - Filtrage de base<br>- Aucune trace des connexions précédentes<br>- Efficace pour les réseaux à haut débits                                                                                                                                    |
| Stateful firewalls        | - Reconnaît le trafic par modèles<br>- Des règles complexes peuvent être applicables<br>- Surveille les connexions réseaus                                                                                                                      |
| Proxy firewalls           | - Inspecte également les données contenues dans les paquets<br>- Offre des options de filtrage de contenu<br>- Offre un contrôle des applicationss                                                                                              |
| Next-generation firewalls | - Offrent une protection avancée contre les menaces<br>- Sont équipés d'un système de prévention des intrusions<br>- Identifient les anomalies à l'aide d'une analyse heuristique<br>- Décryptent et inspectent les paquets de données SSL/TLSs |


## Rules in Firewalls
---

Un pare-feu vous permet de contrôler le trafic de votre réseau. Bien qu'il filtre le trafic en fonction de ses règles intégrées, certaines règles personnalisées peuvent être définies pour différents réseaux. Par exemple, certains réseaux peuvent souhaiter bloquer tout le trafic SSH entrant. Cependant, votre réseau peut avoir besoin d'autoriser le trafic SSH provenant de quelques adresses IP spécifiques. Les règles vous permettent de configurer ces paramètres personnalisés pour le trafic entrant et sortant de votre réseau.

Les composants de base d'une règle de pare-feu sont décrits ci-dessous :

- **Source address** : adresse IP de la machine à l'origine du trafic.
- **Destination address** : adresse IP de la machine qui recevra les données.
- **Port** : numéro de port pour le trafic.
- **Protocol** : protocole utilisé pendant la communication.
- **Action** : définit l'action à entreprendre lors de l'identification d'un trafic de cette nature particulière.
- **Direction** : ce champ définit l'applicabilité de la règle au trafic entrant ou sortant.

### Types of Actions

Le composant « Action » d'une règle indique les mesures à prendre lorsqu'un paquet de données entre dans la catégorie de la règle définie. Les trois principales actions pouvant être appliquées à une règle sont expliquées ci-dessous.

#### Allow

L'action « Autoriser » d'une règle indique que le trafic défini dans la règle sera autorisé.

Par exemple, créons une règle avec une action autorisant tout le trafic sortant de notre réseau pour le port 80 (utilisé pour le trafic HTTP vers Internet).

|Action|Source|Destination|Protocol|Port|Direction|
|---|---|---|---|---|---|
|Allow|192.168.1.0/24|Any|TCP|80|Outbound|

#### Deny

L'action « Refuser » d'une règle signifie que le trafic défini dans la règle sera bloqué et non autorisé. Ces règles sont fondamentales pour permettre à l'équipe de sécurité de refuser le trafic provenant d'adresses IP malveillantes et de créer davantage de règles afin de réduire la surface d'attaque du réseau.

Par exemple, créons une règle avec une action visant à refuser tout le trafic entrant sur le port 22 (utilisé pour se connecter à distance à une machine via SSH) de notre serveur critique.

|Action|Source|Destination|Protocol|Port|Direction|
|---|---|---|---|---|---|
|Deny|Any|192.168.1.0/24|TCP|22|Inbound|

#### Forward

L'action « Forward » redirige le trafic vers un autre segment de réseau à l'aide des règles de transfert créées sur les pare-feu. Cela s'applique aux pare-feu qui fournissent une fonctionnalité de routage et agissent comme des passerelles entre différents segments de réseau.

Par exemple, créons une règle avec une action visant à transférer tout le trafic entrant sur le port 80 (utilisé pour le trafic HTTP) vers le serveur web ``192.168.1.8``.

|Action|Source|Destination|Protocol|Port|Direction|
|---|---|---|---|---|---|
|Forward|Any|192.168.1.8|TCP|80|Inbound|

### Directionality of Rules

Les pare-feu ont différentes catégories de règles, chacune étant classée en fonction de la direction du trafic sur laquelle les règles sont créées. Examinons chacune de ces directions.

![](https://tryhackme-images.s3.amazonaws.com/user-uploads/6645aa8c024f7893371eb7ac/room-content/6645aa8c024f7893371eb7ac-1725970029903.svg)

#### Inbound Rules

Ces règles sont classées comme règles entrantes lorsqu'elles sont destinées à s'appliquer uniquement au trafic entrant. Par exemple, vous pouvez autoriser le trafic HTTP entrant (port 80) sur votre serveur Web.

#### Outbound Rules

Ces règles concernent uniquement le trafic sortant. Par exemple, bloquer tout le trafic SMTP sortant (port 25) de tous les appareils à l'exception du serveur de messagerie.

#### Forward Rules

Les règles de transfert sont créées pour transférer un trafic spécifique au sein du réseau. Par exemple, une règle de transfert peut être créée pour transférer le trafic HTTP entrant (port 80) vers le serveur Web situé dans votre réseau.


## Windows Defender Firewall
---

Windows Defender est un pare-feu intégré introduit par Microsoft dans le système d'exploitation Windows. Ce pare-feu contient toutes les fonctionnalités de base permettant de créer, d'autoriser ou de refuser des programmes spécifiques ou de créer des règles personnalisées. Cette tâche est conçue pour couvrir certains des composants essentiels du pare-feu Windows Defender, que vous pouvez utiliser pour restreindre le trafic réseau entrant et sortant de votre système. Pour ouvrir ce pare-feu, vous devez ouvrir la recherche Windows et taper « Pare-feu Windows Defender ».

La page d'accueil du pare-feu Windows Defender affiche les « Profils réseau » et les options disponibles. Il s'agit du tableau de bord principal qui regroupe toutes les options du pare-feu.

![[Pasted image 20250917113322.png]]

### Network Profiles

Deux profils réseau sont disponibles. Le pare-feu Windows détermine votre réseau actuel en fonction de la reconnaissance de l'emplacement réseau (NLA) et applique les paramètres de pare-feu de ce profil pour vous. Nous pouvons avoir des paramètres de pare-feu différents pour chacun d'entre eux.

1. **Réseaux privés** : cela inclut les configurations de pare-feu à appliquer lorsque vous êtes connecté à votre réseau domestique.
2. **Réseaux invités ou publics** : cela inclut les configurations de pare-feu à appliquer lorsque vous êtes connecté à un réseau public ou non fiable, comme ceux des cafés, restaurants ou autres lieux similaires. Par exemple, lorsque vous vous connectez à des réseaux publics, vous pouvez configurer les paramètres du pare-feu pour bloquer toutes les connexions réseau entrantes et n'autoriser que certaines connexions sortantes qui vous sont indispensables. Ces paramètres s'appliqueront au profil de réseau public et ne seront pas mis en œuvre lorsque vous serez connecté à votre réseau domestique privé.

Pour autoriser/interdire une application dans l'un de vos profils réseau, cliquez sur l'option (surlignée en 1 dans la capture d'écran). Vous serez redirigé vers la page répertoriant toutes les applications et fonctionnalités installées sur votre système. Vous pouvez cocher celles que vous souhaitez autoriser dans l'un de vos profils réseau ou décocher celles qui ne sont pas nécessaires. Le pare-feu Windows Defender est activé par défaut. Cependant, si vous souhaitez l'activer/le désactiver, vous pouvez cliquer sur l'option (surlignée en 2 dans la capture d'écran). Vous serez alors redirigé vers les paramètres de vos deux profils réseau. Plutôt que de le désactiver complètement, ce que Microsoft ne recommande pas, vous pouvez également bloquer toutes les connexions entrantes. Vous pouvez également cliquer sur « Restaurer les paramètres par défaut » (indiqué par le numéro 3 sur la capture d'écran) à partir du tableau de bord principal à tout moment pour restaurer tous les paramètres par défaut du pare-feu.

![[Pasted image 20250917113449.png]]

### Custom Rules

Le pare-feu Windows Defender vous permet également de créer des règles personnalisées pour votre réseau afin d'autoriser ou d'interdire certains types de trafic selon vos besoins. Créons une règle personnalisée pour bloquer tout le trafic sortant sur HTTP (port 80) ou HTTPS (port 443). Après avoir créé cette règle, nous ne pourrons plus naviguer sur aucun site web sur Internet, car les sites web fonctionnent sur les ports 80 ou 443, que nous allons bloquer.

Pour créer une règle personnalisée, sélectionnez « Paramètres avancés » parmi les options disponibles dans le tableau de bord principal. Cela ouvrira un nouvel onglet dans lequel vous pourrez créer vos propres règles.

![[Pasted image 20250917113627.png]]

Vous pouvez voir les options disponibles pour créer des règles entrantes et sortantes.

![[Pasted image 20250917113645.png]]

Créons une règle sortante pour bloquer tout notre trafic HTTP et HTTPS sortant. Pour cela, cliquez sur l'option Règles sortantes à gauche, puis sur Nouvelle règle à droite. L'assistant de création de règle s'ouvre. À la première étape, sélectionnez l'option Personnalisée et cliquez sur Suivant.

![[Pasted image 20250917113707.png]]

Dans la deuxième étape, sélectionnez Tous les programmes dans l'option suivante et appuyez sur Suivant. Vous serez invité à sélectionner le type de protocole dans la troisième étape. Sélectionnez le type de protocole « TCP », conservez le port local tel quel et modifiez le port distant en sélectionnant « Ports spécifiques » dans le menu déroulant. Saisissez les numéros de port dans le champ ci-dessous (dans notre cas, 80,443). Cliquez ensuite sur Suivant.

**Remarque** : séparez les numéros de port par des virgules et ne laissez pas d'espace entre eux.

![[Pasted image 20250917113742.png]]

Dans l'onglet Portée, conservez les adresses IP locales et distantes telles quelles et appuyez sur le bouton Suivant. Dans l'onglet Action, activez l'option Bloquer la connexion et appuyez sur Suivant.

![[Pasted image 20250917113800.png]]

Dans l'onglet **Profil**, nous conservons toutes les cases cochées pour les profils réseau. Enfin, la dernière étape consiste à donner un nom à votre règle et à ajouter une description facultative, puis à cliquer sur le bouton Terminer.

Nous pouvons voir que notre règle figure dans les règles sortantes disponibles.

![[Pasted image 20250917113828.png]]


## Linux iptables Firewall
---

Précedemment, nous avons abordé le pare-feu intégré disponible dans le système d'exploitation Windows. Que faire si vous êtes un utilisateur Linux ? Vous avez tout de même besoin de contrôler votre trafic réseau. Linux offre également la fonctionnalité d'un pare-feu intégré. Plusieurs options de pare-feu sont disponibles ici. Passons brièvement en revue la plupart d'entre elles et explorons l'une d'elles en détail.

### Netfilter

Netfilter est le framework intégré au système d'exploitation Linux qui offre des fonctionnalités de pare-feu essentielles, notamment le filtrage de paquets, le NAT et le suivi des connexions. Ce framework sert de base à divers utilitaires de pare-feu disponibles sous Linux pour contrôler le trafic réseau. Voici quelques utilitaires de pare-feu courants qui utilisent ce framework :

- **iptables** : il s'agit de l'utilitaire le plus largement utilisé dans de nombreuses distributions Linux. Il utilise le framework Netfilter qui offre diverses fonctionnalités pour contrôler le trafic réseau.
- **nftables** : il s'agit du successeur de l'utilitaire « iptables », avec des capacités améliorées de filtrage des paquets et de NAT. Il est également basé sur le framework Netfilter.
- **firewalld** : cet utilitaire fonctionne également sur le framework Netfilter et dispose d'ensembles de règles prédéfinis. Il fonctionne différemment des autres et est livré avec différentes configurations de zones réseau pré-intégrées.

### ufw

ufw (Uncomplicated Firewall), comme son nom l'indique, élimine les complications liées à la création de règles dans une syntaxe complexe dans « iptables » (ou son successeur) en vous offrant une interface plus simple. Il est plus adapté aux débutants. En gros, quelles que soient les règles dont vous avez besoin dans « iptables », vous pouvez les définir à l'aide de quelques commandes simples via ufw, qui configurera ensuite les règles souhaitées dans « iptables ». Voyons ci-dessous quelques commandes ufw de base.

Pour vérifier l'état du pare-feu, vous pouvez utiliser la commande suivante :
- `sudo ufw status`
Pour activer/désactiver le pare-feu, vous pouvez utiliser les commandes suivante:
- `sudo ufw enable` / `sudo ufw disable`

Vous trouverez ci-dessous une règle créée pour autoriser toutes les connexions sortantes à partir d'une machine Linux. La valeur par défaut dans la commande signifie que nous définissons cette politique comme une politique par défaut autorisant tout le trafic sortant, sauf si nous définissons une restriction de trafic sortant sur une application spécifique dans une règle distincte. Vous pouvez également créer une règle pour autoriser/refuser le trafic entrant sur votre machine en remplaçant « **outgoing** » par « **incoming** » dans la commande suivante :
- `sudo ufw default allow outgoing`

Vous pouvez refuser le trafic entrant sur n'importe quel port de votre système. Supposons que nous souhaitions bloquer le trafic SSH entrant. Nous pouvons y parvenir à l'aide de la commande `ufw deny 22/tcp`. Comme vous pouvez le constater, nous avons d'abord spécifié l'action, dans ce cas « **deny** » (refuser) ; ensuite, nous avons spécifié le port et le protocole de transport, à savoir le port TCP 22, ou simplement **22/tcp**.

Pour répertorier toutes les règles actives dans un ordre numéroté, vous pouvez utiliser la commande suivante :
- `sudo ufw status numbered`
Pour effacer une règle, executer la commande suivante avec le numéro de la règle à effacer:
- `sudo ufw delete "ruleNumber"`
---
Ces différents utilitaires peuvent être utilisés pour gérer Netfilter. Le choix de l'utilitaire adapté au système d'exploitation Linux dépend de plusieurs facteurs, tels que votre familiarité avec le système d'exploitation et vos besoins. Vous pouvez tester vos connaissances des pare-feu Linux en créant certaines règles définies dans cette tâche et en les testant pour vous assurer qu'elles fonctionnent comme prévu.