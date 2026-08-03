---
created: 24.06.2026 | 19:00
tags:
  - securite
  - conformite
  - normes
---
# Conformités & normes (ISO 27001, NIS2, SLSA)

## Pourquoi la conformité

Au-delà des bonnes pratiques techniques, des **cadres** (normes, réglementations) imposent ou recommandent un niveau de sécurité — parfois **obligatoire légalement**, parfois exigé par les clients. La <mark style="background: #ADCCFFA6;">conformité</mark> (*compliance*) = prouver qu'on respecte un référentiel donné.

> [!tip] Conformité ≠ sécurité (mais elles se renforcent)
> Être conforme ne rend pas **automatiquement** sûr (on peut cocher des cases sans vraie protection), et être sûr ne suffit pas à être conforme (il faut **documenter/prouver**). L'idéal : une sécurité **réelle** ([[Le socle DevSecOps (référentiel & méthode)|socle DevSecOps]]) qui produit naturellement les preuves de conformité.

## Normes vs réglementations

| Type | Caractère | Exemples |
|---|---|---|
| **Norme / standard** | volontaire (certification) | ISO 27001, SLSA, PCI-DSS |
| **Réglementation** | **obligatoire** (loi) | NIS2, DORA, RGPD, CRA |

## Les cadres à connaître

| Cadre | Domaine |
|---|---|
| **ISO 27001** | management de la sécurité de l'information (SMSI) — la **certification** de référence mondiale |
| **NIS2** | directive UE : cybersécurité des entités **essentielles/importantes** (obligatoire) |
| **DORA** | résilience opérationnelle du **secteur financier** (UE) |
| **RGPD** | protection des **données personnelles** (UE) |
| **CRA** (*Cyber Resilience Act*) | sécurité des **produits** numériques (UE) — impose notamment des SBOM |
| **PCI-DSS** | données de **cartes bancaires** |
| **SecNumCloud** | qualification cloud de confiance (ANSSI, France) |
| **HDS** | hébergement de **données de santé** (France) |
| **[[Signature & provenance (Sigstore, SLSA)|SLSA]]** | niveaux de garantie de la **supply chain** |

> Pour un contexte donné (santé → HDS, finance → DORA, cloud souverain → SecNumCloud), un ou plusieurs de ces cadres s'appliquent. **NIS2** et le **CRA** élargissent fortement les obligations en Europe.

## Comment la sécurité technique nourrit la conformité

Les pratiques déjà vues **produisent** les preuves attendues par les normes :

| Pratique technique | Sert la conformité |
|---|---|
| [[Le contrôle d'accès (IAM)|IAM/MFA/RBAC]] | contrôle d'accès exigé (ISO, PCI-DSS) |
| [[Les journaux (journald & journalctl)|Logs/audit]] | journalisation et traçabilité |
| [[SBOM & inventaire (Syft, OSV)|SBOM]] | exigé par le **CRA** ; inventaire des actifs |
| [[Signature & provenance (Sigstore, SLSA)|Signature/SLSA]] | intégrité de la supply chain |
| [[Méthode de dépannage|Gestion d'incident]] | procédures de réponse (NIS2, DORA) |
| [[Gérer les secrets|Chiffrement/secrets]] | protection des données |

> [!tip] « Compliance as code »
> On automatise la **vérification** de conformité comme le reste : [[Durcir un système Linux|cinc-auditor/Lynis]] testent un système contre un profil (CIS), des outils scannent les configs cloud/IaC. La conformité devient **continue et mesurable**, pas un audit annuel ponctuel.

## Points clés

- **Conformité** = prouver le respect d'un cadre ; **norme** (volontaire : ISO 27001, SLSA, PCI-DSS) vs **réglementation** (obligatoire : NIS2, DORA, RGPD, CRA).
- Le cadre dépend du contexte : **NIS2/CRA** (UE, large), **DORA** (finance), **HDS** (santé), **SecNumCloud** (cloud souverain).
- **Conformité ≠ sécurité** : viser la sécurité réelle qui **produit** les preuves.
- Les pratiques techniques (IAM, logs, SBOM, signature, secrets) **alimentent** la conformité.
- **Compliance as code** : vérification automatisée et continue (cinc-auditor, scanners de config).

## Liens

- [[Le socle DevSecOps (référentiel & méthode)]] · [[La sécurité de la supply chain]] · [[Signature & provenance (Sigstore, SLSA)]]
- [[Durcir un système Linux]] · [[Le contrôle d'accès (IAM)]]
- [[🔐 Sécuriser (MOC)]]
