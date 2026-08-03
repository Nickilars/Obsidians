---
created: 23.06.2026 | 17:15
tags:
  - reseaux
  - fondamentaux
  - encapsulation
---
# L'encapsulation des données

## L'idée : chaque couche emballe la précédente

Quand tu envoies une donnée, elle traverse les [[Les modèles en couches (OSI & TCP-IP)|couches]] de haut en bas. À **chaque couche**, on ajoute un **en-tête** (header) avec les infos de cette couche. C'est l'<mark style="background: #ADCCFFA6;">encapsulation</mark> : on emballe la donnée dans des enveloppes successives.

> Image : une lettre dans une enveloppe (adresse du destinataire), elle-même dans un colis (adresse de livraison), chargé dans un camion. Chaque niveau ajoute **son** étiquette sans ouvrir le contenu du dessous.

## Le nom des données change à chaque couche (les PDU)

À chaque couche, l'unité de données (PDU) porte un **nom différent** — vocabulaire essentiel :

| Couche | Nom de l'unité (PDU) | En-tête ajouté |
|---|---|---|
| 7 Application | **données** (data) | — |
| 4 Transport | **segment** (TCP) / datagramme (UDP) | ports source/destination |
| 3 Réseau | **paquet** (packet) | adresses **IP** source/destination |
| 2 Liaison | **trame** (frame) | adresses **MAC** source/destination |
| 1 Physique | **bits** | signal électrique/optique |

> [!tip] Le piège de vocabulaire à éviter
> On dit souvent « paquet » pour tout. En toute rigueur : **segment** (transport/TCP), **paquet** (réseau/IP), **trame** (liaison/Ethernet). Savoir lequel = savoir **à quelle couche** on parle.

## L'émission : encapsulation (de haut en bas)

```
[Application]   données
      ▼ + en-tête transport (ports)
[Transport]     [Hdr-T | données]              = SEGMENT
      ▼ + en-tête réseau (IP)
[Réseau]        [Hdr-IP | Hdr-T | données]      = PAQUET
      ▼ + en-tête liaison (MAC)
[Liaison]   [Hdr-MAC | Hdr-IP | Hdr-T | données] = TRAME
      ▼
[Physique]      0101110...                       = BITS sur le câble
```

## La réception : décapsulation (de bas en haut)

La machine réceptrice fait l'**inverse** : elle lit puis **retire** l'en-tête de chaque couche en remontant, jusqu'à livrer la donnée pure à l'application.

```
bits → trame (retire MAC) → paquet (retire IP) → segment (retire ports) → données → l'appli
```

> Chaque couche ne lit **que son propre en-tête** et passe le reste à la couche du dessus. C'est ce qui permet aux couches d'être indépendantes.

## Pourquoi c'est important en pratique

- **Comprendre les outils d'analyse** : Wireshark/tcpdump affichent ces couches empilées (Ethernet › IP › TCP › HTTP) pour une même capture.
- **Diagnostiquer** : savoir à quelle couche se situe une info (une adresse MAC = couche 2 ; une IP = couche 3 ; un port = couche 4).
- **Comprendre la fragmentation** : si un paquet dépasse la taille max (MTU), il est **fragmenté** en plusieurs.

> Le **MTU** (*Maximum Transmission Unit*, ~1500 octets en Ethernet) est la taille maximale d'une trame. Au-delà, ça fragmente — source classique de problèmes réseau subtils (ex. tunnels VPN).

## Points clés

- **Encapsulation** : chaque couche ajoute son **en-tête** en descendant ; **décapsulation** : on les retire en remontant.
- Les PDU changent de nom : **données** → **segment** (4) → **paquet** (3) → **trame** (2) → **bits** (1).
- Chaque couche ne lit **que son en-tête** → indépendance des couches.
- Utile pour lire **Wireshark**, **diagnostiquer** par couche, comprendre **MTU/fragmentation**.

## Liens

- [[Les modèles en couches (OSI & TCP-IP)]] · [[Qu'est-ce qu'un réseau]]
- [[🌐 Réseaux (MOC)]]
