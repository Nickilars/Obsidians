---
created: "17-septembre-2025 - 11:59"
status: 
tags:
---

## What is an IDS
---

Précédemment, dans "Introduction to Firewalls", nous avons étudié le rôle d'un pare-feu, une solution de sécurité généralement déployée à la périphérie d'un réseau pour protéger son trafic entrant et sortant. Le pare-feu vérifie le trafic lorsqu'une connexion est sur le point d'être établie et la refuse si elle enfreint les règles du pare-feu. Cependant, il devrait exister un certain niveau de sécurité permettant de détecter les activités de la connexion qui a traversé le pare-feu et qui a déjà eu lieu. Ainsi, si un pirate parvient à contourner un pare-feu via une connexion d'apparence légitime et effectue ensuite des activités malveillantes à l'intérieur du réseau, il devrait y avoir un moyen de le détecter à temps. À cette fin, nous disposons d'une solution de sécurité à l'intérieur du réseau. Cette solution est connue sous le nom de système de détection d'intrusion (IDS).

Prenons l'exemple de la sécurité d'un bâtiment. Un pare-feu agit comme un gardien, contrôlant les personnes qui entrent et sortent. Il existe toujours un risque qu'un individu malveillant parvienne à s'introduire dans le bâtiment et à y mener des activités malveillantes. Il a échappé au contrôle à l'entrée, mais que se passe-t-il si nous le rattrapons après qu'il soit entré ? Cela est possible grâce aux caméras de surveillance présentes dans tout le bâtiment. L'IDS joue le rôle de caméra de surveillance. Il est installé dans un coin, surveille le trafic réseau en fonction de sa signature et de ses détections basées sur les anomalies, et détecte tout trafic anormal sortant ou entrant dans le réseau. À chaque détection, une alerte est générée à l'intention des administrateurs de sécurité. L'IDS n'agit pas sur ces détections ; il se contente d'informer les administrateurs de sécurité de l'activité malveillante.

## Types of IDS
---

Les IDS peuvent être classés différemment en fonction de certains facteurs. La classification principale d'un IDS dépend de ses modes de déploiement et de détection.

### Deployment Modes

Les IDS peuvent être déployé des manières suivantes:

- **Host Intrusion Detection System (HIDS** : les solutions IDS basées sur l'hôte sont installées individuellement sur les hôtes et sont uniquement chargées de détecter les menaces de sécurité potentielles associées à cet hôte particulier. Elles offrent une visibilité détaillée des activités de l'hôte. Cependant, les systèmes de détection d'intrusion sur l'hôte peuvent être difficiles à gérer dans les grands réseaux, car ils sont gourmands en ressources et nécessitent une gestion sur chaque hôte.

- **Network Intrusion Detection System (NIDS)**) : les solutions IDS basées sur le réseau sont essentielles pour détecter les activités potentiellement malveillantes au sein de l'ensemble du réseau, indépendamment des hôtes spécifiques. Elles surveillent le trafic réseau de tous les hôtes concernés afin de détecter les activités suspectes. Elles offrent une vue centralisée de toutes les détections au sein de l'ensemble du réseau.
![[Pasted image 20250917122411.png]]

### Detection Modes

- **Signature-Based IDS** : De nombreuses attaques ont lieu chaque jour. Chaque attaque a son propre schéma, appelé signature. Ces signatures sont conservées par l'IDS dans ses bases de données afin que, si la même attaque se produit à l'avenir, elle soit détectée par sa signature et signalée aux administrateurs de sécurité pour qu'ils prennent les mesures nécessaires. Plus la base de données de signatures de l'IDS est solide, plus il détectera efficacement les menaces connues. Cependant, l'IDS basé sur les signatures n'est pas en mesure de détecter les attaques zero-day. Les attaques zero-day n'ont pas de signatures (modèles) antérieures et ne sont pas enregistrées dans les bases de données de l'IDS. Par conséquent, l'IDS basé sur les signatures ne peut détecter que les attaques qui se sont déjà produites et dont les signatures (modèles) sont enregistrées dans la base de données. Dans les tâches à venir, nous explorerons un IDS basé sur les signatures appelé Snort.

