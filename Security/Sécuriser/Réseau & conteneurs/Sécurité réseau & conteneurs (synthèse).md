---
created: 24.06.2026 | 19:00
tags:
  - securite
  - reseau
  - conteneurs
  - synthese
---
# Sécurité réseau & conteneurs (synthèse)

> Note **carrefour** : la sécurité réseau et conteneurs a été traitée **en contexte** dans les sections Réseaux, Conteneurisation et Systèmes. Cette note les **rassemble par couche** (vue [[Sécurité des conteneurs (menaces & principes)|4C]]) pour servir de checklist, sans dupliquer.

## La sécurité par couches (du réseau à l'application)

```
RÉSEAU → HÔTE → CONTENEUR/RUNTIME → APPLICATION
  chaque couche durcie indépendamment ([[Les principes de la sécurité|défense en profondeur]])
```

## Couche réseau

| Mesure | Note de référence |
|---|---|
| Pare-feu `default deny`, n'exposer que le nécessaire | [[Pare-feu (firewall & UFW)]] |
| Segmentation (VLAN, DMZ), isolation | [[Sécuriser un réseau (segmentation & bonnes pratiques)]] |
| Chiffrer en transit (TLS, VPN, SSH) | [[HTTP & HTTPS (le web)]] · [[Le shell & se connecter (SSH)]] |
| Reconnaissance / audit (scan de ports) | [[Capture & scan (tcpdump, Wireshark, nmap)|nmap]] |
| Menaces réseau (ARP/DHCP/DNS spoofing, MITM) | [[Sécuriser un réseau (segmentation & bonnes pratiques)]] |

> Rappel : `nmap` et la capture de trafic ne s'utilisent **que** sur ce qui t'appartient / en lab / sur mandat ([[Capture & scan (tcpdump, Wireshark, nmap)|cadre légal]]).

## Couche hôte

| Mesure | Note |
|---|---|
| Durcissement (SSH, fail2ban, MAJ, CIS) | [[Durcir un système Linux]] |
| Moindre privilège (non-root, sudo) | [[sudo & élévation de privilèges]] · [[Les permissions (chmod, chown)]] |
| OS immuable (surface minimale) | [[OS immuable (NixOS)]] |
| Contrôle d'accès (MFA, IAM) | [[Le contrôle d'accès (IAM)]] |

## Couche conteneur / runtime

| Mesure | Note |
|---|---|
| Principes & menaces (noyau partagé, 4C) | [[Sécurité des conteneurs (menaces & principes)]] |
| Durcir (non-root, cap-drop, read-only, rootless) | [[Durcir images & exécution]] |
| Scanner les images (CVE) | [[Scanner les images (Trivy) & supply chain]] |
| Isolation Kubernetes (RBAC, network policies, probes) | [[Santé, ressources & namespaces]] |
| Politique d'admission (n'exécuter que du signé) | [[Signature & provenance (Sigstore, SLSA)]] |

## Couche application & chaîne

| Mesure | Note |
|---|---|
| Code sûr, validation des entrées, threat modeling | [[La modélisation des menaces]] |
| Secrets hors du code | [[Gérer les secrets]] · [[HashiCorp Vault]] |
| Pipeline sécurisé (OIDC, permissions, pinning) | [[Sécuriser un pipeline (principes)]] · [[Pièges de sécurité GitHub Actions]] |
| Supply chain (SBOM, signature, SLSA) | [[La sécurité de la supply chain]] |

## La checklist condensée

> [!tip] « Suis-je raisonnablement protégé ? »
> - **Réseau** : pare-feu default-deny ? rien d'inutile exposé ? TLS partout ?
> - **Hôte** : SSH durci (clés, no-root) ? à jour ? MFA ?
> - **Conteneur** : non-root ? images scannées + signées ? secrets injectés au runtime ?
> - **Chaîne** : dépendances épinglées + scannées ? CI à privilège minimal ?
> - **Transverse** : moindre privilège ? logs/détection ? sauvegardes testées ?

## Points clés

- La sécurité réseau/conteneurs se pense **par couches** (réseau → hôte → conteneur → app), en **défense en profondeur**.
- Chaque couche a ses notes dédiées (cette note est l'**index** transversal).
- **Réseau** : default deny, segmentation, chiffrement. **Hôte** : durcissement, moindre privilège. **Conteneur** : non-root, scan, signature. **Chaîne** : secrets, pipeline, supply chain.
- Utiliser la **checklist** comme revue rapide de posture.

## Liens

- [[Sécurité des conteneurs (menaces & principes)]] · [[Sécuriser un réseau (segmentation & bonnes pratiques)]] · [[Durcir un système Linux]]
- [[Les principes de la sécurité]] · [[La sécurité de la supply chain]]
- [[🔐 Sécuriser (MOC)]]
