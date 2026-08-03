---
created: 09-octobre-2025 - 13:45
status:
tags:
  - tshark
  - wireshark
  - network-analysis
  - excalidraw
  - packet-capture
  - Forensic
---

## # 🦈 TShark: The Basics — Résumé du cours

## 🎯 Objectif général

Apprendre les **bases de TShark**, la version en ligne de commande de Wireshark.  
Comprendre comment :

- Capturer, lire et filtrer du trafic réseau
    
- Appliquer des filtres Wireshark dans TShark
    
- Automatiser l’analyse de paquets dans un environnement CLI
    

---

## 🧭 Task 1 — Introduction

**TShark** est un analyseur de trafic réseau en ligne de commande, développé par l’équipe de **Wireshark**.  
Il offre les mêmes fonctionnalités principales que Wireshark mais sous forme textuelle — idéal pour :

- l’automatisation (scripts),
    
- les analyses en profondeur (forensic),
    
- et les environnements sans interface graphique.
    

### 🎓 Objectifs d’apprentissage

- Filtrer le trafic avec TShark
    
- Utiliser les filtres Wireshark dans TShark
    
- Étendre et automatiser le filtrage des paquets
    

---

## 🧰 Task 2 — Command-Line Packet Analysis Hints

### 🔧 Outils CLI complémentaires

TShark étant textuel, il s’intègre parfaitement avec d’autres outils Unix pour filtrer et traiter le trafic.

|Outil|Rôle|
|---|---|
|`capinfos`|Affiche les métadonnées d’un fichier de capture|
|`grep`|Recherche de texte|
|`cut`|Coupe des colonnes ou sections de texte|
|`uniq`|Supprime les lignes répétées|
|`nl`|Numérote les lignes|
|`sed`|Édite les flux de texte|
|`awk`|Analyse et filtre les données textuelles|


---

## ⚙️ Task 3 — TShark Fundamentals I (Main Parameters I)

### Principaux paramètres de base

| Paramètre | Description                                           | Exemple          |
| --------- | ----------------------------------------------------- | ---------------- |
| `-h`      | Afficher l’aide                                       | `tshark -h`      |
| `-v`      | Version                                               | `tshark -v`      |
| `-D`      | Lister les interfaces disponibles                     | `tshark -D`      |
| `-i`      | Sélectionner une interface pour capturer le traffique | `tshark -i ens5` |
| _(aucun)_ | Capturer avec interface par défaut (Comme tcpdump)    | `tshark`         |

### 🧩 Sniffing

Le sniffing est l'une des fonctionnalités essentielles de TShark. Un nœud informatique peut disposer de plusieurs interfaces réseau qui permettent à l'hôte de communiquer et de sniffer le trafic sur le réseau. Des interfaces spécifiques peuvent être associées à des tâches/travaux particuliers. Par conséquent, la possibilité de choisir une interface de reniflage aide les utilisateurs à décider et à définir l'interface appropriée pour le reniflage.

Lister les interfaces :

```bash
sudo tshark -D`
1. ens5
2. lo (Loopback)
3. any
4. bluetooth-monitor
5. nflog ..
```

Capturer du trafic :

`tshark -i 1 # ou tshark`

→ Capture en direct avec affichage des trames TCP, IP, HTTP, etc.

> Astuce : sans `-i`, TShark utilise par défaut la première interface réseau.

---

## 📄 Task 4 — TShark Fundamentals I (Main Parameters II)

### Paramètres d’entrée/sortie et affichage

| Paramètre | Fonction                                                | Exemple                  |
| --------- | ------------------------------------------------------- | ------------------------ |
| `-r`      | Fonction de lecture/saisie. Lire un fichier de capture. | `tshark -r demo.pcapng`  |
| `-c`      | Limiter le nombre de paquets affichés                   | `tshark -c 10`           |
| `-w`      | Écrire la capture dans un fichier                       | `tshark -w capture.pcap` |
| `-V`      | Verbose (détails complets par paquet)                   | `tshark -V`              |
| `-q`      | Mode silencieux                                         | `tshark -q`              |
| `-x`      | Affiche les paquets en hexadécimal et ASCII             | `tshark -x`              |

### 💾 Lecture de fichiers

TShark peut également traiter les fichiers PCAP. Vous pouvez utiliser le paramètre -r pour traiter le fichier et analyser les paquets. Vous pouvez limiter le nombre de paquets affichés à l'aide du paramètre -c.

