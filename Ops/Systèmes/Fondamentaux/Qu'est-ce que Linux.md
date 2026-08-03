---
created: 24.06.2026 | 11:00
tags:
  - linux
  - fondamentaux
  - introduction
---
# Qu'est-ce que Linux

## Noyau vs système d'exploitation

À l'origine, <mark style="background: #ADCCFFA6;">Linux</mark> est un **noyau** (*kernel*) : la couche logicielle qui parle au matériel (CPU, mémoire, disques, réseau) et orchestre les programmes. Créé par Linus Torvalds en 1991, libre et open source.

Un noyau seul ne suffit pas à utiliser une machine. Une **distribution** ajoute autour du noyau tout le reste : outils en ligne de commande, gestionnaire de [[🐧 Systèmes Linux (MOC)|paquets]], services, parfois une interface graphique.

```
Distribution = noyau Linux + outils GNU + gestionnaire de paquets + services (+ bureau)
```

> C'est pourquoi on parle parfois de « GNU/Linux » : le noyau (Linux) + les outils GNU. Au quotidien on dit juste « Linux ».

## Pourquoi Linux est partout (surtout en Ops)

| Domaine | Présence |
|---|---|
| **Serveurs** | la grande majorité des serveurs web et du cloud |
| **Cloud** | les instances et services tournent sous Linux |
| **Conteneurs** | un [[Comment fonctionnent les conteneurs|conteneur]] = du Linux (namespaces/cgroups du noyau) |
| **Embarqué / IoT / Android** | noyau Linux sous le capot |
| **Supercalculateurs** | quasi 100 % |

> Pour quiconque fait de l'Ops/DevSecOps, **Linux est incontournable** : serveurs, conteneurs, CI runners, cloud — presque tout tourne dessus.

## Les grandes familles de distributions

Deux grandes lignées, surtout distinguées par leur **gestionnaire de paquets** (sous-thème E) :

| Famille | Distributions | Paquets | Usage typique |
|---|---|---|---|
| **Debian** | Debian, **Ubuntu**, Mint | `.deb` (apt) | serveurs, postes, cloud |
| **Red Hat** | RHEL, **Rocky/Alma**, Fedora, CentOS | `.rpm` (dnf/yum) | entreprise, serveurs |
| (autres) | Arch, openSUSE, Alpine | pacman, zypper, apk | avancé / léger (Alpine = conteneurs) |

> **Ubuntu/Debian** et **RHEL/Rocky** couvrent l'immense majorité des serveurs. **Alpine** est omniprésent dans les [[Bonnes pratiques & images multi-stage|images conteneurs]] (très légère). Les commandes de base sont identiques ; ce qui change surtout, c'est la gestion des paquets.

## Les principes Unix à garder en tête

Linux hérite de la philosophie **Unix**, utile à comprendre dès le départ :

| Principe | Conséquence pratique |
|---|---|
| **« Tout est fichier »** | fichiers, périphériques, processus… s'exposent comme des fichiers (dans [[L'arborescence des fichiers (FHS)|l'arborescence]]) |
| **Petits outils combinables** | chaque commande fait **une** chose ; on les **enchaîne** (pipes, sous-thème B) |
| **Texte comme interface** | config et logs en **texte** → scriptables, versionnables |
| **Multi-utilisateurs** | plusieurs utilisateurs, d'où l'importance des [[🐧 Systèmes Linux (MOC)|permissions]] |

## Où pratiquer

- Une **VM** (VirtualBox, ou la future section Virtualiser), un **conteneur** (`docker run -it ubuntu bash`), un **serveur** cloud.
- Sur **Windows** : **WSL2** (un vrai noyau Linux intégré à Windows) — idéal pour apprendre sans quitter Windows.

## Points clés

- **Linux = un noyau** (parle au matériel) ; une **distribution** = noyau + outils + paquets (+ bureau).
- Omniprésent en **Ops** : serveurs, cloud, **conteneurs**, CI, embarqué.
- Deux grandes familles : **Debian/Ubuntu** (`apt`/`.deb`) et **Red Hat/Rocky** (`dnf`/`.rpm`) ; Alpine pour les conteneurs.
- Philosophie **Unix** : « tout est fichier », petits outils combinables, texte, multi-utilisateurs.
- Pratiquer via VM, conteneur, serveur cloud, ou **WSL2** sous Windows.

## Liens

- [[L'arborescence des fichiers (FHS)]] · [[Le shell & se connecter (SSH)]]
- [[Comment fonctionnent les conteneurs]]
- [[🐧 Systèmes Linux (MOC)]]
