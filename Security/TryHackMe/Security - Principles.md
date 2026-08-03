---
created: 18-septembre-2025 - 13:23
status:
tags:
---

## Introduction
---

La sécurité est devenue un mot à la mode ; toutes les entreprises veulent affirmer que leurs produits ou services sont sécurisés. Mais est-ce vraiment le cas ?

Avant d'aborder les différents principes de sécurité, il est essentiel de connaître l'adversaire contre lequel nous protégeons nos actifs. Essayez-vous d'empêcher un enfant en bas âge d'accéder à votre ordinateur portable ? Ou essayez-vous de protéger un ordinateur portable contenant des conceptions techniques valant des millions de dollars ? Il serait absurde d'utiliser les mêmes mécanismes de protection contre les enfants en bas âge et les acteurs de l'espionnage industriel. Par conséquent, il est indispensable de connaître notre adversaire afin de pouvoir étudier ses attaques et commencer à mettre en œuvre les contrôles de sécurité appropriés.

Il est impossible d'atteindre une sécurité parfaite ; aucune solution n'est sûre à 100 %. C'est pourquoi nous essayons d'améliorer notre posture de sécurité afin de compliquer l'accès à nos adversaires.

L'objectif de cette salle est le suivant :

- Expliquer les fonctions de sécurité : confidentialité, intégrité et disponibilité (Confidentiality, Integrity and Availability - CIA).
- Présenter le contraire de la triade de sécurité CIA : divulgation, altération et destruction/déni (Disclosure, Alteration, and Destruction/Denial - DAD).
- Présenter les concepts fondamentaux des modèles de sécurité, tels que le modèle Bell-LaPadula.
- Expliquer les principes de sécurité tels que Defence-in-Depth, Zero Trust, and Trust but Verify.
- Présenter la norme ISO/IEC 19249.
- Expliquer la différence entre vulnérabilité, menace et risque.

## CIA
---

![[Pasted image 20250918132556.png]]
Avant de pouvoir qualifier quelque chose de sécurisé, nous devons mieux comprendre ce qui constitue la sécurité. Lorsque vous souhaitez évaluer la sécurité d'un système, vous devez réfléchir en termes de triade de sécurité : confidentialité, intégrité et disponibilité (CIA).

- **Confidentiality** (confidentialité) garantit que seules les personnes ou les destinataires prévus peuvent accéder aux données.
- **Integrity** (intégrité) vise à garantir que les données ne peuvent pas être modifiées ; de plus, nous pouvons détecter toute modification si elle se produit.
- **Availability** (disponibilité) vise à garantir que le système ou le service est disponible en cas de besoin.

---

Examinons la triade de sécurité de la CIA dans le cas d'une commande en ligne :

- **Confidentialité** : lorsque vous effectuez des achats en ligne, vous vous attendez à ce que votre numéro de carte de crédit ne soit divulgué qu'à l'entité qui traite le paiement. Si vous craignez que les informations relatives à votre carte de crédit soient divulguées à une partie non fiable, vous renoncerez très probablement à poursuivre la transaction. De plus, si une violation de données entraîne la divulgation d'informations personnelles identifiables, y compris les cartes de crédit, l'entreprise subira d'énormes pertes à plusieurs niveaux.

- **Intégrité** : après avoir rempli votre commande, si un intrus peut modifier l'adresse de livraison que vous avez indiquée, le colis sera envoyé à quelqu'un d'autre. Sans intégrité des données, vous pourriez être très réticent à passer votre commande auprès de ce vendeur.

- **Disponibilité** : pour passer votre commande en ligne, vous devez soit parcourir le site web du magasin, soit utiliser son application officielle. Si le service n'est pas disponible, vous ne pourrez pas parcourir les produits ni passer de commande. Si vous continuez à rencontrer de tels problèmes techniques, vous finirez peut-être par abandonner et chercher une autre boutique en ligne.

---

Examinons la CIA dans le contexte des dossiers médicaux des patients et des systèmes connexes :

