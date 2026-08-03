---
created: 24.06.2026 | 20:30
tags:
  - cloud
  - fondamentaux
  - securite
  - responsabilite-partagee
---
# La responsabilité partagée

## Le concept : la sécurité du cloud se partage

Dans le cloud, la sécurité n'est **ni** entièrement au fournisseur **ni** entièrement à toi : elle est **partagée**. Le <mark style="background: #ADCCFFA6;">modèle de responsabilité partagée</mark> (*shared responsibility model*) définit **qui sécurise quoi**. Mal le comprendre = la cause n°1 des fuites de données cloud.

> Formule courante : le fournisseur est responsable de la sécurité **DU** cloud (l'infrastructure) ; **toi**, de la sécurité **DANS** le cloud (ce que tu y mets et configures).

## La ligne de partage dépend du modèle de service

Plus tu montes vers le [[Qu'est-ce que le cloud|SaaS]], plus le fournisseur prend en charge :

```
                    IaaS            PaaS            SaaS
Données / accès      TOI             TOI             TOI       ← toujours à toi !
Application          TOI             TOI         fournisseur
Runtime / OS         TOI         fournisseur     fournisseur
Virtualisation       fournisseur  fournisseur     fournisseur
Matériel / réseau    fournisseur  fournisseur     fournisseur
```

| Modèle | Le fournisseur gère | Tu restes responsable de… |
|---|---|---|
| **IaaS** | matériel, virtualisation, réseau physique | **OS, runtime, app, données, accès, config** |
| **PaaS** | + OS, runtime | **app, données, accès, config** |
| **SaaS** | + application | **données, accès, configuration** |

> [!warning] Ce qui reste TOUJOURS à toi
> Quel que soit le modèle, **tes données**, **la gestion des accès** ([[Le contrôle d'accès (IAM)|IAM]]) et **la configuration** sont **toujours** ta responsabilité. Le fournisseur sécurise l'infra, mais il ne t'empêche pas de **mal la configurer**.

## La cause n°1 des fuites : la mauvaise configuration

> [!danger] Le « bucket S3 public » — l'erreur emblématique
> La majorité des fuites de données cloud ne viennent **pas** d'un piratage du fournisseur, mais d'une **erreur de configuration du client** : un stockage objet (bucket) laissé **public** par mégarde, une base exposée sans mot de passe, des droits [[Le contrôle d'accès (IAM)|IAM]] trop larges. Ça tombe **dans ta part** de responsabilité. Le fournisseur a fait son travail ; la config était la tienne.

## Tes responsabilités concrètes

Ce que tu dois sécuriser (ta part), qui reprend tout l'acquis [[Le socle DevSecOps (référentiel & méthode)|DevSecOps]] :

| Domaine | Action |
|---|---|
| **Accès (IAM)** | [[Le contrôle d'accès (IAM)|moindre privilège]], MFA, rôles plutôt que clés statiques |
| **Données** | chiffrement (au repos/en transit), classification, sauvegardes |
| **Réseau** | ne pas tout exposer (security groups = [[Pare-feu (firewall & UFW)|pare-feu]] cloud), VPC |
| **Configuration** | scanner les configs ([[Scanner la sécurité dans le pipeline|IaC/cloud scanning]]), éviter le « public par défaut » |
| **Secrets** | [[Gérer les secrets|coffre]] / Secrets Manager, pas en clair |
| **Journalisation** | activer l'audit (CloudTrail…), [[Les 3 piliers (logs, métriques, traces)|surveiller]] |

## Le piège de la fausse sécurité

> « C'est dans le cloud, donc c'est sécurisé » est **faux**. Le cloud fournit des **outils** de sécurité puissants, mais c'est **à toi** de les activer et de les configurer correctement. La responsabilité partagée rappelle que **déléguer l'infra ≠ déléguer la sécurité de tes données**.

## Points clés

- **Responsabilité partagée** : le fournisseur sécurise **DU** cloud (infra), toi **DANS** le cloud (données/config/accès).
- La ligne **monte** avec le modèle (IaaS → PaaS → SaaS), mais **données + accès + config restent TOUJOURS à toi**.
- Cause n°1 des fuites = **mauvaise configuration du client** (bucket public, IAM trop large) — pas un piratage du fournisseur.
- Ta part : **IAM** (moindre privilège/MFA), chiffrement, réseau (ne pas exposer), scan de config, secrets, audit.
- « Dans le cloud = sécurisé » est **faux** : les outils existent, à toi de les activer.

## Liens

- [[Qu'est-ce que le cloud]] · [[Le contrôle d'accès (IAM)]] · [[Les principes de la sécurité]]
- [[Le socle DevSecOps (référentiel & méthode)]] · [[Gérer les secrets]]
- [[☁️ Cloud (MOC)]]
