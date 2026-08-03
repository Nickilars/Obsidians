---
created: 17-septembre-2025 - 15:16
status:
tags:
  - CyberChef
  - Tools
---

## Introduction
---

CyberChef est une application web simple et intuitive conçue pour vous aider à effectuer diverses tâches « cyber » dans votre navigateur web. Considérez-la comme un couteau suisse pour les données, comme une boîte à outils contenant différents outils conçus pour effectuer une tâche spécifique. Ces tâches vont de simples encodages comme XOR ou Base64 à des opérations complexes comme le chiffrement AES ou le déchiffrement RSA. CyberChef fonctionne à partir de recettes, une série d'opérations exécutées dans un ordre précis.

## Accessing the Tool
---

Il existe différentes façons d'accéder à CyberChef et de l'exécuter. Découvrons les deux méthodes les plus pratiques !

**Online Access**
Tout ce dont vous avez besoin, c'est d'un navigateur web et d'une connexion Internet. Ensuite, vous pouvez cliquer sur ce lien (https://gchq.github.io/CyberChef) pour ouvrir CyberChef directement dans votre navigateur web.

**Offline or Local Copy**
Vous pouvez l'exécuter hors ligne ou localement sur votre machine en téléchargeant le dernier fichier de mise à jour à partir de ce lien (https://github.com/gchq/CyberChef/releases). Cela fonctionnera à la fois sur les plateformes Windows et Linux. Il est recommandé de télécharger la version la plus stable.

## Navigating the Interface
---

CyberChef comprend quatre domaines. Chacun d'entre eux comprend différents composants ou fonctionnalités.

Il s'agit des domaines suivants :

1. Operations
2. Recipe
3. Input
4. Output

![[Pasted image 20250917153209.png]]


### The Operations Area

Il s'agit d'un répertoire pratique et complet de toutes les opérations diverses que CyberChef est en mesure d'effectuer. Ces opérations sont méticuleusement classées par catégorie, offrant aux utilisateurs un accès pratique à diverses fonctionnalités. Les utilisateurs peuvent utiliser la fonction de recherche pour trouver rapidement des opérations spécifiques, ce qui améliore leur efficacité et leur productivité.

Vous trouverez ci-dessous quelques opérations que vous pourriez utiliser tout au long de votre parcours en matière de cybersécurité.

| Operations      | Description                                                                                                                      | Examples                                                                                                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| From Morse Code | Translates Morse Code into (upper case) alphanumeric characters.                                                                 | `- .... .-. . .- - ...` deviens`THREATS` quand utilisé avec les paramêtres par défault                                                                                           |
| URL Encode      | Encode les caractères problématiques en codage pourcentage, un format pris en charge par les URI/URL.                            | `https://tryhackme.com/r/room/cyberchefbasics` devient `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Froom%2Fcyberchefbasics` quand utilisé avec les paramêtres “Encode all special chars” |
| To Base64       | Cette opération encode les données brutes dans une chaîne ASCII Base64.                                                          | `This is fun!` devient `VGhpcyBpcyBmdW4h`                                                                                                                                        |
| To Hex          | Convertit la chaîne d'entrée en octets hexadécimaux séparés par le délimiteur spécifié.                                          | `This Hex conversion is awesome!` devient `54 68 69 73 20 48 65 78 20 63 6f 6e 76 65 72 73 69 6f 6e 20 69 73 20 61 77 65 73 6f 6d 65 21`                                         |
| To Decimal      | Convertit les données d'entrée en un tableau d'entiers ordinaux.                                                                 | `This Decimal conversion is awesome!` devient `84 104 105 115 32 68 101 99 105 109 97 108 32 99 111 110 118 101 114 115 105 111 110 32 105 115 32 97 119 101 115 111 109 101 33` |
| ROT13           | Un simple chiffrement par substitution César qui fait tourner les caractères de l'alphabet d'un nombre spécifié (13 par défaut). | `Digital Forensics and Incident Response` devient `Qvtvgny Sberafvpf naq Vapvqrag Erfcbafr`                                                                                      |
Vous pouvez également vérifier directement le fonctionnement des opérations en passant votre souris sur l'opération spécifique. Cela devrait vous donner un exemple ou une description et un lien vers Wikipédia.

![[Pasted image 20250917154549.png]]


### The Recipe Area

Cette zone est considérée comme le cœur de l'outil. Elle vous permet de sélectionner, d'organiser et d'ajuster facilement les opérations en fonction de vos besoins. C'est ici que vous prenez le contrôle, en définissant précisément et de manière ciblée les arguments et les options de chaque opération. La zone de recette est un espace dédié à la sélection et à l'organisation d'opérations spécifiques, puis à la définition de leurs arguments et options respectifs afin de personnaliser davantage leur comportement. Dans la zone de recette, vous pouvez faire glisser les opérations que vous souhaitez utiliser et spécifier les arguments et les options.

Les fonctionnalités sont les suivantes :

