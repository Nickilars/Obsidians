---
created: 24.06.2026 | 16:30
tags:
  - virtualisation
  - fondamentaux
  - introduction
---
# Qu'est-ce que la virtualisation

## L'idée : plusieurs ordinateurs « virtuels » sur une machine

La <mark style="background: #ADCCFFA6;">virtualisation</mark> consiste à faire tourner **plusieurs ordinateurs simulés** — les **machines virtuelles (VM)** — sur **une seule machine physique**. Chaque VM se comporte comme un vrai ordinateur : son propre système d'exploitation, son CPU/RAM/disque (virtuels), isolée des autres.

> Le logiciel qui crée et orchestre ces VM s'appelle l'**[[Hyperviseurs (type 1 vs type 2)|hyperviseur]]** : il découpe les ressources physiques réelles et les présente à chaque VM comme si elle avait sa propre machine.

```
                    ┌──── VM A ────┐ ┌──── VM B ────┐
                    │ OS + appli   │ │ OS + appli   │   ← chacune un OS complet
                    └──────────────┘ └──────────────┘
                    ┌──────────── HYPERVISEUR ────────────┐
                    └──────────────────────────────────────┘
                    ┌──── Matériel physique (CPU/RAM/disque) ┐
                    └────────────────────────────────────────┘
```

## Pourquoi virtualiser

| Bénéfice | Détail |
|---|---|
| **Consolidation** | plusieurs serveurs sur une même machine → moins de matériel, mieux utilisé |
| **Isolation** | une VM compromise/plantée n'affecte pas les autres |
| **Flexibilité** | créer/cloner/supprimer une VM en minutes (vs commander un serveur) |
| **Snapshots** | figer l'état d'une VM, y revenir (tests, sauvegardes) |
| **Multi-OS** | faire tourner Windows et Linux sur la même machine |
| **Migration** | déplacer une VM d'un serveur à un autre (à chaud parfois) |

> La virtualisation est le **socle du cloud** : quand tu crées une « instance » chez un fournisseur, c'est une **VM** sur son infrastructure. C'est aussi la base des [[🖥️ Virtualisation (MOC)|homelabs]] et des environnements de test.

## Ce qui rend ça possible

Les CPU modernes ont des extensions matérielles (**Intel VT-x**, **AMD-V**) qui permettent une virtualisation **performante** (proche du natif). Sans elles, la virtualisation serait lente (émulation logicielle pure).

```bash
grep -E 'vmx|svm' /proc/cpuinfo   # vérifier le support de virtualisation (Linux)
```

## Virtualisation vs conteneurs (rappel)

Question récurrente, déjà traitée côté [[Conteneurs vs machines virtuelles|conteneurs]] :

| | Machine virtuelle | [[Qu'est-ce qu'un conteneur|Conteneur]] |
|---|---|---|
| Virtualise | le **matériel** (OS complet par VM) | le **système** (noyau partagé) |
| Poids / démarrage | lourd / minutes | léger / secondes |
| Isolation | **forte** | plus légère |

> Rappel clé : la VM embarque un **OS complet** (isolation forte, lourd) ; le conteneur **partage le noyau** (léger). Ils sont **complémentaires** — on exécute souvent des conteneurs **dans** des VM (le modèle du cloud et de [[Introduction à Kubernetes|Kubernetes]]).

## Émulation, paravirtualisation, full virt (aperçu)

| Technique | Idée |
|---|---|
| **Full virtualization** | la VM ne « sait » pas qu'elle est virtuelle (matériel simulé) |
| **Paravirtualisation** | l'OS invité est **conscient** d'être virtualisé → plus performant (drivers virtio) |
| **Émulation** | simuler une **autre architecture** (ex. ARM sur x86) — lent |

> En pratique sur **KVM**/Proxmox, on utilise du full virt accéléré matériellement + des drivers paravirtualisés (**virtio**) pour les performances disque/réseau.

## Points clés

- Virtualisation = plusieurs **VM** (ordinateurs simulés, OS complet) sur une machine physique, via un **hyperviseur**.
- Bénéfices : **consolidation**, isolation, snapshots, multi-OS, migration.
- **Socle du cloud** (une instance = une VM) et des homelabs.
- Nécessite le support CPU (**VT-x/AMD-V**) pour être performante.
- **VM** (OS complet, isolation forte, lourd) ≠ **conteneur** (noyau partagé, léger) → complémentaires.

## Liens

- [[Hyperviseurs (type 1 vs type 2)]] · [[Conteneurs vs machines virtuelles]] · [[Qu'est-ce qu'un conteneur]]
- [[Qu'est-ce que Linux]] · [[Introduction à Kubernetes]]
- [[🖥️ Virtualisation (MOC)]]
