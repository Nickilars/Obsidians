---
created: 23.06.2026 | 17:15
tags:
  - reseaux
  - fondamentaux
  - introduction
---
# Qu'est-ce qu'un réseau

## Définition

Un <mark style="background: #ADCCFFA6;">réseau informatique</mark> est un ensemble de machines **reliées** entre elles pour **communiquer** et **partager des ressources** (fichiers, accès Internet, services). Dès que deux appareils échangent des données, il y a un réseau.

> De ton ordinateur qui parle à ta box, jusqu'à un conteneur qui interroge une base de données ([[Le réseau Docker]]) : c'est toujours le même principe d'échange de données entre **hôtes**.

## Le vocabulaire de base

| Terme | Définition |
|---|---|
| **Hôte** (host) | toute machine connectée (PC, serveur, téléphone, objet connecté) |
| **Client** | celui qui **demande** un service |
| **Serveur** | celui qui **fournit** le service |
| **Nœud** | tout point du réseau (hôte, switch, routeur) |
| **Paquet** | un morceau de données qui circule sur le réseau → [[L'encapsulation des données]] |
| **Protocole** | les **règles** communes du dialogue (ex. HTTP, TCP) |

## Le modèle client-serveur

La plupart des échanges suivent ce schéma : le **client** envoie une requête, le **serveur** répond.

```
[Client] ── requête ──►  [Serveur]
         ◄── réponse ──
```

> Ton navigateur (client) demande une page à un serveur web ; il répond avec le HTML. Le pair-à-pair (P2P), où chaque hôte est à la fois client et serveur, est l'autre modèle.

## Classer les réseaux par taille (portée)

| Type | Portée | Exemple |
|---|---|---|
| **PAN** | personnelle (qq mètres) | Bluetooth entre ton téléphone et tes écouteurs |
| **LAN** (*Local Area Network*) | un bâtiment | ton réseau domestique / de bureau |
| **MAN** | une ville | réseau d'un campus/d'une métropole |
| **WAN** (*Wide Area Network*) | mondiale | **Internet** est le plus grand des WAN |

> **LAN** et **WAN** sont les deux à retenir : le LAN (chez toi, derrière ta box) et le WAN (l'extérieur, Internet).

## Les topologies (comment on relie les hôtes)

| Topologie | Principe |
|---|---|
| **Étoile** ⭐ | tous les hôtes reliés à un point central (un **switch**) — la plus courante aujourd'hui |
| **Bus** | tous sur un même câble partagé (ancien) |
| **Anneau** | chaque hôte relié au suivant en boucle |
| **Maillée** | hôtes interconnectés (redondance, ex. Internet) |

## Mesurer un réseau : débit, latence, bande passante

| Mesure | Signifie | Unité |
|---|---|---|
| **Bande passante** | capacité maximale théorique | bits/s (Mb/s, Gb/s) |
| **Débit** | quantité réellement transférée | bits/s |
| **Latence** | délai pour qu'une donnée arrive (aller) | millisecondes (ms) |
| **Gigue** (jitter) | variation de la latence | ms |

> [!tip] Débit ≠ latence
> Le **débit** = « la largeur du tuyau » (combien de données par seconde). La **latence** = « le temps de trajet » d'un bout à l'autre. Un gros débit avec une forte latence reste lent à *réagir* (ex. visio saccadée malgré une bonne connexion). On mesure la latence avec **ping** (sous-thème E).

## Filaire vs sans-fil

- **Ethernet** (filaire) : stable, rapide, faible latence → serveurs, postes fixes.
- **Wi-Fi** (sans-fil) : pratique, mais plus sensible aux interférences et à la distance.

## Points clés

- Réseau = des **hôtes** reliés qui **communiquent** selon des **protocoles**.
- Modèle dominant : **client-serveur** (requête → réponse).
- Tailles : **LAN** (local) vs **WAN** (Internet) ; topologie courante = **étoile** (autour d'un switch).
- **Débit** (capacité) ≠ **latence** (délai) — deux mesures distinctes de la performance.

## Liens

- [[Les modèles en couches (OSI & TCP-IP)]] · [[L'encapsulation des données]]
- [[Le réseau Docker]]
- [[🌐 Réseaux (MOC)]]