```bash
tshark -r demo.pcapng -c 2`
```

### 📝 Écriture

TShark peut également enregistrer les paquets interceptés ou filtrés dans un fichier. Vous pouvez enregistrer le trafic intercepté dans un fichier à l'aide du paramètre -w. Cette option aide les analystes à séparer des paquets spécifiques du fichier/trafic et à les enregistrer pour une analyse plus approfondie. Elle permet également aux analystes de partager uniquement les paquets/portées suspects avec des enquêteurs de niveau supérieur.

`tshark -r demo.pcapng -c 1 -w write-demo.pcap`

### 🔍 Hexdump

TShark peut afficher les détails des paquets au format hexadécimal et ASCII. Vous pouvez afficher le vidage des paquets à l'aide du paramètre -x. Une fois ce paramètre utilisé, tous les paquets seront affichés au format hexadécimal et ASCII. Il peut donc être difficile de repérer les anomalies d'un seul coup d'œil. Il est donc beaucoup plus efficace d'utiliser cette option après avoir réduit le nombre de paquets.

```bash
tshark -r write-demo.pcap -x
```

### 🗣️ Verbosity

Afficher les détails complets d’un paquet :

`tshark -r demo.pcapng -c 1 -V`

→ Donne les mêmes détails que le “Packet Details Pane” de Wireshark.

> 🧠 Utiliser `-V` seulement après filtrage — le volume d’informations est très important.
![[Pasted image 20251009142034.png]]

---

## ⏱️ Task 5 — Capture Conditions

### Contrôle de la durée et du volume de capture

#### Paramètres `-a` (autostop)

Définit les conditions d’arrêt automatique :

|Condition|Exemple|
|---|---|
|Durée (secondes)|`tshark -w test.pcap -a duration:10`|
|Taille fichier (KB)|`tshark -w test.pcap -a filesize:5000`|
|Nombre de fichiers|`tshark -w test.pcap -a filesize:1000 -a files:3`|

#### Paramètres `-b` (ring buffer)

Permet des captures en boucle :

|Condition|Exemple|
|---|---|
|Durée|`tshark -w test.pcap -b duration:5`|
|Taille fichier|`tshark -w test.pcap -b filesize:5000`|
|Nombre de fichiers|`tshark -w test.pcap -b filesize:5000 -b files:5`|

Exemple combiné :

`tshark -w autostop-demo.pcap -a duration:2 -a filesize:5 -a files:5`

> ⚠️ Ces paramètres fonctionnent **uniquement en capture live**, pas en lecture (`-r`).  
> Toujours définir au moins un paramètre `-a` pour éviter une boucle infinie.

---

## 🧮 Task 6 — Packet Filtering (Capture vs Display Filters)

TShark propose deux types de filtres, comme Wireshark :

| Type               | Moment d’application                                                                                                                                                                                                 | Commande | Syntaxe                      |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ---------------------------- |
| **Capture Filter** | Options de filtrage en direct. L'objectif est de ne sauvegarder qu'une partie spécifique du trafic. Ce paramètre est défini avant la capture du trafic et ne peut pas être modifié pendant la capture en direct.<br> | `-f`     | BPF (Berkeley Packet Filter) |
| **Display Filter** | Options de filtrage post-capture. L'objectif est d'analyser les paquets en réduisant leur nombre visible, ce qui peut être modifié pendant l'analyse.<br>                                                            | `-Y`     | Syntaxe Wireshark            |

- Les **capture filters** restreignent le contenu du fichier de capture.
    
- Les **display filters** filtrent l’affichage sans modifier les paquets.
    

---

## 🧩 Task 7 — Capture Filters (BPF Syntax)

La syntaxe du filtre de capture de Wireshark est utilisée ici. La syntaxe de base du filtre Capture/BPF est indiquée ci-dessous. Les opérateurs booléens peuvent également être utilisés dans les deux types de filtres. 

Types de qualificatifs :

|   |   |
|---|---|
|**Qualifier**|**Details and Available Options**|
|**Type**|Target match type. You can filter IP addresses, hostnames, IP ranges, and port numbers. Note that if you don't set a qualifier, the "host" qualifier will be used by default.<br><br>- host \| net \| port \| portrange<br>- Filtering a host<br><br>- `tshark -f "host 10.10.10.10"`<br><br>- Filtering a network range <br><br>- `tshark -f "net 10.10.10.0/24"`<br><br>- Filtering a Port<br><br>- `tshark -f "port 80"`<br><br>- Filtering a port range<br><br>- `tshark -f "portrange 80-100"`|
|**Direction**|Target direction/flow. Note that if you don't use the direction operator, it will be equal to "either" and cover both directions.<br><br>- src \| dst<br>- Filtering source address<br><br>- `tshark -f "src host 10.10.10.10"`<br><br>- Filtering destination address<br><br>- `tshark -f "dst host 10.10.10.10"`|
|**Protocol**|Target protocol.<br><br>- arp \| ether \| icmp \| ip \| ip6 \| tcp \| udp<br>- Filtering TCP<br><br>- `tshark -f "tcp"`<br><br>- Filtering MAC address<br><br>- `tshark -f "ether host F8:DB:C5:A2:5D:81"`<br><br>- You can also filter protocols with IP Protocol numbers assigned by IANA.<br>- Filtering IP Protocols 1 (ICMP)<br><br>- `tshark -f "ip proto 1"`|
Pour maîtriser la ligne de commande et les filtres TShark, il faut du temps et de la pratique. Vous pouvez utiliser le tableau ci-dessous pour vous entraîner à utiliser les filtres de capture TShark.

|   |   |
|---|---|
|**Capture Filter Category**|**Details**|
|**Host Filtering**|Capturing traffic to or from a specific host.<br><br>- Traffic generation with cURL. This command sends a default HTTP query to a specified address.<br><br>- `curl tryhackme.com`<br><br>- TShark capture filter for a host<br><br>- `tshark -f "host tryhackme.com"`|
|**IP Filtering**|Capturing traffic to or from a specific port. We will use the Netcat tool to create noise on specific ports.<br><br>- Traffic generation with Netcat. Here Netcat is instructed to provide details (verbosity), and timeout is set to 5 seconds.<br><br>- `nc 10.10.10.10 4444 -vw 5`<br><br>- TShark capture filter for specific IP address<br><br>- `tshark -f "host 10.10.10.10"`|
|**Port Filtering**|Capturing traffic to or from a specific port. We will use the Netcat tool to create noise on specific ports.<br><br>- Traffic generation with Netcat. Here Netcat is instructed to provide details (verbosity), and timeout is set to 5 seconds.<br><br>- `nc 10.10.10.10 4444 -vw 5`<br><br>- TShark capture filter for port 4444<br><br>- `tshark -f "port 4444"`|
|**Protocol Filtering**|Capturing traffic to or from a specific protocol. We will use the Netcat tool to create noise on specific ports.<br><br>- Traffic generation with Netcat. Here Netcat is instructed to use UDP, provide details (verbosity), and timeout is set to 5 seconds.<br><br>- `nc -u 10.10.10.10 4444 -vw 5`<br><br>- TShark capture filter for<br><br>- `tshark -f "udp"`|

> 🧠 Le filtrage de capture permet de limiter la taille des fichiers et de se concentrer sur un protocole précis.

---

## 🔍 Task 8 — Display Filters (Wireshark Syntax)

Les **display filters** permettent une analyse fine **après capture**.  
La syntaxe est identique à celle de Wireshark.  
Les opérateurs booléens (`and`, `or`, `not`) sont supportés.

|   |   |
|---|---|
|**Display Filter Category**|**Details and Available Options**|
|**Protocol: IP**|- Filtering an IP without specifying a direction.  <br>    <br><br>- `tshark -Y 'ip.addr == 10.10.10.10'`<br><br>- Filtering a network range <br><br>- `tshark -Y 'ip.addr == 10.10.10.0/24'`<br><br>- Filtering a source IP<br><br>- `tshark -Y 'ip.src == 10.10.10.10'`<br><br>- Filtering a destination IP<br><br>- `tshark -Y 'ip.dst == 10.10.10.10'`|
|**Protocol: TCP**|- Filtering TCP port  <br>    <br><br>- `tshark -Y 'tcp.port == 80'`<br><br>- Filtering source TCP port<br><br>- `tshark -Y 'tcp.srcport == 80'`|
|**Protocol: HTTP**|- Filtering HTTP packets  <br>    <br><br>- `tshark -Y 'http'`<br><br>- Filtering HTTP packets with response code "200"<br><br>- `tshark -Y "http.response.code == 200"`|
|**Protocol: DNS**|- Filtering DNS packets  <br>    <br><br>- `tshark -Y 'dns'`<br><br>- Filtering all DNS "A" packets<br><br>- `tshark -Y 'dns.qry.type == 1'`|
### Astuce — Compter les paquets filtrés

TShark garde les numéros d’origine des paquets, donc pour compter les résultats :

`tshark -r demo.pcapng -Y 'http' | nl`

> 💡 Les display filters sont parfaits pour les analyses précises après capture, notamment en scripting ou forensic.

---

# 🧠 Synthèse générale

| Fonction           | Paramètre  | Exemple                   | Description                      |
| ------------------ | ---------- | ------------------------- | -------------------------------- |
| Aide / Version     | `-h`, `-v` | `tshark -h`               | Documentation rapide             |
| Interface          | `-D`, `-i` | `tshark -i ens5`          | Lister et choisir une interface  |
| Lecture / Écriture | `-r`, `-w` | `tshark -r demo.pcapng`   | Lire ou écrire des fichiers PCAP |
| Limite / Autostop  | `-a`, `-b` | `-a duration:10`          | Définir durée, taille, rotation  |
| Filtrage capture   | `-f`       | `tshark -f "tcp port 80"` | Avant capture                    |
| Filtrage affichage | `-Y`       | `tshark -Y "http"`        | Après capture                    |
| Verbose            | `-V`       | `tshark -r file -V`       | Détails complets                 |
| Hexdump            | `-x`       | `tshark -r file -x`       | Affichage brut des paquets       |