- **Confidentialité** : selon diverses lois en vigueur dans les pays modernes, les prestataires de soins de santé doivent garantir et préserver la confidentialité des dossiers médicaux. Par conséquent, les prestataires de soins de santé peuvent être tenus légalement responsables s'ils divulguent illégalement les dossiers médicaux de leurs patients.

- **Intégrité** : si un dossier médical est modifié accidentellement ou malicieusement, cela peut entraîner l'administration d'un traitement inapproprié, qui peut à son tour mettre la vie du patient en danger. Par conséquent, le système serait inutile et potentiellement dangereux s'il ne garantissait pas l'intégrité des dossiers médicaux.

- **Disponibilité** : lorsqu'un patient se rend dans une clinique pour un suivi médical, le système doit être disponible. Un système indisponible empêcherait le médecin d'accéder au dossier du patient et, par conséquent, de savoir si les symptômes actuels sont liés aux antécédents médicaux du patient. Cette situation peut rendre le diagnostic médical plus difficile et plus sujet à erreur.

### Beyond CIA

Au-delà de la triade de sécurité de la CIA, nous pouvons également envisager :

- L'**authenticité** : authentique signifie non frauduleux ou non contrefait. L'authenticité consiste à garantir que le document/fichier/les données proviennent bien de la source revendiquée.
- **La non-répudiation** : répudier signifie refuser de reconnaître la validité de quelque chose. La non-répudiation garantit que la source d'origine ne peut pas nier être à l'origine d'un document/fichier/donnée particulier. Cette caractéristique est indispensable dans divers domaines, tels que les achats, le diagnostic des patients et les opérations bancaires.

Ces deux exigences sont étroitement liées. Il est indispensable de pouvoir distinguer les fichiers ou les commandes authentiques des faux. De plus, il est essentiel de s'assurer que l'autre partie ne peut pas nier être à l'origine du document pour que de nombreux systèmes puissent être utilisés.

Dans le domaine des achats en ligne, selon votre activité, vous pouvez tolérer la livraison d'un t-shirt contre remboursement et découvrir plus tard que le destinataire n'a jamais passé une telle commande. Cependant, aucune entreprise ne peut tolérer l'expédition de 1 000 voitures pour découvrir ensuite que la commande est fausse. Dans l'exemple d'une commande d'achat, vous voulez confirmer que le client en question a bien passé cette commande ; c'est ce qu'on appelle l'authenticité. De plus, vous voulez vous assurer qu'il ne puisse pas nier avoir passé cette commande ; c'est ce qu'on appelle la non-répudiation.

En tant qu'entreprise, si vous recevez une commande de 1 000 voitures, vous devez vous assurer de l'authenticité de cette commande ; de plus, la source ne doit pas pouvoir nier avoir passé une telle commande. Sans authenticité et non-répudiation, l'activité ne peut être menée à bien.

### Parkerian Hexad

En 1998, Donn Parker a proposé le Parkerian Hexad, un ensemble de six éléments de sécurité. Il s'agit des éléments suivants :

1. Availability (Disponibilité)
2. Utility (Utilité)
3. Integrity (Intégrité)
4. Authenticity (Authenticité)
5. Confidentiality (Confidentialité)
6. Possession (Possession)

Nous avons déjà abordé quatre des six éléments ci-dessus. Passons maintenant aux deux éléments restants :

- **Utilité** : l'utilité se concentre sur l'utilité des informations. Par exemple, un utilisateur peut avoir perdu la clé de déchiffrement permettant d'accéder à un ordinateur portable dont le stockage est chiffré. Bien que l'utilisateur dispose toujours de l'ordinateur portable et que son ou ses disques soient intacts, il ne peut pas y accéder. En d'autres termes, bien qu'elles soient toujours disponibles, les informations se présentent sous une forme qui n'est pas utile, c'est-à-dire sans utilité.
- **Possession** : cet élément de sécurité exige que nous protégions les informations contre toute prise, copie ou contrôle non autorisé. Par exemple, un adversaire pourrait s'emparer d'un disque de sauvegarde, ce qui signifie que nous perdons la possession des informations tant qu'il détient le disque. L'adversaire pourrait également réussir à crypter nos données à l'aide d'un ransomware, ce qui entraînerait également la perte de la possession des données.