- **Save recipe** : cette fonctionnalité permet à l'utilisateur d'enregistrer les opérations sélectionnées.
- **Load recipe** : permet à l'utilisateur de charger des recettes précédemment enregistrées.
- **Clear Recipe** : cette fonctionnalité permet aux utilisateurs d'effacer la recette choisie pendant son utilisation.

Ces fonctionnalités sont représentées par les icônes en haut à droite de la zone

![[Pasted image 20250917160738.png]]

La partie inférieure de l'image ci-dessus correspond au bouton **BAKE!** . Ce bouton permet de traiter les données selon la recette sélectionnée.

Vous pouvez également cocher la case **Auto Bake** . Cette fonctionnalité permet aux utilisateurs de cuire automatiquement selon la recette sélectionnée sans avoir à cliquer manuellement sur le bouton **BAKE!** à chaque fois.

### Input Area

La zone de saisie offre un espace convivial où vous pouvez facilement saisir du texte ou des fichiers en les collant, en les tapant ou en les faisant glisser pour effectuer des opérations.

![[Pasted image 20250917161023.png]]

De plus, il présente les caractéristiques suivantes :

- `Add a new input tab`: C'est ici qu'un onglet supplémentaire est créé pour permettre à l'utilisateur d'utiliser des valeurs différentes de celles de l'onglet précédent.![[Pasted image 20250917161211.png]]
- `Open folder as input`: Cette fonctionnalité permet aux utilisateurs de télécharger un dossier entier comme valeur d'entrée.![[Pasted image 20250917161227.png]]
- `Open file as input`: Cette fonctionnalité permet à l'utilisateur de télécharger un fichier comme valeur d'entrée.![[Pasted image 20250917161238.png]]
- `Clear input and output`: Cette fonctionnalité permet à l'utilisateur d'effacer toutes les valeurs saisies et la valeur de sortie correspondante.
- `Reset pane layout`: Cette fonctionnalité rétablit les dimensions par défaut de la fenêtre de l'interface de l'outil.

### Output Area

La zone de sortie est un espace visuel qui présente les résultats du traitement des données. Elle affiche clairement les résultats de toutes les manipulations ou transformations que vous avez appliquées aux données d'entrée, permettant ainsi un affichage clair et intuitif des informations traitées.

![[Pasted image 20250917161527.png]]

Les fonctionnalités comprennent :

- `Save output to file` : cette fonctionnalité permet aux utilisateurs d'enregistrer le résultat dans un fichier .dat.
- `Copy raw output to the clipboard` : cette fonctionnalité permet aux utilisateurs de copier la sortie brute directement dans leur presse-papiers, ce qui leur permet de copier rapidement les résultats pour les utiliser dans d'autres applications ou documents.
- `Replace input with output` : cette fonctionnalité permet aux utilisateurs de remplacer rapidement les données d'entrée en fonction des résultats des opérations.
- `Maximise output pane` : cette fonctionnalité ramène l'interface de l'outil à sa taille de fenêtre par défaut.

## Before Anything Else
---

Attendez un peu !

Avant même de passer à la pratique, voyons rapidement comment fonctionne CyberChef ! Ce processus comprend quatre étapes différentes :

![[Pasted image 20250917162020.png]]

Examinons chaque étape plus en détail.

Il est essentiel de définir un objectif clair. Cette étape consiste à définir des objectifs spécifiques et réalisables. Elle permet de répondre à la question « Que veux-je accomplir ? ». Les objectifs sont essentiels pour donner une orientation, un but et une orientation à vos objectifs. Un exemple serait : « Au cours d'une enquête de sécurité, j'ai trouvé une chaîne de caractères incompréhensible ; je veux savoir quel message caché elle contient, s'il y en a un. »

Ensuite, saisissez vos données dans la zone de saisie. Au cours de cette étape, vous utilisez vos données. C'est ici que vous collez ou téléchargez la chaîne de caractères incompréhensible que vous avez trouvée.

La troisième étape consiste à sélectionner les opérations que vous souhaitez utiliser. Cela peut s'avérer difficile si vous ne maîtrisez pas encore le sujet. Dans notre exemple, nous sommes encore en train de déterminer ce qu'il faut utiliser pour comprendre cette chaîne de caractères incompréhensible. Au cours de nos recherches, nous avons trouvé des informations pertinentes indiquant que cette chaîne de caractères incompréhensible pourrait utiliser tout ce qui a trait au cryptage. Nous avons donc décidé d'utiliser toutes les opérations de la catégorie Cryptage/Codage, y compris, mais sans s'y limiter, ROT13, Base64, Base85 ou ROT47. Notez que nous pouvons utiliser de nombreuses opérations de cette catégorie. 

Enfin, vérifiez le résultat pour voir s'il correspond à celui escompté. Cela soulève la question suivante : « Avons-nous atteint notre objectif ? ». Dans notre exemple, cela signifierait : avons-nous réussi à décoder la chaîne de caractères incompréhensible que nous avons trouvée ? Si oui, alors c'est bon ! Si non, nous devrons peut-être répéter les étapes que nous avons suivies.

