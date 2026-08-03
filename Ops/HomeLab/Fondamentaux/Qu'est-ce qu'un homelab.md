---
created: 25.06.2026 | 10:00
tags:
  - homelab
  - fondamentaux
  - introduction
---
# Qu'est-ce qu'un homelab

## Définition

Un <mark style="background: #ADCCFFA6;">homelab</mark> est un **environnement informatique personnel** (chez soi) où l'on **expérimente, apprend et héberge** des services. C'est ton **terrain de jeu et d'apprentissage** : un mini-datacenter à toi, où tu peux **casser, recommencer, tester** sans risque pour un système de production.

> Le homelab est le **laboratoire** où tout ce vault devient concret : tu y montes [[Proxmox VE (présentation)|Proxmox]], tu y déploies des [[Docker Compose|conteneurs]], tu y configures un [[DNS & IPAM (services réseau)|DNS]], tu y testes [[Introduction à Kubernetes|Kubernetes]]… pour de vrai.

## Pourquoi se monter un homelab

| Motivation | Détail |
|---|---|
| **Apprendre** | pratiquer sur de vraies machines (rien ne remplace le « hands-on ») |
| **Self-hosting** | héberger **ses** services ([[Les services d'infrastructure (self-hosting)|self-hosted]]) plutôt que dépendre du cloud |
| **Confidentialité / souveraineté** | tes données restent **chez toi** |
| **Économie** | éviter des abonnements cloud à long terme |
| **Plaisir & maîtrise** | comprendre comment ça marche de bout en bout |

> [!tip] Le 1ᵉʳ intérêt : un bac à sable sûr
> En production, on n'expérimente pas. Le homelab offre un endroit où **tout casser est permis** : tester une mise à jour, un cluster K8s, une config réseau, et `destroy && recreate` si ça tourne mal. C'est l'accélérateur d'apprentissage Ops par excellence.

## Ce qu'on héberge typiquement

| Catégorie | Exemples |
|---|---|
| **Médias** | serveur de films/musique (Jellyfin), photos |
| **Productivité** | wiki, cloud perso (Nextcloud), gestionnaire de mots de passe (Vaultwarden) |
| **Réseau / domotique** | [[DNS & IPAM (services réseau)|Pi-hole]] (blocage pub), Home Assistant |
| **Dev / Ops** | Git ([[Pull requests & code review|Forgejo/Gitea]]), [[🔁 CI-CD (MOC)|CI]], registre d'[[Les registres d'images|images]] |
| **Apprentissage** | clusters [[Introduction à Kubernetes|Kubernetes]], VM de test, labs sécurité |

## Le bon état d'esprit

> [!warning] Ne pas sur-dimensionner dès le départ
> L'erreur classique : vouloir un cluster 3 nœuds + Ceph + Kubernetes HA… avant de savoir s'en servir. Commence **petit** (un seul nœud, quelques [[Docker Compose|conteneurs]]), fais marcher, **puis** complexifie selon tes besoins réels. Le homelab grandit avec **toi** → voir [[Par où commencer (la démarche)]].

| Principe | Idée |
|---|---|
| **Itératif** | commencer simple, ajouter au fil de l'eau |
| **Documenter** | noter ce qu'on installe/configure (un vault Obsidian, justement !) |
| **Reproductible** | viser le [[Qu'est-ce que l'Infrastructure as Code|code]] (Compose, IaC) plutôt que le clic manuel |
| **Sauvegarder** | dès qu'on héberge de la donnée qui compte |

## Homelab vs production

| | Homelab | Production |
|---|---|---|
| But | apprendre, expérimenter | servir des utilisateurs réels |
| Tolérance à la panne | faible enjeu (on recommence) | critique |
| Budget | limité (matériel perso/reconditionné) | dimensionné |
| Pratiques | on **transfère** les bonnes pratiques apprises ici… | …vers la vraie prod |

> Le homelab est l'endroit idéal pour **acquérir** les réflexes (IaC, sauvegardes, supervision, sécurité) qui serviront en production — sans le risque.

## Points clés

- **Homelab** = environnement perso pour **apprendre, expérimenter, self-host** — un bac à sable où casser est permis.
- Motivations : apprentissage **hands-on**, self-hosting, confidentialité, économie, plaisir.
- On y héberge médias, productivité, réseau (Pi-hole), dev/Ops, labs.
- État d'esprit : **commencer petit**, itérer, **documenter**, viser le reproductible (IaC), **sauvegarder**.
- C'est le terrain où l'on **acquiert** les pratiques Ops qui serviront en prod.

## Liens

- [[Par où commencer (la démarche)]] · [[Les services d'infrastructure (self-hosting)]] · [[Proxmox VE (présentation)]]
- [[Docker Compose]] · [[Qu'est-ce que l'Infrastructure as Code]]
- [[🏠 HomeLab (MOC)]]