## DAD
---
![[Pasted image 20250918134802.png]]
La sécurité d'un système peut être compromise de plusieurs façons. Cela peut se faire par la divulgation de données secrètes, la modification de données ou la destruction de données.

- **Disclosure** (divulgation) est le contraire de la confidentialité. En d'autres termes, la divulgation de données confidentielles constituerait une atteinte à la confidentialité.
- **Disclosure** (altération) est le contraire de l'intégrité. Par exemple, l'intégrité d'un chèque est indispensable.
- **Destruction/Denial** (destruction/le déni) est le contraire de la disponibilité.

Le contraire de la triade CIA serait la triade DAD : divulgation, altération et destruction.

---

Prenons l'exemple précédent des dossiers médicaux des patients et des systèmes associés :

- **Divulgation** : comme dans la plupart des pays modernes, les prestataires de soins de santé doivent préserver la confidentialité des dossiers médicaux. Par conséquent, si un pirate parvient à voler certains de ces dossiers médicaux et à les publier en ligne afin qu'ils soient accessibles au public, le prestataire de soins de santé subira une perte due à cette attaque par divulgation de données.
- **Altération** : imaginez la gravité de la situation si le pirate parvient à modifier les dossiers médicaux des patients. Cette attaque par altération pourrait entraîner l'administration d'un traitement inapproprié et, par conséquent, mettre des vies en danger.
- **Destruction/refus d'accès** : imaginez le cas d'un établissement médical entièrement dématérialisé. Si un pirate parvient à rendre les systèmes de bases de données indisponibles, l'établissement ne pourra plus fonctionner correctement. Il pourra temporairement revenir au papier, mais les dossiers des patients ne seront pas disponibles. Cette attaque par déni paralyserait l'ensemble de l'établissement.

Il est extrêmement important de se protéger contre la divulgation, l'altération et la destruction/le déni. Cette protection équivaut à s'efforcer de maintenir la confidentialité, l'intégrité et la disponibilité.

---

Protéger la confidentialité et l'intégrité à l'extrême peut restreindre la disponibilité, et augmenter la disponibilité à l'extrême peut entraîner une perte de confidentialité et d'intégrité. Une bonne mise en œuvre des principes de sécurité nécessite un équilibre entre ces trois éléments.

## Fundamental Concepts of Security Models
---

Nous avons appris que la triade de la sécurité est représentée par la confidentialité, l'intégrité et la disponibilité (CIA). On pourrait se demander comment créer un système qui garantit une ou plusieurs fonctions de sécurité. La réponse réside dans l'utilisation de modèles de sécurité. Dans cette tâche, nous présenterons trois modèles de sécurité fondamentaux :

- Bell-LaPadula Model
- The Biba Integrity Model
- The Clark-Wilson Model

### Modèle Bell-LaPadula

Le modèle Bell-LaPadula vise à garantir la confidentialité en spécifiant trois règles :

- **Simple Security Property** (Propriété de sécurité simple) : cette propriété est appelée « no read up » (pas de lecture ascendante) ; elle stipule qu'un sujet à un niveau de sécurité inférieur ne peut pas lire un objet à un niveau de sécurité supérieur. Cette règle empêche l'accès à des informations sensibles au-delà du niveau autorisé.

- **Star Security Property** (Propriété de sécurité étoile) : cette propriété est appelée « pas d'écriture vers le bas » ; elle stipule qu'un sujet à un niveau de sécurité supérieur ne peut pas écrire sur un objet à un niveau de sécurité inférieur. Cette règle empêche la divulgation d'informations sensibles à un sujet de niveau de sécurité inférieur.

- **Discretionary-Security Property** (Propriété de sécurité discrétionnaire) : cette propriété utilise une matrice d'accès pour autoriser les opérations de lecture et d'écriture. Un exemple de matrice d'accès est présenté dans le tableau ci-dessous et utilisé conjointement avec les deux premières propriétés.