- **Anomaly-Based IDS** : ce type d'IDS apprend d'abord le comportement normal (référence) du réseau ou du système et effectue des détections en cas d'écart par rapport au comportement normal. Les IDS basés sur les anomalies peuvent également détecter les attaques zero-day, car ils ne s'appuient pas sur les signatures disponibles pour les détections, mais détectent les anomalies au sein du réseau ou du système en comparant l'état actuel au comportement normal (référence). Cependant, ce type d'IDS peut générer beaucoup de faux positifs (en marquant des activités bénignes comme malveillantes) car la nature de la plupart des programmes légitimes correspond à celle des programmes malveillants. Les IDS basés sur les anomalies les marqueraient comme malveillants et considéreraient tout comportement inhabituel comme malveillant. Nous pouvons également réduire les faux positifs générés par les IDS basés sur les anomalies en les ajustant (en définissant manuellement le comportement normal dans l'IDS).

- **Hybrid IDS** : un IDS hybride combine les méthodes de détection des IDS basés sur les signatures et des IDS basés sur les anomalies afin de tirer parti des atouts de chaque approche. Certaines menaces connues peuvent déjà avoir des signatures dans la base de données de l'IDS ; dans ce cas, l'IDS hybride utiliserait la technique de détection de l'IDS basé sur les signatures. S'il rencontre une nouvelle menace, il peut tirer parti de la méthode de détection de l'IDS basé sur les anomalies.intrusion.


## IDS Example: Snort
---

<mark style="background: #FF5582A6;">Snort</mark> est l'une des solutions IDS open source les plus utilisées, développée en 1998. Elle utilise des détections basées sur les signatures et les anomalies pour identifier les menaces connues. Celles-ci sont définies dans les fichiers de règles de l'outil Snort. Plusieurs fichiers de règles intégrés sont préinstallés dans le package de cet outil. Ces fichiers de règles intégrés contiennent une variété de modèles d'attaques connus. Les règles intégrées de Snort peuvent détecter pour vous une grande partie du trafic malveillant. Cependant, vous pouvez configurer Snort pour détecter des types spécifiques de trafic réseau qui ne sont pas couverts par les fichiers de règles par défaut. Vous pouvez créer des règles personnalisées en fonction de vos besoins pour détecter un trafic spécifique. Vous pouvez également désactiver toute règle de détection intégrée si elle ne signale pas de trafic nuisible pour votre système ou votre réseau et définir à la place des règles personnalisées. Dans la tâche suivante, nous explorerons les règles intégrées et créerons des règles personnalisées pour détecter un trafic spécifique.

### Modes of Snort

![[Pasted image 20250917123101.png]]

| Mode                                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Use Case                                                                                                                                                                                                                                                                                 |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Packet sniffer mode                     | Ce mode lit et affiche les paquets réseau sans effectuer aucune analyse sur ceux-ci. Le mode renifleur de paquets de Snort n'est pas directement lié aux capacités IDS, mais il peut être utile pour la surveillance et le dépannage du réseau. Dans certains cas, les administrateurs système peuvent avoir besoin de lire le flux de trafic sans effectuer de détection afin de diagnostiquer des problèmes spécifiques. Dans ce cas, ils peuvent utiliser le mode renifleur de paquets de Snort. Ce mode vous permet d'afficher le trafic réseau sur la console ou même de l'exporter dans un fichier.                                                                                     | L'équipe réseau constate certains problèmes de performances réseau. Pour diagnostiquer le problème, elle a besoin d'informations détaillées sur le trafic réseau. À cette fin, elle peut utiliser le mode renifleur de paquets de Snort.<br>                                             |
| Packet logging mode                     | Snort détecte le trafic réseau en temps réel et affiche les détections sous forme d'alertes sur la console afin que les administrateurs de sécurité puissent prendre les mesures nécessaires. Cependant, dans certains cas, le trafic réseau doit être enregistré pour être analysé ultérieurement. Le mode d'enregistrement des paquets de Snort vous permet d'enregistrer le trafic réseau sous forme de fichier PCAP (format standard de capture de paquets). Cela inclut tout le trafic réseau et toutes les détections qui en découlent. Les enquêteurs judiciaires peuvent utiliser ces fichiers journaux Snort pour effectuer l'analyse des causes profondes des attaques précédentes. | L'équipe de sécurité doit lancer une enquête judiciaire sur une attaque réseau. Elle aura besoin des journaux de trafic pour effectuer l'analyse des causes profondes. Les journaux de trafic réseau enregistrés via le mode de journalisation des paquets de Snort peuvent l'aider.<br> |
| Network Intrusion Detection System mode | Le mode NIDS de Snort est le mode principal qui surveille le trafic réseau en temps réel et applique ses fichiers de règles pour identifier toute correspondance avec les modèles d'attaque connus stockés sous forme de signatures. En cas de correspondance, il génère une alerte. Ce mode fournit la fonctionnalité principale d'une solution IDS.                                                                                                                                                                                                                                                                                                                                         | L'équipe de sécurité doit surveiller de manière proactive son réseau ou ses systèmes afin de détecter les menaces potentielles. Elle peut pour cela tirer parti du mode NIDS de Snort.<br>                                                                                               |


## Snort Usage
---

Lors de l'installation de Snort, vous devez fournir votre interface réseau et votre plage. Vous pouvez exécuter Snort normalement, auquel cas il ne capture que le trafic destiné à votre hôte. Cependant, si vous souhaitez utiliser Snort pour capturer et détecter les intrusions sur l'ensemble de votre réseau, vous devez activer le mode promiscuous de l'interface réseau de votre hôte. 

Snort dispose de fichiers de règles intégrés, d'un fichier de configuration et d'autres fichiers. Ceux-ci sont stockés dans le répertoire /etc/snort. Le fichier clé de Snort est son fichier de configuration snort.conf, dans lequel vous pouvez spécifier les fichiers de règles à activer, la plage réseau à surveiller et d'autres paramètres. Les fichiers de règles sont stockés dans le dossier rules. Utilisons la commande ls pour lister tous les fichiers et dossiers présents dans le répertoire principal de Snort :
- `ls /etc/snort`

### Rule Format

Voyons maintenant comment les règles sont créées dans Snort. Il existe une manière spécifique de rédiger les règles. Voici un exemple de règle qui détecterait les paquets ICMP (généralement utilisés lorsque vous effectuez un ping vers un hôte) provenant de n'importe quelle adresse IP et de n'importe quel port et atteignant le réseau domestique (la plage réseau est définie dans le fichier de configuration de Snort) vers n'importe quel port. Une fois ce trafic détecté, il génère des alertes « Ping détecté ».
![[Pasted image 20250917123742.png]]

- **Action** : spécifie l'action à entreprendre lorsque la règle se déclenche. Dans ce cas, l'action consiste à « alerter » lorsque le trafic correspond à cette règle.

- **Protocole** : fait référence au protocole qui correspond à cette règle. Dans ce cas, nous utilisons le protocole « **ICMP** », qui est utilisé lorsque nous effectuons un ping vers un hôte.

 - **Source port** : cela détermine l'adresse IP d'où provient le trafic. Comme nous voulons détecter le trafic provenant de n'importe quelle adresse IP source, nous avons défini cette option sur « **any** ».

- **Port source** : cela détermine le port d'où provient le trafic. Comme nous voulons détecter le trafic provenant de n'importe quel port source, nous avons défini cette option sur « **any** ».

- **Destination IP** : elle spécifie l'IP de destination vers laquelle le trafic correspondant est acheminé ; elle génère l'alerte. Dans ce cas, nous avons utilisé « **$HOME_NET** ». Il s'agit d'une variable dont nous avons défini la valeur comme étant la plage de notre réseau entier dans le fichier de configuration de Snort.

- **Destination IP** : il spécifie le port vers lequel le trafic serait acheminé. Comme nous voulons détecter le trafic vers n'importe quel port, nous l'avons défini comme « **any** ».
- **Rule metadata** : chaque règle comporte des métadonnées. Celles-ci sont définies à la fin de la règle, entre parenthèses. Elles se composent des éléments suivants :
	- **Message (msg):** Ceci décrit le message qui s'affiche lorsque la règle concernée se déclenche. Le message doit indiquer le type d'activité détecté. Dans ce cas, nous avons utilisé « Ping détecté ».
    
	- **Signature ID (sid):** Chaque règle possède un identifiant unique qui la différencie des autres règles. Cet identifiant est appelé « signature ID » (sid). Dans ce cas, nous avons défini le sid sur « 10001 ».
    
	- **Rule revision (rev):** Cela définit le numéro de révision de la règle. Chaque fois que la règle est modifiée, son numéro de révision est incrémenté. Cela permet de suivre les modifications apportées à n'importe quelle règle.

### Rule Creation

Collons l'exemple de règle expliqué ci-dessus dans le fichier personnalisé « local.rules » du répertoire des règles Snort.

Tout d'abord, ouvrez le fichier « local.rules » dans un éditeur de texte :

`nano /etc/snort/rules/local.rules`

Maintenant, ajoutez la règle suivante après les règles déjà présentes dans le fichier :

`alert icmp any any -> 127.0.0.1 any (msg:"Loopback Ping Detected"; sid:10003; rev:1;)`

Une fois que vous avez modifié le fichier, appuyez sur « ctrl+x » et vous serez invité à appuyer sur « y » si vous souhaitez enregistrer les modifications. Appuyez sur « y » pour enregistrer les modifications.

### Rule Testing

Commençons par lancer l'outil snort afin de détecter toute intrusion définie dans le fichier de règles. Pour cela, nous devons exécuter la commande suivante avec les privilèges sudo dans notre console :

`sudo snort -q -l /var/log/snort -i lo -A console -c /etc/snort/snort.conf`

**Remarque** : si votre interface de bouclage ne s'appelle pas « lo », remplacez-la par le nom correct de l'interface.

Comme cette règle est conçue pour nous alerter de tout paquet ICMP envoyé à notre adresse de bouclage, essayons d'envoyer une commande ping à notre adresse de bouclage pour voir si notre règle fonctionne :

`ping 127.0.0.1`

La capture d'écran ci-dessous montre l'alerte « Loopback Ping Detected » générée par Snort lorsque nous effectuons un ping sur l'adresse IP de bouclage de notre hôte. Cela signifie que notre règle fonctionne correctement.

![[Pasted image 20250917130541.png]]


### Running Snort on PCAP Files

Nous avons vu comment Snort peut être utilisé pour détecter les intrusions dans le trafic en temps réel. Cependant, vous pouvez parfois être confronté à un scénario dans lequel vous disposez d'un historique du trafic réseau enregistré dans un fichier et où vous devez mener une enquête approfondie pour déterminer s'il existe des signes d'intrusion dans ce trafic. Ce trafic est généralement enregistré au format standard de capture de paquets « PCAP ». Snort est également équipé pour effectuer des détections sur ces fichiers PCAP contenant l'historique du trafic réseau.

![[Pasted image 20250917130649.png]]

La commande suivante avec les privilèges sudo peut être utilisée pour effectuer cette action :

`sudo snort -q -l /var/log/snort -r Task.pcap -A console -c /etc/snort/snort.conf`

**Remarque** : remplacez « Task.pcap » par le chemin d'accès à votre fichier PCAP à analyser.