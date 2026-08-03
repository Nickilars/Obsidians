---
created: "18-septembre-2025 - 12:25"
status: 
tags:
---

## Introduction
---

L'analyse de logiciels potentiellement malveillants peut être intimidante, en particulier lorsqu'elle s'inscrit dans le cadre d'un incident de sécurité en cours. Cette analyse exerce une forte pression sur l'analyste. La plupart du temps, les résultats doivent être aussi précis que possible, et les analystes utilisent différents outils, machines et environnements pour y parvenir. 

La machine virtuelle REMnux est une distribution Linux spécialisée. Elle comprend déjà des outils tels que Volatility, YARA, Wireshark, oledump et INetSim. Elle fournit également un environnement de type sandbox permettant d'analyser les logiciels potentiellement malveillants sans mettre en danger votre système principal. Il s'agit d'un laboratoire prêt à l'emploi, sans les tracas liés aux installations manuelles.

## File Analysis
---

Nous utiliserons , dans un premier temps, oledump.py pour effectuer une analyse statique d'un document Excel potentiellement malveillant. 

Oledump.py est un outil Python qui analyse les fichiers OLE2, communément appelés « Structured Storage » (stockage structuré) ou « Compound File Binary Format » (format binaire de fichier composé). OLE signifie Object Linking and Embedding, une technologie propriétaire développée par Microsoft. Les fichiers OLE2 sont généralement utilisés pour stocker plusieurs types de données, tels que des documents, des feuilles de calcul et des présentations, dans un seul fichier. Cet outil est pratique pour extraire et examiner le contenu des fichiers OLE2, ce qui en fait une ressource précieuse pour l'analyse forensic et la détection des logiciels malveillants.

## Use Informations
---
https://tryhackme.com/room/remnuxgettingstarted