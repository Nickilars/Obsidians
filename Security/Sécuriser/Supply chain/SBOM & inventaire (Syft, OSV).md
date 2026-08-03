---
created: 24.06.2026 | 19:00
tags:
  - securite
  - supply-chain
  - sbom
---
# SBOM & inventaire (Syft, OSV)

## On ne protège que ce qu'on connaît

Premier pilier de la [[La sécurité de la supply chain|supply chain]] : **savoir ce que contient son logiciel**. Sans inventaire, quand une faille majeure tombe (« telle version de telle lib est vulnérable »), tu ne peux **pas** répondre à « suis-je concerné ? ». L'inventaire transforme cette question en réponse **immédiate**.

## Le SBOM — la liste d'ingrédients

Un <mark style="background: #ADCCFFA6;">SBOM</mark> (*Software Bill of Materials*) est l'**inventaire complet** des composants d'un logiciel : chaque dépendance, sa version, sa licence, ses propres dépendances (transitives).

> Analogie : la **liste d'ingrédients** d'un produit alimentaire. Si on rappelle un ingrédient (une CVE), tu sais **instantanément** quels produits (images/apps) le contiennent.

Deux formats standard : **CycloneDX** et **SPDX**.

## Générer un SBOM : Syft

**Syft** (Anchore) génère un SBOM à partir d'une image, d'un dossier de code, d'un système de fichiers.

```bash
syft mon-app:1.0                          # SBOM d'une image
syft dir:. -o cyclonedx-json > sbom.json  # SBOM d'un projet, format CycloneDX
syft packages docker:nginx:latest         # lister les paquets
```

> [[Scanner les images (Trivy) & supply chain|Trivy]] sait aussi générer un SBOM (`trivy image --format cyclonedx`). On **versionne** / **archive** le SBOM à chaque release pour garder la trace de ce qui a été livré.

## Scanner les vulnérabilités

Avoir l'inventaire, c'est l'étape 1. Étape 2 : le **confronter aux bases de vulnérabilités** (CVE) pour détecter les composants à risque.

| Outil | Rôle |
|---|---|
| **Grype** | scanne un SBOM/une image → vulnérabilités connues (binôme de Syft) |
| **OSV-Scanner** | scanner Google basé sur la base **OSV** (Open Source Vulnerabilities) |
| **[[Scanner les images (Trivy) & supply chain|Trivy]]** | tout-en-un (deps, image, secrets, IaC) |

```bash
grype mon-app:1.0                       # scanner une image
grype sbom:./sbom.json                  # scanner un SBOM déjà généré
osv-scanner --lockfile package-lock.json   # scanner via le lockfile
```

> [!tip] SBOM + scan = réaction rapide aux CVE « 0-day »
> Quand une faille critique sort (type Log4Shell, xz), la question est « **quelles de mes images sont concernées ?** ». Avec des SBOM archivés, tu **interroges** ton inventaire au lieu de re-scanner tout en urgence. C'est la différence entre réagir en minutes ou en jours.

## Intégrer dans la CI

```yaml
# dans le [[Scanner la sécurité dans le pipeline|pipeline]] (échouer sur critique)
- run: syft dir:. -o cyclonedx-json > sbom.json
- run: grype sbom:./sbom.json --fail-on critical
- run: osv-scanner --lockfile=package-lock.json
```

> On **génère** le SBOM au build, on l'**attache** à l'artefact (cf. [[Signature & provenance (Sigstore, SLSA)|attestations]]), et on **bloque** si une vulnérabilité critique est présente — [[Scanner la sécurité dans le pipeline|shift-left]].

## VEX : réduire le bruit

Un scan remonte souvent des CVE **non exploitables** dans ton contexte (composant présent mais code vulnérable jamais appelé). Un **VEX** (*Vulnerability Exploitability eXchange*) documente « cette CVE **ne** nous **affecte** pas, voici pourquoi » → on se concentre sur les vraies.

## Points clés

- **On ne protège que ce qu'on connaît** → inventorier d'abord.
- **SBOM** = liste d'ingrédients du logiciel (composants + versions + transitives) ; formats **CycloneDX**/**SPDX**.
- **Syft** génère le SBOM ; **Grype**/**OSV-Scanner**/**Trivy** le confrontent aux **CVE**.
- SBOM **archivés** → réponse **immédiate** à une faille 0-day (« suis-je concerné ? »).
- Intégrer en CI (générer + scanner + bloquer) ; **VEX** pour filtrer les CVE non exploitables.

## Liens

- [[La sécurité de la supply chain]] · [[Signature & provenance (Sigstore, SLSA)]] · [[Scanner les images (Trivy) & supply chain]]
- [[Scanner la sécurité dans le pipeline]]
- [[🔐 Sécuriser (MOC)]]
