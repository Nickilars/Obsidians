---
created: 23.06.2026 | 18:15
tags:
  - reseaux
  - protocoles
  - dhcp
---
# DHCP (attribution d'adresses)

## À quoi ça sert

Quand tu connectes un appareil à un réseau, il obtient une [[IPv4, masque & sous-réseaux (CIDR)|adresse IP]] **automatiquement** — tu n'as rien configuré. C'est le <mark style="background: #ADCCFFA6;">DHCP</mark> (*Dynamic Host Configuration Protocol*) qui s'en charge : il **attribue et configure** les adresses des hôtes du réseau.

> Sans DHCP, il faudrait régler **à la main** l'IP, le masque, la passerelle et le DNS de **chaque** appareil. Le serveur DHCP (souvent ta box, ou un serveur dédié en entreprise) automatise tout.

## Ce que DHCP fournit (pas seulement l'IP)

Un bail DHCP délivre un **ensemble** de paramètres réseau :

| Paramètre | Rôle |
|---|---|
| **Adresse IP** | l'adresse de l'hôte (prise dans une plage définie) |
| **Masque de sous-réseau** | la coupure réseau/hôte ([[IPv4, masque & sous-réseaux (CIDR)|CIDR]]) |
| **Passerelle par défaut** | le routeur pour sortir du réseau |
| **Serveurs DNS** | pour la [[DNS (résolution de noms)|résolution de noms]] |

> C'est pour ça qu'un appareil fraîchement connecté « sait tout faire » : DHCP lui a donné l'IP **et** la passerelle **et** le DNS d'un coup.

## Le processus DORA (4 étapes)

L'échange client ↔ serveur DHCP se mémorise par l'acronyme **DORA** :

```
1. DISCOVER  client → diffusion : "y a-t-il un serveur DHCP ?"
2. OFFER     serveur → client   : "voici une IP que je te propose"
3. REQUEST   client → serveur   : "ok, je demande cette IP"
4. ACK       serveur → client   : "accordé, voici tout (masque, passerelle, DNS, durée du bail)"
```

> La 1ʳᵉ étape est une **diffusion** (broadcast) : le client ne connaît encore aucune IP, il « crie » sur le réseau local pour trouver un serveur. DHCP utilise [[TCP, UDP & les ports|UDP]] (ports 67 serveur / 68 client).

## Le bail (lease)

Une adresse DHCP est **louée** pour une durée limitée (le *bail*). Avant expiration, le client demande à **renouveler**. Si l'appareil part, l'adresse est **réutilisée** pour un autre. Cela permet de gérer un parc d'appareils avec un pool d'adresses limité.

## IP dynamique vs réservation

| | IP dynamique | IP réservée / statique |
|---|---|---|
| Qui décide | le serveur DHCP (variable) | fixée (par MAC, ou en dur sur l'hôte) |
| Pour | postes, téléphones (vont et viennent) | **serveurs**, imprimantes, équipements à joindre toujours pareil |

> [!tip] Réservation DHCP
> Pour qu'un serveur ait **toujours la même IP** sans la configurer en dur, on fait une **réservation** sur le serveur DHCP : « telle [[Adresse MAC vs adresse IP|adresse MAC]] reçoit toujours telle IP ». On garde l'automatisme du DHCP **et** une adresse stable.

## Sécurité

- Un **serveur DHCP pirate** (*rogue DHCP*) peut distribuer une fausse passerelle/DNS pour intercepter le trafic.
- Parade côté switch : **DHCP snooping** (n'autoriser le DHCP que depuis le port légitime).

## Points clés

- DHCP **attribue automatiquement** la config réseau des hôtes (plus de réglage manuel).
- Fournit un **lot** : IP **+** masque **+** passerelle **+** DNS.
- Processus **DORA** : Discover → Offer → Request → Ack (UDP 67/68, démarre en broadcast).
- Adresse louée via un **bail** (renouvelable, réutilisable) ; **réservation** par MAC pour une IP stable.
- Risque : **rogue DHCP** → parade *DHCP snooping*.

## Liens

- [[IPv4, masque & sous-réseaux (CIDR)]] · [[DNS (résolution de noms)]] · [[Adresse MAC vs adresse IP]]
- [[TCP, UDP & les ports]]
- [[🌐 Réseaux (MOC)]]
