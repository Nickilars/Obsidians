---
created: 24.06.2026 | 19:00
tags:
  - securite
  - supply-chain
---
# La sécurité de la supply chain

## Le problème : tu n'écris qu'une fraction de ton logiciel

Une application moderne, c'est **ton** code (quelques %) **+** des centaines de **dépendances** open source, des **images de base**, des **actions CI**, des outils… La <mark style="background: #ADCCFFA6;">chaîne d'approvisionnement logicielle</mark> (*software supply chain*) = **tout ce qui entre** dans ton produit final.

> Conséquence : ta sécurité ne dépend pas que de ton code, mais de **tout ce dont tu dépends**. Compromettre **un** maillon en amont (une lib populaire) permet d'atteindre **tous** ceux qui l'utilisent — effet démultiplicateur. C'est devenu le **vecteur d'attaque n°1** ([[La modélisation des menaces|threat modeling]]).

## La chaîne : du code à la production

Chaque étape est une **surface d'attaque** potentielle :

```
SOURCE → DÉPENDANCES → BUILD (CI) → ARTEFACT/IMAGE → REGISTRE → DÉPLOIEMENT → RUNTIME
   │          │            │             │              │            │
 commit    lib vérolée   CI compromise  build altéré  registre    image non
 malveillant (typo-       (secrets       (pas de       piraté     vérifiée
            squat)        volés)         provenance)
```

## Les types d'attaques supply chain

| Attaque | Principe |
|---|---|
| **Dépendance vérolée** | injecter du code malveillant dans une lib légitime (compte mainteneur compromis) |
| **Typosquatting** | publier `reqests` (faute de frappe de `requests`) pour piéger |
| **Dependency confusion** | publier un paquet **public** du même nom qu'un paquet **interne** → le gestionnaire tire le mauvais |
| **Build compromise** | altérer l'artefact **pendant** le [[Anatomie d'un pipeline|build CI]] (ex. SolarWinds) |
| **Action/image piégée** | une [[Pièges de sécurité GitHub Actions|action GitHub]] ou image de base malveillante |

## Les contre-mesures (les 3 piliers)

La défense repose sur trois capacités, détaillées dans les notes suivantes :

| Pilier | Question | Outils |
|---|---|---|
| **Inventaire** | « **que** contient mon logiciel ? » | [[SBOM & inventaire (Syft, OSV)|SBOM]] (Syft), scan ([[Scanner les images (Trivy) & supply chain|Trivy]]/Grype/OSV) |
| **Provenance** | « **d'où** vient-il, qui l'a produit ? » | [[Signature & provenance (Sigstore, SLSA)|signature]] (cosign), attestations (in-toto), SLSA |
| **Maîtrise des entrées** | « est-ce que je **contrôle** ce que j'ingère ? » | dépôts privés, épinglage, revue, scorecard |

## Les bonnes pratiques concrètes

| Pratique | Détail |
|---|---|
| **Épingler les versions** | lockfiles (`uv.lock`, `package-lock.json`), images par **digest**, actions par **SHA** |
| **Scanner** dépendances & images | [[Scanner la sécurité dans le pipeline|en CI, bloquant]] (Trivy, OSV-Scanner) |
| **Générer un SBOM** | inventaire pour réagir vite à une CVE |
| **Signer & vérifier** | n'exécuter que des artefacts signés (cosign) |
| **Minimiser les dépendances** | moins de dépendances = moins de surface |
| **Mettre à jour** (avec prudence) | Dependabot/Renovate, mais **revoir** les MAJ |

> [!tip] Le double tranchant des mises à jour
> Mettre à jour corrige des failles… mais une **nouvelle** version peut être celle qui est compromise (cas event-stream, xz). D'où : **épingler** (lockfile) + **scanner** + **délai/revue** avant d'adopter aveuglément une version fraîche. L'équilibre patcher/se méfier est subtil.

## Les cadres de référence

- **SLSA** (*Supply-chain Levels for Software Artifacts*) : niveaux de garantie sur la **provenance** d'un artefact → [[Signature & provenance (Sigstore, SLSA)]].
- **OpenSSF Scorecard** : note la **posture sécurité** d'un projet open source (MFA des mainteneurs, signature, branches protégées…).
- Cf. [[Les incidents marquants (leçons)]] pour mesurer la réalité de la menace.

## Points clés

- **Supply chain** = tout ce qui entre dans ton logiciel (dépendances, images, actions CI…) ; tu n'écris qu'une fraction du code que tu exécutes.
- Vecteur d'attaque **n°1** : compromettre un maillon amont touche **tous** les aval.
- Attaques : dépendance vérolée, **typosquatting**, **dependency confusion**, build compromise, action/image piégée.
- 3 piliers : **inventaire** (SBOM/scan), **provenance** (signature/SLSA), **maîtrise des entrées** (épinglage/revue).
- Épingler + scanner + signer + minimiser ; se méfier des MAJ aveugles.

## Liens

- [[SBOM & inventaire (Syft, OSV)]] · [[Signature & provenance (Sigstore, SLSA)]] · [[Les incidents marquants (leçons)]]
- [[Scanner les images (Trivy) & supply chain]] · [[Sécuriser un pipeline (principes)]] · [[La modélisation des menaces]]
- [[🔐 Sécuriser (MOC)]]