|Subjects|Object A|Object B|
|---|---|---|
|Subject 1|Write|No access|
|Subject 2|Read/Write|Read|

Les deux premières propriétés peuvent être résumées par « écrire vers le haut, lire vers le bas ». Vous pouvez partager des informations confidentielles avec des personnes ayant un niveau d'habilitation de sécurité supérieur (écrire vers le haut) et vous pouvez recevoir des informations confidentielles de personnes ayant un niveau d'habilitation de sécurité inférieur (lire vers le bas).

Le modèle Bell-LaPadula présente certaines limites. Par exemple, il n'a pas été conçu pour gérer le partage de fichiers.

### Modèle Biba

Le modèle Biba vise à garantir l'intégrité en spécifiant deux règles principales :

- Propriété d'intégrité simple : cette propriété est appelée « no read down » (pas de lecture vers le bas) ; un sujet à intégrité supérieure ne doit pas lire à partir d'un objet à intégrité inférieure.
- Propriété d'intégrité étoile : cette propriété est appelée « no write up » (pas d'écriture vers le haut) ; un sujet à intégrité inférieure ne doit pas écrire dans un objet à intégrité supérieure.

Ces deux propriétés peuvent être résumées par « lecture vers le haut, écriture vers le bas ». Cette règle contraste avec le modèle Bell-LaPadula, ce qui n'est pas surprenant puisque l'un concerne la confidentialité tandis que l'autre concerne l'intégrité.

