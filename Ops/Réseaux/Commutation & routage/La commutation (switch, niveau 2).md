---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - commutation
  - switch
  - vlan
---
# La commutation (switch, niveau 2)

## Le switch : aiguiller dans le LAN

Un <mark style="background: #ADCCFFA6;">switch</mark> (commutateur) est l'équipement qui relie les machines d'un **réseau local** entre elles. Il travaille à la [[Les modèles en couches (OSI & TCP-IP)|couche 2]] (liaison) : il aiguille les [[L'encapsulation des données|trames]] en se basant sur les [[Adresse MAC vs adresse IP|adresses MAC]].

> C'est le **point central** de la topologie en étoile : chaque appareil se branche sur le switch, qui les fait communiquer.

## Comment un switch « apprend » (table MAC)

Un switch n'est pas configuré à la main : il **apprend** tout seul quelle machine est sur quel port.

```
1. Une trame arrive sur le port 3, MAC source = AA:BB...
   → le switch note : "AA:BB est sur le port 3" (table MAC)
2. Pour livrer à AA:BB plus tard → il l'envoie UNIQUEMENT sur le port 3
3. Destination inconnue ? → il diffuse sur TOUS les ports (flooding), puis apprend
```

> Différence avec l'ancien **hub** (qui renvoyait tout à tout le monde) : le switch envoie la trame **seulement au bon port**. D'où moins de collisions et plus de performance.

## Domaines de collision et de diffusion

| Domaine | Définition | Avec un switch |
|---|---|---|
| **Collision** | zone où deux trames peuvent entrer en collision | **1 par port** (isolé) → quasi plus de collisions |
| **Diffusion** (broadcast) | zone qui reçoit les trames de diffusion (ex. [[IP, ARP & ICMP (couche réseau)|ARP]]) | **tout le switch** = 1 seul domaine |

> Point clé : un switch **segmente les collisions** mais **pas les diffusions**. Un gros réseau plat = beaucoup de broadcasts pour tout le monde → on **découpe** avec des VLAN.

## Les VLAN : découper un switch en réseaux logiques

Un <mark style="background: #FF5582A6;">VLAN</mark> (*Virtual LAN*) permet de créer **plusieurs réseaux logiques isolés sur un même switch physique**. Deux VLAN ne se parlent pas directement (il faut un [[Le routage (routeur, niveau 3)|routeur]]), même branchés sur le même équipement.

```
Switch physique
├─ ports 1-12  → VLAN 10 (Bureautique)   ┐ isolés : un VLAN ne voit
└─ ports 13-24 → VLAN 20 (Serveurs)      ┘ pas l'autre (broadcast séparé)
```

| Intérêt du VLAN | Détail |
|---|---|
| **Segmentation** | séparer services/équipes sans recâbler |
| **Sécurité** | isoler (ex. caméras, IoT) du reste → cf. [[🌐 Réseaux (MOC)|sécurité réseau]] |
| **Performance** | limiter les domaines de diffusion |

> Un VLAN = un **domaine de diffusion** distinct. Pour relier des VLAN, on fait du *routage inter-VLAN* (un routeur ou un switch « niveau 3 »). Les liens entre switches qui transportent plusieurs VLAN sont des liens **trunk** (étiquetage 802.1Q).

## Switch vs routeur (à ne pas confondre)

| | Switch | Routeur |
|---|---|---|
| Couche | 2 (MAC) | 3 (IP) |
| Rôle | relier les machines **d'un même réseau** | relier des **réseaux différents** |
| Décide selon | adresse **MAC** | adresse **IP** |

→ le routeur est l'objet du sous-thème suivant : [[Le routage (routeur, niveau 3)]].

## Points clés

- **Switch** = équipement de **couche 2**, relie le LAN, aiguille par **adresse MAC**.
- Il **apprend** une **table MAC** (port ↔ MAC) ; diffuse si destination inconnue (flooding).
- Segmente les **collisions** (1/port) mais pas la **diffusion** (tout le switch = 1 domaine).
- **VLAN** = réseaux logiques isolés sur un même switch (segmentation/sécurité/perf) ; relier des VLAN nécessite un **routeur**.

## Liens

- [[Adresse MAC vs adresse IP]] · [[Les modèles en couches (OSI & TCP-IP)]] · [[Le routage (routeur, niveau 3)]]
- [[🌐 Réseaux (MOC)]]
