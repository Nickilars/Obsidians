---
created: 03.08.2026 | 11:02
tags:
  - linux
  - certifications
  - carriere
---

# Certifications Linux (RHCSA, LFCS)

Valider ses compétences [[Qu'est-ce que Linux|Linux]] par une certification structure l'apprentissage et crédibilise un profil d'admin/DevOps. Quatre grandes options existent ; les deux plus pratiques (RHCSA et LFCS) sont des examens **100 % sur machine**, sans QCM.

## Panorama des certifications

| Certification | Éditeur | Format | Durée | Validité | Coût indicatif |
|---|---|---|---|---|---|
| **RHCSA (EX200)** | Red Hat | Pratique, sur système RHEL 10 réel | 3 h | 3 ans | ~450 € |
| **LFCS** | Linux Foundation | Pratique, terminal, surveillé en ligne | 2 h | 24 mois | ~445 $ (~415 €) |
| **LPIC-1/2/3** | Linux Professional Institute | QCM, progression en 3 niveaux | — | 5 ans | — |
| **CompTIA Linux+** | CompTIA | QCM + scénarios interactifs (V8 ; V7/XK0-005 retirée en janv. 2026) | — | — | — |

> [!info] RHCSA et LFCS incluent chacune **un repassage gratuit** en cas d'échec au premier essai.

## Contenu des deux examens pratiques

**RHCSA EX200** : gestion des utilisateurs, stockage ([[LVM (volumes logiques)|LVM]]), services [[systemd & les services|systemd]], réseau, paquets DNF, SELinux, firewalld, scripts Bash.

**LFCS** : commandes essentielles, exploitation du système, utilisateurs & groupes, stockage, réseau, bases conteneurs & libvirt. L'examen est désormais **indépendant de la distribution** (plus de choix de plateforme à l'inscription).

## Choisir sa certification

> [!tip] Stratégie combinée recommandée : commencer par la **LFCS** (socle neutre, multi-distributions), puis ajouter la **RHCSA** pour se spécialiser dans l'écosystème Red Hat.

**RHCSA si :**
- vous travaillez (ou visez) des environnements RHEL ;
- vous cherchez la reconnaissance entreprise la plus forte ;
- vous envisagez ensuite la RHCE (spécialisation Ansible) ;
- 3 h d'examen vous conviennent mieux.

**LFCS si :**
- vos environnements sont hétérogènes (Debian, Ubuntu, Rocky) ;
- vous voulez une certification neutre vis-à-vis des éditeurs ;
- vous préférez un examen plus court (2 h) ;
- vous êtes autodidacte et voulez valider vos acquis.

**LPIC / Linux+ si :** vous préférez un parcours académique par QCM (LPIC, validité 5 ans) ou débutez totalement (Linux+).

## Préparation

- Le blog propose un hub de préparation RHCSA aligné sur le blueprint officiel, et un guide LFCS couvrant les cinq domaines officiels.
- Les examens étant pratiques : s'entraîner en conditions réelles (VM, chronomètre), maîtriser [[Éditer un fichier (vi & nano)|vi]] et les manpages — seuls outils disponibles le jour J.

## Points clés

- **RHCSA et LFCS sont des examens pratiques** sur machine réelle — aucune question à choix multiples.
- **RHCSA (EX200)** : 3 h, RHEL 10, valable 3 ans, ~450 € — la référence en entreprise, porte d'entrée vers RHCE.
- **LFCS** : 2 h en ligne, valable 24 mois, ~445 $ — neutre et indépendante de la distribution.
- **LPIC** : parcours QCM en 3 niveaux, validité 5 ans ; **Linux+** : pour grands débutants.
- **Stratégie** : LFCS d'abord (socle neutre), RHCSA ensuite (spécialisation Red Hat).
- **Un repassage inclus** dans les deux examens pratiques.
- La préparation passe par la pratique chronométrée en VM, pas par la théorie.

## Liens

- [[Qu'est-ce que Linux]]
- [[Vim avancé, Neovim & micro]]
- [[Éditer un fichier (vi & nano)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Certifications Linux — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/certifications/)
