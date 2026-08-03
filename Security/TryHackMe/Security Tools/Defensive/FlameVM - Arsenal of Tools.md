---
created: "18-septembre-2025 - 12:58"
status: 
tags:
---

## Introduction
---

FlareVM, ou « Forensics, Logic Analysis, and Reverse Engineering » (Criminalistique, analyse logique et rétro-ingénierie), se distingue comme une collection complète et soigneusement sélectionnée d'outils spécialisés conçus spécialement pour répondre aux besoins spécifiques des ingénieurs en rétro-ingénierie, des analystes de logiciels malveillants, des intervenants en cas d'incident, des enquêteurs en criminalistique et des testeurs de pénétration. Cette boîte à outils, conçue de manière experte par l'équipe FLARE de FireEye, est une aide puissante pour élucider les mystères numériques, mieux comprendre le comportement des logiciels malveillants et explorer les détails complexes des fichiers exécutables. 

## Arsenal of Tools
---

### Reverse Engineering & Debugging

Le reverse engineering, c'est comme résoudre un puzzle à l'envers : vous démontez un produit fini pour comprendre comment il fonctionne. Le débogage consiste à identifier les erreurs, à comprendre pourquoi elles se produisent et à corriger le code pour les éviter.

- `Ghidra` - Suite open source de reverse engineering développée par la NSA.
- `x64dbg` - Débogueur open source pour les binaires aux formats x64 et x32.
- `OllyDbg` - Débogueur pour la rétro-ingénierie au niveau de l'assemblage.
- `Radare2` - Une plateforme open source sophistiquée pour la rétro-ingénierie.
- `Binary Ninja` - Un outil pour désassembler et décompiler des binaires.
- `PEiD` - Outil de détection des packers, cryptors et compilateurs.
### Disassemblers & Decompilers

Les désassembleurs et les décompilateurs sont des outils essentiels dans l'analyse des logiciels malveillants. Ils aident les analystes à comprendre le comportement, la logique et le flux de contrôle des logiciels malveillants en les décomposant en un format plus compréhensible. Les outils mentionnés ci-dessous sont couramment utilisés dans cette catégorie.

- `CFF Explorer` - Un éditeur PE conçu pour analyser et modifier les fichiers Portable Executable (PE).
- `Hopper Disassembler` - Un débogueur, un désassembleur et un décompilateur.
- `RetDec` - Décompilateur open source pour le code machine.
### Static & Dynamic Analysis

L'analyse statique et l'analyse dynamique sont deux méthodes essentielles en matière de cybersécurité pour examiner les logiciels malveillants. L'analyse statique consiste à inspecter le code sans l'exécuter, tandis que l'analyse dynamique consiste à observer son comportement pendant son exécution. Les outils mentionnés ci-dessous sont couramment utilisés dans cette catégorie.

- `Process Hacker` - Éditeur de mémoire sophistiqué et observateur de processus.
- `PEview` - Visionneuse de fichiers exécutables portables (PE) à des fins d'analyse.
- `Dependency Walker` - Un outil permettant d'afficher les dépendances DLL d'un fichier exécutable.
- `DIE (Detect It Easy)` - Un outil de détection des packers, compilateurs et cryptors.
### Forensics & Incident Response

La criminalistique numérique implique la collecte, l'analyse et la conservation de preuves numériques provenant de diverses sources telles que des ordinateurs, des réseaux et des périphériques de stockage. Parallèlement, la réponse aux incidents se concentre sur la détection, le confinement, l'éradication et la récupération après des cyberattaques. Les outils mentionnés ci-dessous sont couramment utilisés dans cette catégorie.

- `Volatility` - Cadre d'analyse de vidage de RAM pour la criminalistique mémoire.
- `Rekall` - Cadre pour la criminalistique mémoire dans la réponse aux incidents.
- `FTK Imager` - Outils d'acquisition et d'analyse d'images disque à des fins d'investigation.
### Network Analysis

L'analyse réseau comprend différentes méthodes et techniques permettant d'étudier et d'analyser les réseaux afin de mettre en évidence des modèles, d'optimiser les performances et de comprendre la structure et le comportement sous-jacents du réseau.

- `Wireshark` - Analyseur de protocole réseau pour l'enregistrement et l'examen du trafic.
- `Nmap` - Outil de détection des vulnérabilités et de cartographie réseau.
- `Netcat` - Lisez et écrivez des données sur les connexions réseau grâce à cet outil pratique.
### File Analysis

L'analyse de fichiers est une technique utilisée pour examiner les fichiers à la recherche de menaces potentielles pour la sécurité et garantir des autorisations d'accès appropriées.

- `FileInsight` - Programme permettant de consulter et de modifier des fichiers binaires.
- `Hex Fiend` - Éditeur hexadécimal léger et rapide.
- `HxD` - Visualisation et modification de fichiers binaires à l'aide d'un éditeur hexadécimal.
### Scripting & Automation

Le script et l'automatisation impliquent l'utilisation de scripts tels que PowerShell et Python pour automatiser les tâches et les processus répétitifs, les rendant ainsi plus efficaces et moins sujets aux erreurs humaines.

- `Python` - Principalement axé sur l'automatisation des modules et outils Python.
- `PowerShell Empire` - Cadre pour l'exploitation post-PowerShell.
### Sysinternals Suite

La suite Sysinternals est un ensemble d'utilitaires système avancés conçus pour aider les professionnels de l'informatique et les développeurs à gérer, dépanner et diagnostiquer les systèmes Windows.

- `Autoruns` : affiche les exécutables configurés pour s'exécuter au démarrage du système.
- `Process Explorer` : fournit des informations sur les processus en cours d'exécution.
- `Process Monitor` : surveille et enregistre l'activité des processus/threads en temps réel.

## Use Information
---
https://tryhackme.com/room/flarevmarsenaloftools