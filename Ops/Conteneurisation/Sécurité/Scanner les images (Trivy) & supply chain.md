---
created: 23.06.2026 | 15:30
tags:
  - conteneurs
  - securite
  - trivy
  - supply-chain
---
# Scanner les images (Trivy) & supply chain

## Le problème : tu hérites des vulnérabilités de ta base

Ton image part d'une [[Écrire un Dockerfile|image de base]] et installe des dépendances. Chacune peut contenir des **failles connues** (CVE). Tu peux écrire un code parfait et déployer une image vulnérable **sans le savoir**. Le scan automatise la détection.

## Trivy : le scanner de référence

<mark style="background: #ADCCFFA6;">Trivy</mark> (Aqua Security) analyse une image (et bien plus) et liste les **vulnérabilités connues**, par gravité.

```bash
trivy image nginx:1.27                 # scanner une image
trivy image --severity HIGH,CRITICAL mon-app:1.0   # filtrer par gravité
trivy image --exit-code 1 --severity CRITICAL mon-app:1.0   # échoue si CRITICAL -> CI
trivy fs .                             # scanner un projet (dépendances, code)
trivy config .                         # scanner Dockerfile / manifestes K8s (mauvaises configs)
```

Trivy détecte : CVE des paquets OS **et** des dépendances applicatives, secrets en clair, mauvaises configurations (Dockerfile, [[ConfigMaps & Secrets|manifestes K8s]]).

> [!tip] Intégrer le scan dans la CI/CD
> `trivy image --exit-code 1 --severity CRITICAL` **fait échouer le pipeline** si une faille critique est trouvée → l'image vulnérable **ne part pas** en prod. C'est le réflexe « shift-left » : détecter tôt, automatiquement. (Cf. [[MegaLinter]] qui peut aussi scanner.)

## La chaîne d'approvisionnement (supply chain)

La <mark style="background: #FF5582A6;">supply chain</mark> sécurité couvre **tout ce qui entre** dans ton image : base, dépendances, outils de build. Les attaques ciblent de plus en plus ce maillon (injecter une faille en amont). Trois piliers :

| Pilier | Idée | Outil |
|---|---|---|
| **SBOM** | l'**inventaire** exact des composants de l'image | `trivy sbom`, Syft |
| **Scan continu** | re-scanner même après déploiement (de nouvelles CVE apparaissent) | Trivy, Harbor |
| **Signature & provenance** | prouver **qui** a produit l'image et qu'elle n'a pas été altérée | cosign / Sigstore |

### SBOM (Software Bill of Materials)

```bash
trivy image --format cyclonedx --output sbom.json mon-app:1.0
```

> Un **SBOM** = la « liste d'ingrédients » de ton image. Indispensable pour réagir vite : quand une CVE majeure sort (type Log4Shell), tu sais **immédiatement** quelles images sont concernées.

### Signature d'images (cosign)

```bash
cosign sign registry.exemple.com/mon-app:1.0     # signer
cosign verify registry.exemple.com/mon-app:1.0   # vérifier avant déploiement
```

> Signer prouve l'**authenticité** et l'**intégrité** : on n'exécute que des images **signées** par une source de confiance (politique d'admission en [[Introduction à Kubernetes|Kubernetes]]).

## Où scanner dans le cycle de vie

```
build → SCAN (CI) → push registre (scan Harbor) → déploiement (vérif signature) → SCAN continu en prod
```

## Points clés

- Une image **hérite** des vulnérabilités de sa base et de ses dépendances → scanner.
- **Trivy** : `trivy image` (+ `--severity`, `--exit-code 1` pour la CI), `trivy config` (Dockerfile/K8s).
- **Supply chain** : **SBOM** (inventaire), **scan continu**, **signature** (cosign/Sigstore).
- Scanner **tôt** (CI, shift-left) et **en continu** (nouvelles CVE).
- N'exécuter que des images **signées et vérifiées**.

## Liens

- [[Sécurité des conteneurs (menaces & principes)]] · [[Durcir images & exécution]]
- [[Les registres d'images]] · [[MegaLinter]]
- [[🐳 Conteneurisation (MOC)]]
