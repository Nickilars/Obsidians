---
created: 24.06.2026 | 19:00
tags:
  - securite
  - devsecops
  - methode
  - culture
---
# Le socle DevSecOps (référentiel & méthode)

## DevSecOps : intégrer la sécurité, pas l'ajouter

Le <mark style="background: #ADCCFFA6;">DevSecOps</mark> intègre la sécurité **dans tout le cycle** Dev + Ops, plutôt que de la traiter en **fin de parcours** (l'audit de sécurité juste avant la mise en prod, qui bloque tout). Le mot d'ordre : <mark style="background: #FF5582A6;">shift-left</mark> — déplacer les contrôles **au plus tôt**, et **automatiser**.

| Avant (sécurité « gate ») | DevSecOps |
|---|---|
| audit ponctuel à la fin | contrôles **continus**, automatisés (CI) |
| la sécurité = l'équipe sécu | sécurité = **responsabilité de tous** |
| frein à la livraison | **intégrée**, ne ralentit pas |

> Tu as déjà appliqué ce principe : [[Scanner la sécurité dans le pipeline|scans en CI]], [[Sécuriser un pipeline (principes)|pipeline sécurisé]]. Le « socle » est la **vue d'ensemble** : transformer ces pratiques éparses en démarche structurée.

## Par où commencer (la méthode)

On ne sécurise pas tout d'un coup. Démarche pragmatique :

```
1. INVENTAIRE   que possède-t-on ? (actifs, dépendances, [[SBOM & inventaire (Syft, OSV)|SBOM]])
2. MENACES      qu'est-ce qui peut mal tourner ? ([[La modélisation des menaces|threat modeling]])
3. PRIORISER    risque = proba × impact → traiter le plus critique d'abord
4. AUTOMATISER  intégrer les contrôles dans la CI/CD (shift-left)
5. MESURER      des [[Les 3 piliers (logs, métriques, traces)|métriques]] pour piloter
6. AMÉLIORER    cycle continu (la sécurité n'est jamais « finie »)
```

> [!tip] Commencer petit, mesurer, itérer
> Vouloir tout sécuriser parfaitement d'emblée paralyse. Mieux : identifier les **risques majeurs** (threat modeling), mettre un **garde-fou automatisé** (un scan bloquant), **mesurer**, puis élargir. La maturité se construit par **itérations**.

## Le référentiel : sécuriser par domaine

Une posture complète couvre **tous** les maillons (le référentiel du site les décline) :

| Domaine | Exemples de contrôles |
|---|---|
| **Poste de travail** | [[Durcir un système Linux|durcissement]], MFA, hygiène des outils dev |
| **Source** | [[Pull requests & code review|revue de code]], branches protégées, signature des commits |
| **Dépendances** | [[SBOM & inventaire (Syft, OSV)|SBOM]], scan, ingestion OSS maîtrisée |
| **Intégration (CI)** | [[Sécuriser un pipeline (principes)|build sécurisé]], provenance, secrets |
| **Release / distribution** | [[Signature & provenance (Sigstore, SLSA)|signature]], registres maîtrisés |
| **Runtime / orchestration** | [[Sécurité des conteneurs (menaces & principes)|durcissement conteneurs]], [[Santé, ressources & namespaces|K8s]], isolation |
| **Cloud** | [[Le contrôle d'accès (IAM)|IAM]], chiffrement, journalisation, inventaire |

## La culture (le plus important)

> [!tip] La sécurité est d'abord humaine
> Les meilleurs outils ne servent à rien sans **culture**. Les piliers culturels du DevSecOps :
> - **Ownership / shift-left** : chaque équipe est responsable de **sa** sécurité (pas « le problème des autres »).
> - **Formation & sensibilisation** : la plupart des [[Les incidents marquants (leçons)|incidents]] exploitent l'humain (phishing, mainteneur naïf).
> - **Sans blâme** (*blameless*) : les post-mortems cherchent la **cause racine**, pas un coupable → on apprend au lieu de cacher.
> - **Métriques de pilotage** : mesurer pour progresser (temps de correction des vulnérabilités, couverture des scans…).

## Points clés

- **DevSecOps** = sécurité **intégrée** dans tout le cycle (≠ audit final) ; mot d'ordre **shift-left** + automatiser.
- Méthode : **inventaire → menaces → prioriser → automatiser → mesurer → améliorer** (cycle continu).
- **Commencer petit**, traiter les risques majeurs, itérer (la maturité se construit).
- Référentiel : couvrir **tous** les maillons (poste, source, dépendances, CI, release, runtime, cloud).
- La **culture** prime : ownership, formation, **sans blâme**, métriques.

## Liens

- [[Les principes de la sécurité]] · [[La modélisation des menaces]] · [[La sécurité de la supply chain]]
- [[Sécuriser un pipeline (principes)]] · [[Conformités & normes (ISO 27001, NIS2, SLSA)]]
- [[🔐 Sécuriser (MOC)]]
