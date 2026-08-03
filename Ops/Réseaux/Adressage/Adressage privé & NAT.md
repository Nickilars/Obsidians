---
created: 23.06.2026 | 17:45
tags:
  - reseaux
  - adressage
  - nat
  - ip-privee
---
# Adressage privé & NAT

## Le problème : pas assez d'adresses IPv4

Il n'y a que ~4,3 milliards d'[[IPv4, masque & sous-réseaux (CIDR)|adresses IPv4]] — bien trop peu pour tous les appareils du monde. La solution historique : réserver des plages **privées** (réutilisables par tout le monde en interne) et les **traduire** vers une seule adresse publique pour sortir. C'est le rôle du **NAT**.

## Les plages d'adresses privées

Trois plages sont réservées à un usage **interne** (jamais routées sur Internet). À connaître par cœur :

| Plage | CIDR | Taille | Usage typique |
|---|---|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | énorme | grandes entreprises, cloud |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | moyenne | réseaux d'entreprise, **Docker** |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | petite | **réseaux domestiques** (ta box) |

> Ton réseau maison est presque toujours en `192.168.x.x`. Les [[Le réseau Docker|réseaux Docker]] utilisent souvent `172.x.x.x`. Ces adresses peuvent être **identiques** chez des millions de gens : elles n'existent qu'**en local**.

## IP privée vs publique

| | IP privée | IP publique |
|---|---|---|
| Visible sur Internet ? | ❌ non | ✅ oui |
| Unique ? | seulement dans ton LAN | mondialement |
| Qui l'attribue ? | toi / ta box (souvent par **DHCP**) | ton fournisseur d'accès (FAI) |

> Tu as **une** IP publique (celle de ta box) partagée par tous tes appareils, qui ont chacun une IP privée.

## Le NAT (Network Address Translation)

Le <mark style="background: #ADCCFFA6;">NAT</mark> **traduit** les adresses privées de ton réseau en l'adresse **publique** unique de ta box, et inversement au retour. C'est ce qui permet à 30 appareils de partager une seule IP publique.

```
[PC 192.168.1.10] ┐
[Tél 192.168.1.11]├─► [Box : NAT] ─► IP publique 203.0.113.5 ─► Internet
[TV 192.168.1.12] ┘     traduit privé ↔ public
```

La variante courante est le **PAT** (*Port Address Translation*, ou « NAT overload ») : la box distingue les connexions de chaque appareil grâce aux **[[Les modèles en couches (OSI & TCP-IP)|ports]]** (sous-thème C), pour réacheminer correctement les réponses.

> [!tip] Pourquoi tu n'es pas « joignable » directement depuis Internet
> Derrière un NAT, tes appareils sont **invisibles** de l'extérieur (effet pare-feu naturel). Pour exposer un service (héberger un serveur), il faut configurer une **redirection de port** (*port forwarding*) sur la box. C'est le même principe que le `-p` de [[Le réseau Docker|Docker]] qui « publie » un port.

## Lien avec ce que tu connais déjà

- **Docker** : les conteneurs ont des IP privées (`172.x`) et sortent via un NAT du démon ; `-p` = port forwarding ([[Le réseau Docker]]).
- **Kubernetes** : mêmes principes d'IP privées internes + exposition contrôlée ([[Services (réseau)]]).

## Et IPv6 ?

[[IPv6 (aperçu)|IPv6]] résout le manque d'adresses à la racine (assez d'adresses pour que **tout** soit public) → le NAT y devient en principe **inutile**. Mais IPv4 + NAT restent omniprésents.

## Points clés

- Plages **privées** (non routées) : `10/8`, `172.16/12`, `192.168/16` — réutilisables en interne.
- **IP privée** (locale, par DHCP) vs **IP publique** (unique, par le FAI).
- Le **NAT** traduit privé ↔ public → partager une IP publique entre plusieurs appareils (**PAT** distingue par port).
- Derrière un NAT, on n'est pas joignable de l'extérieur → **port forwarding** pour exposer (cf. `-p` Docker).

## Liens

- [[IPv4, masque & sous-réseaux (CIDR)]] · [[IPv6 (aperçu)]] · [[Adresse MAC vs adresse IP]]
- [[Le réseau Docker]] · [[Services (réseau)]]
- [[🌐 Réseaux (MOC)]]
