---
created: 24.06.2026 | 18:30
tags:
  - securite
  - durcissement
  - nixos
  - immuable
---
# OS immuable (NixOS)

## L'idée : un système qu'on ne modifie pas « à la main »

Un <mark style="background: #ADCCFFA6;">OS immuable</mark> est un système dont la **base est en lecture seule** : on ne bricole pas la config en direct sur la machine. Tout changement passe par une **déclaration** (un fichier), appliquée de façon reproductible. C'est le [[Anatomie d'un pipeline|principe « as code »]] appliqué au système d'exploitation entier.

> Opposé du serveur classique « animal de compagnie » qu'on modifie au fil du temps (et qui devient un *snowflake* impossible à reproduire). L'OS immuable est un « bétail » : reproductible, jetable, remplaçable à l'identique.

## En quoi c'est plus sûr

| Bénéfice sécurité | Pourquoi |
|---|---|
| **Surface réduite** | base minimale, en lecture seule → moins à attaquer/altérer |
| **Intégrité** | un attaquant ne peut pas modifier durablement le système (rétabli au redéploiement) |
| **Reproductibilité** | tous les serveurs **identiques** → pas de dérive ([[Méthode de dépannage|drift]]) ; plus facile à auditer |
| **Rollback** | revenir à une **génération** précédente en cas de problème |
| **Pas de dérive de config** | la config réelle = la config déclarée (comme le [[GitOps (ArgoCD & Flux)|GitOps]]) |

## NixOS — l'exemple phare

**NixOS** est une distribution Linux où **tout le système** est décrit dans un fichier de configuration déclaratif (`configuration.nix`). On déclare l'état voulu ; Nix le **construit** de façon reproductible.

```nix
# extrait de configuration.nix (déclaratif)
services.openssh.enable = true;
services.openssh.settings.PermitRootLogin = "no";   # [[Durcir un système Linux|durcissement]] déclaré
users.users.nicolas.openssh.authorizedKeys.keys = [ "ssh-ed25519 ..." ];
environment.systemPackages = with pkgs; [ git vim ];
```

```bash
sudo nixos-rebuild switch      # applique la config (nouvelle "génération")
sudo nixos-rebuild switch --rollback   # revenir à la génération précédente
```

> [!tip] Reproductibilité totale
> Le **même** `configuration.nix` produit **exactement** le même système, sur n'importe quelle machine, à tout moment. Fini le « ça marche sur ce serveur mais pas l'autre » — au niveau de l'OS entier. C'est l'argument fort de NixOS (au prix d'une courbe d'apprentissage réelle).

## Autres OS immuables

| OS | Contexte |
|---|---|
| **NixOS** | généraliste, déclaratif, très flexible |
| **Fedora Silverblue / CoreOS** | desktop / conteneurs (rpm-ostree) |
| **Talos Linux** | OS minimal **dédié à [[Introduction à Kubernetes|Kubernetes]]** (pas de shell !) |
| **Flatcar** | conteneurs, mises à jour atomiques |

> Les OS immuables orientés conteneurs (Talos, CoreOS) poussent la logique [[Bonnes pratiques & images multi-stage|distroless]] au niveau de l'hôte : pas de shell, pas de gestionnaire de paquets → surface d'attaque minimale pour faire tourner du Kubernetes.

## Le compromis

| Avantage | Inconvénient |
|---|---|
| Reproductible, sûr, rollback | **courbe d'apprentissage** (paradigme différent) |
| Pas de dérive | dépannage « à l'ancienne » limité (pas de modif live) |
| Auditable | écosystème plus restreint |

> À réserver aux contextes qui valorisent fort la reproductibilité/l'intégrité. Pour un usage standard, un Linux classique [[Durcir un système Linux|bien durci + IaC]] reste très bien.

## Points clés

- **OS immuable** = base en lecture seule, changements **déclarés** (as code) → reproductible, jetable.
- Sécurité : surface réduite, **intégrité** (pas de modif durable par un attaquant), pas de **dérive**, **rollback**.
- **NixOS** : tout le système dans `configuration.nix` ; `nixos-rebuild switch` (+ rollback par génération).
- Variantes conteneurs : **Talos** (OS K8s sans shell), CoreOS, Flatcar.
- Compromis : reproductibilité/intégrité **vs** courbe d'apprentissage et dépannage live limité.

## Liens

- [[Durcir un système Linux]] · [[Les principes de la sécurité]] · [[GitOps (ArgoCD & Flux)]]
- [[Bonnes pratiques & images multi-stage]] · [[Introduction à Kubernetes]]
- [[🔐 Sécuriser (MOC)]]