Pour clarifier notre exemple, voir la figure ci-dessous :

![[Pasted image 20250917162202.png]]

## Practice, Practice, Practice
---

### Extractors

Les opérations spécifiques mentionnées dans le tableau ci-dessous relèvent de la catégorie Extracteurs.

| Specific                | Description                                                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extract IP addresses    | Extrait toutes les adresses IPv4 et IPv6.                                                                                                                                |
| Extract URLs            | Extrait les localisateurs de ressources uniformes (URL) de l'entrée. Le protocole (HTTP, FTP, etc.) est obligatoire, sinon il y aura beaucoup trop de faux positifs.<br> |
| Extract email addresses | Extrait toutes les adresses e-mail de l'entrée.<br>                                                                                                                      |
La fonction «**Extract IP addresses**» extrait toute adresse IPv4/6 valide à partir d'une entrée donnée. Nous vous recommandons de consulter notre salle existante pour un bref rappel sur les réseaux : Concepts de réseau

La fonction «**Extract URLs**» extrait toutes les chaînes et tous les caractères au format anything@domain[.]com. Voici quelques exemples de domaines : hotmail.com, google.com, tryhackme.com et yahoo.com

La fonction «**Extract email addresses**» extrait les localisateurs de ressources uniformes, communément appelés URL. Une URL est l'adresse utilisée pour accéder à des ressources sur Internet. Vous pouvez consulter la salle « Notions de base sur les applications Web » si vous souhaitez approfondir vos connaissances sur les URL et les applications Web.

### Date and Time

Les opérations spécifiques indiquées dans le tableau ci-dessous relèvent de la catégorie Date/Heure.

| Specific            | Description                                                                                                                       |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| From UNIX Timestamp | Convertit un horodatage UNIX en chaîne de caractères datetime.                                                                    |
| To UNIX Timestamp   | Analyse une chaîne de caractères représentant une date et une heure au format UTC et renvoie l'horodatage UNIX correspondant.<br> |
Un horodatage UNIX est une valeur 32 bits représentant le nombre de secondes écoulées depuis le 1er janvier 1970 UTC (l'époque UNIX). Pour convertir « Fri Sep 6 20:30:22 +04 2024 » en horodatage UNIX, utilisez les opérations Vers horodatage UNIX, où le résultat serait 1725654622. Si vous souhaitez le reconvertir en un format plus lisible, vous pouvez utiliser Depuis horodatage UNIX.

### Data Format

Les opérations spécifiques indiquées dans le tableau ci-dessous relèvent de la catégorie Format des données.

| Operations  | Description                                                                                                                                                                                                                             | Examples                                                                                      |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| From Base64 | This operation decodes data from an ASCII Base64 string back into its raw format.                                                                                                                                                       | `V2VsY29tZSB0byB0cnloYWNrbWUh` becomes `Welcome to tryhackme!`                                |
| URL Decode  | Converts URI/URL percent-encoded characters back to their raw values.                                                                                                                                                                   | `https%3A%2F%2Fgchq%2Egithub%2Eio%2FCyberChef%2F` becomes `https://gchq.github.io/CyberChef/` |
| From Base85 | notation for encoding arbitrary byte data. It is usually more efficient than Base64. This operation decodes data from an ASCII string (with an alphabet of your choosing, presets included).                                            | `BOu!rD]j7BEbo7` becomes `hello world`                                                        |
| From Base58 | is a notation for encoding arbitrary byte data. It differs from Base64 by removing efficiently misread characters (i.e. l, I, 0, and O) to improve human readability.                                                                   | `AXLU7qR` becomes`Thm58`                                                                      |
| To Base62   | is a notation for encoding arbitrary byte data using a restricted set of symbols that humans can conveniently use and process by computers. The high number base results in shorter strings than with the decimal or hexadecimal system | `Thm62` becomes`6NiRkOY`                                                                      |
Les opérations telles que Base(64, 85, 58, 62) sont appelées encodages de base. L'encodage de base prend des données binaires (chaînes de 0 et de 1) et les transforme en une représentation textuelle à l'aide d'un ensemble spécifique de caractères ASCII (American Standard Code for Information Interchange).

Bien que nous disposions d'une section dédiée aux principes de base du hachage, nous allons ici présenter rapidement et discuter de l'opération la plus couramment utilisée, Base64.

|Decimal|Binary|Symbol|-|Decimal|Binary|Symbol|
|---|---|---|---|---|---|---|
|65|01000001|A||78|01001110|N|
|66|01000010|B||79|01001111|O|
|67|01000011|C||80|01010000|P|
|68|01000100|D||81|01010001|Q|
|69|01000101|E||82|01010010|R|
|70|01000110|F||83|01010011|S|
|71|01000111|G||84|01010100|T|
|72|01001000|H||85|01010101|U|
|73|01001001|I||86|01010110|V|
|74|01001010|J||87|01010111|W|
|75|01001011|K||88|01011000|X|
|76|01001100|L||89|01011001|Y|
|77|01001101|M||90|01011010|Z|
