---
created: 18-septembre-2025 - 11:23
status:
tags:
  - CAPA
  - Tools
---

## Introduction
---
L'un des défis liés à l'analyse de logiciels potentiellement malveillants réside dans le fait que nous risquons de compromettre notre machine ou notre environnement lorsque nous les exécutons, à moins de disposer d'une sandbox ou d'un environnement complètement isolé dans lequel nous pouvons effectuer tous les tests souhaités. De manière générale, il existe deux types d'analyse : l'analyse dynamique et l'analyse statique. Nous sallons nous concentrer sur la réalisation d'analyses statiques à l'aide d'un outil appelé CAPA.

**CAPA** (Common Analysis Platform for Artifacts) est un outil développé par l'équipe FireEye Mandiant. Il est conçu pour identifier les capacités présentes dans les fichiers exécutables tels que les fichiers Portable Executables (PE), les binaires ELF, les modules .NET, les shellcodes et même les rapports de sandbox. Pour ce faire, il analyse le fichier et applique un ensemble de règles qui décrivent les comportements courants, ce qui lui permet de déterminer ce dont le programme est capable, comme la communication réseau, la manipulation de fichiers, l'injection de processus, et bien d'autres choses encore.

L'avantage de CAPA est qu'il encapsule des années de connaissances en rétro-ingénierie dans un outil automatisé, le rendant accessible même à ceux qui ne sont pas experts en rétro-ingénierie. Cela peut être extrêmement utile pour les analystes et les professionnels de la sécurité, car cela leur permet de comprendre rapidement les fonctionnalités d'un logiciel potentiellement malveillant sans avoir à procéder manuellement à la rétro-ingénierie du code.

Cet outil est particulièrement utile dans l'analyse des logiciels malveillants et la recherche de menaces, où la compréhension des capacités d'un binaire est cruciale pour la réponse aux incidents et les mesures défensives.

## Tool Overview: How CAPA Works
---

Dans cette tâche, nous allons voir comment utiliser CAPA.  L'exécution de l'outil est aussi simple que 1..2..3.  Tout d'abord, ouvrez PowerShell, en notant que l'invite peut mettre un certain temps à apparaître. Ensuite, assurez-vous que vous êtes dans le bon répertoire (C:\Users\Administrator\Desktop\capa) ; vous devez ensuite exécuter capa ou capa.exe, puis pointer vers le fichier binaire, et c'est tout !

`PS C:\Users\Administrator\Desktop\capa> capa.exe .\cryptbot.bin`
`loading : 100%|████████████████████| 485/485 [00:00<00:00, 1108.84 rules/s]`
`/ analyzing program...`

En plus de la commande -h, qui nous donne plus d'informations sur les paramètres disponibles avec l'outil, nous utiliserons les deux (2) paramètres les plus utilisés, à savoir -v et -vv, qui nous donneront un résultat plus détaillé. Cependant, cela augmentera le temps de traitement.

|Option|Description|Sample Syntax|
|---|---|---|
|`-h` or `--help`|Show this help message and exit.|`capa -h`|
|`-v` or `--verbose`|Enable verbose result document.|`capa.exe .\cryptbot.bin -v`|
|`-vv` or `--vverbose`|Enable a very verbose result document.|`capa.exe .\cryptbot.bin -vv`|


## More informations
---

https://tryhackme.com/room/capabasics