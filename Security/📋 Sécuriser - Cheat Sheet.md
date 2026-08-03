---
created: 24.06.2026 | 19:00
tags:
  - securite
  - cheatsheet
---
# 📋 Sécuriser — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🔐 Sécuriser (MOC)]].

## Principes → [[Les principes de la sécurité]] · [[La modélisation des menaces]]

```
CIA : Confidentialité · Intégrité · Disponibilité  (qualifier tout risque)
moindre privilège · défense en profondeur · zero trust · fail securely · shift-left
secure by design + sécurité = PROCESSUS continu
THREAT MODELING : schématiser → STRIDE → atténuer → vérifier
STRIDE : Spoofing · Tampering · Repudiation · Info disclosure · DoS · Elevation
risque = probabilité × impact → atténuer / accepter / transférer / éviter
```

## Accès & durcissement → [[Le contrôle d'accès (IAM)]] · [[Durcir un système Linux]] · [[OS immuable (NixOS)]]

```
authn (qui es-tu) ≠ authz (as-tu le droit) · MFA (TOTP/FIDO2 > SMS) · RBAC · SSO (OIDC/SAML)
SSH : PermitRootLogin no · PasswordAuthentication no (clés) — TESTER avant de couper
fail2ban (anti-bruteforce) · MAJ auto (failles connues) · réduire services/ports
CIS Benchmarks · audit : cinc-auditor / lynis · automatiser (IaC)
OS immuable (NixOS, Talos) : base read-only, déclaratif, rollback, pas de dérive
```

## Secrets → [[Gérer les secrets]] · [[HashiCorp Vault]]

```
JAMAIS en clair (code/Git/image) -> committé = COMPROMIS (révoquer)
injecter au RUNTIME · rotation · scope minimal · chiffré · audit
.env (dev) < secrets plateforme < Vault < OIDC/secrets dynamiques
versionner du chiffré : SOPS, Sealed Secrets
Vault : engines KV / Database (DYNAMIQUE) / PKI / Transit · seal/unseal · policies
```

## Supply chain → [[La sécurité de la supply chain]] · [[SBOM & inventaire (Syft, OSV)]] · [[Signature & provenance (Sigstore, SLSA)]]

```
chaîne : source → deps → build(CI) → artefact → registre → déploiement → runtime
attaques : dépendance vérolée · typosquatting · dependency confusion · build compromise
3 piliers : INVENTAIRE (SBOM) · PROVENANCE (signature/SLSA) · MAÎTRISE des entrées (épinglage)

syft <img> -o cyclonedx-json        # générer un SBOM
grype <img> / osv-scanner --lockfile ...   # scanner les CVE
cosign sign / verify <img>          # Sigstore (keyless, OIDC) ; Rekor = journal public
SLSA : niveaux de garantie de provenance · policy d'admission (refuser non-signé)
épingler (lockfiles, digests, SHA) · se méfier des MAJ aveugles
incidents : SolarWinds, event-stream, xz, Codecov, dependency-confusion, polyfill
```

## Socle DevSecOps → [[Le socle DevSecOps (référentiel & méthode)]] · [[Conformités & normes (ISO 27001, NIS2, SLSA)]]

```
DevSecOps = sécurité INTÉGRÉE (shift-left, automatiser) ≠ audit final
méthode : inventaire → menaces → prioriser → automatiser → mesurer → améliorer (continu)
culture : ownership · formation · SANS BLÂME · métriques
conformité ≠ sécurité (mais se renforcent) ; compliance as code
normes : ISO 27001 (volontaire) · NIS2/DORA/CRA/RGPD (obligatoire UE) · SLSA · PCI-DSS · HDS
```

## Par couches (checklist) → [[Sécurité réseau & conteneurs (synthèse)]]

```
RÉSEAU : pare-feu default-deny · segmentation · TLS partout
HÔTE   : SSH durci · à jour · MFA · moindre privilège
CONTENEUR : non-root · cap-drop · images scannées + SIGNÉES · secrets au runtime
CHAÎNE : deps épinglées + scannées · CI à privilège minimal
TRANSVERSE : moindre privilège · logs/détection · sauvegardes testées
```