Le modèle Biba souffre de diverses limitations. Par exemple, il ne traite pas les menaces internes (menaces provenant de l'intérieur).

### Modèle Clark-Wilson

Le modèle Clark-Wilson vise également à garantir l'intégrité en utilisant les concepts suivants :

- **Constrained Data Item** (CDI) : il s'agit du type de données dont nous voulons préserver l'intégrité.
- **Unconstrained Data Item** (UDI) : il s'agit de tous les types de données autres que les CDI, tels que les entrées utilisateur et système.
- **Transformation Procedures** (TP) : ces procédures sont des opérations programmées, telles que la lecture et l'écriture, et doivent préserver l'intégrité des CDI.
- **Integrity Verification Procedures** (IVP) : ces procédures vérifient et garantissent la validité des CDI.

Nous n'avons abordé que trois modèles de sécurité. Le lecteur peut explorer de nombreux autres modèles de sécurité. En voici quelques exemples :

- Modèle de Brewer et Nash
- Modèle de Goguen-Meseguer
- Modèle de Sutherland
- Modèle de Graham-Denning
- Modèle de Harrison-Ruzzo-Ullman

## Defence-in-Depth
---
![[Pasted image 20250918141658.png]]

**Defence-in-depth** consiste à créer un système de sécurité à plusieurs niveaux ; c'est pourquoi on l'appelle également sécurité à plusieurs niveaux.

Prenons l'analogie suivante : vous avez un tiroir verrouillé dans lequel vous rangez vos documents importants et vos objets de valeur. Le tiroir est verrouillé, mais voulez-vous que ce verrou soit la seule chose qui sépare un voleur de vos objets de valeur ? Si l'on pense à la sécurité à plusieurs niveaux, on préférerait que le tiroir soit verrouillé, que la pièce concernée soit verrouillée, que la porte principale de l'appartement soit verrouillée, que la porte du bâtiment soit verrouillée, et on pourrait même vouloir ajouter quelques caméras de sécurité en cours de route. Bien que ces multiples niveaux de sécurité ne puissent pas arrêter tous les voleurs, ils en bloqueraient la plupart et ralentiraient les autres.

## ISO/IEC 19249
---

https://cdn.standards.iteh.ai/samples/64140/05aa4c62ec3941a58e4156d53fad802b/ISO-IEC-TS-19249-2017.pdf


## Zero Trust vs Trust but Verify
---

La confiance est un sujet très complexe ; en réalité, nous ne pouvons pas fonctionner sans confiance. Si quelqu'un pensait que le vendeur d'ordinateurs portables avait installé un logiciel espion sur l'ordinateur, il finirait très probablement par réinstaller le système. Si quelqu'un se méfiait du vendeur de matériel informatique, il cesserait complètement de l'utiliser. Si nous considérons la confiance au niveau commercial, les choses deviennent encore plus complexes ; cependant, nous avons besoin de principes de sécurité pour nous guider. Deux principes de sécurité nous intéressent particulièrement en matière de confiance :

- Trust but Verify
- Zero Trust

**Trust but Verify** : ce principe nous enseigne que nous devons toujours vérifier, même lorsque nous faisons confiance à une entité et à son comportement. Une entité peut être un utilisateur ou un système. La vérification nécessite généralement la mise en place de mécanismes de journalisation appropriés ; vérifier signifie parcourir les journaux pour s'assurer que tout est normal. En réalité, il n'est pas possible de tout vérifier ; il suffit de penser au travail nécessaire pour examiner toutes les actions effectuées par une seule entité, telles que les pages Internet consultées par un seul utilisateur. Cela nécessite des mécanismes de sécurité automatisés, tels que des systèmes de proxy, de détection d'intrusion et de prévention d'intrusion.

**Zero Trust** : ce principe considère la confiance comme une vulnérabilité et, par conséquent, il s'attaque aux menaces internes. Après avoir considéré la confiance comme une vulnérabilité, le Zero Trust tente de l'éliminer. Il enseigne indirectement « ne jamais faire confiance, toujours vérifier ». En d'autres termes, chaque entité est considérée comme hostile jusqu'à preuve du contraire. Le Zero Trust n'accorde pas sa confiance à un appareil en fonction de son emplacement ou de son propriétaire. Cette approche contraste avec les anciens modèles qui faisaient confiance aux réseaux internes ou aux appareils appartenant à l'entreprise. L'authentification et l'autorisation sont requises avant d'accéder à toute ressource. Par conséquent, en cas de violation, les dommages seraient plus limités si une architecture Zero Trust avait été mise en place.

---
La microsegmentation est l'une des implémentations utilisées pour le Zero Trust. Elle fait référence à une conception dans laquelle un segment de réseau peut être aussi petit qu'un seul hôte. De plus, la communication entre les segments nécessite une authentification, des vérifications de la liste de contrôle d'accès et d'autres exigences de sécurité.

Il y a une limite à ce que nous pouvons appliquer le Zero Trust sans avoir d'impact négatif sur une entreprise ; cependant, cela ne signifie pas que nous ne devons pas l'appliquer tant que cela est faisable.

## Threat vs Risk
---

Il y a trois termes à retenir pour éviter toute confusion.

- **Vulnerability** (Vulnérabilité) : être vulnérable signifie être susceptible d'être attaqué ou endommagé. En matière de sécurité de l'information, une vulnérabilité est une faiblesse.

- **Threat** (Menace) : une menace est un danger potentiel associé à cette faiblesse ou vulnérabilité.

- **Risk** (Risque) : le risque concerne la probabilité qu'un acteur malveillant exploite une vulnérabilité et l'impact qui en résulte sur l'entreprise.

En dehors des systèmes d'information, un showroom dont les portes et les fenêtres sont en verre standard présente une faiblesse, ou vulnérabilité, due à la nature même du verre. Il existe donc une menace que les portes et fenêtres en verre puissent être brisées. Les propriétaires du showroom doivent réfléchir au risque, c'est-à-dire à la probabilité qu'une porte ou une fenêtre en verre soit brisée et à l'impact que cela aurait sur l'entreprise.

Prenons un autre exemple directement lié aux systèmes d'information. Vous travaillez pour un hôpital qui utilise un système de base de données particulier pour stocker tous les dossiers médicaux. Un jour, en suivant l'actualité en matière de sécurité, vous apprenez que le système de base de données utilisé est non seulement vulnérable, mais qu'un code d'exploitation fonctionnel de preuve de concept a également été publié ; ce code d'exploitation indique que la menace est réelle. Fort de cette information, vous devez évaluer le risque qui en découle et décider des mesures à prendre.