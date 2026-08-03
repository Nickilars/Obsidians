---
created: 24.06.2026 | 18:00
tags:
  - securite
  - moc
  - index
---
# 🔐 Sécuriser (DevSecOps) — Carte d'apprentissage

> Domaine **Sécurité** du vault. **MOC** = sommaire et **parcours**. Source : [Sécuriser — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/securiser/).
> Section transverse construite par **sous-thèmes** (A → F) ; elle **consolide** les notes de sécurité dispersées dans Dev/Ops et ajoute ce qui manque.

## 🚧 A. Fondamentaux — *les principes*

1. [[Les principes de la sécurité]] — CIA, défense en profondeur, moindre privilège, zero trust
2. [[La modélisation des menaces]] — threat modeling, STRIDE, surface d'attaque

## ✅ B. Accès & durcissement

3. [[Le contrôle d'accès (IAM)]] — authn/authz, MFA, RBAC, SSO
4. [[Durcir un système Linux]] — SSH, fail2ban, CIS, audit
5. [[OS immuable (NixOS)]] — base read-only, déclaratif, intégrité

## ✅ C. Gestion des secrets

6. [[Gérer les secrets]] — jamais en clair, rotation, approches
7. [[HashiCorp Vault]] — coffre central, secrets dynamiques

## ✅ D. Supply chain

8. [[La sécurité de la supply chain]] — la menace n°1, la chaîne, contre-mesures
9. [[SBOM & inventaire (Syft, OSV)]] — connaître ses composants, scanner
10. [[Signature & provenance (Sigstore, SLSA)]] — signer, vérifier, SLSA
11. [[Les incidents marquants (leçons)]] — SolarWinds, xz… et leurs leçons

## ✅ E. Socle DevSecOps

12. [[Le socle DevSecOps (référentiel & méthode)]] — shift-left, méthode, culture
13. [[Conformités & normes (ISO 27001, NIS2, SLSA)]] — cadres & compliance as code

## ✅ F. Réseau & conteneurs

14. [[Sécurité réseau & conteneurs (synthèse)]] — la sécurité par couches (checklist)

## 📋 Mémo

- [[📋 Sécuriser - Cheat Sheet]] — principes, accès, secrets, supply chain, socle, checklist

## 🔗 Déjà dans le vault (sécurité dispersée — cette section fédère)

- [[Sécurité des conteneurs (menaces & principes)]] · [[Durcir images & exécution]] · [[Scanner les images (Trivy) & supply chain]]
- [[Sécuriser un réseau (segmentation & bonnes pratiques)]] · [[Pare-feu (firewall & UFW)]]
- [[Sécuriser un pipeline (principes)]] · [[Pièges de sécurité GitHub Actions]]
- [[sudo & élévation de privilèges]] · [[Les permissions (chmod, chown)]] · [[Le shell & se connecter (SSH)]]
- **TryHackMe** (pratique offensive/défensive) : dossier `Security/TryHackMe/`

## ⬆️ Remonter

- [[🗺️ Carte du savoir]]
