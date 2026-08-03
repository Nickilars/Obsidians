---
created: 24.06.2026 | 18:30
tags:
  - securite
  - durcissement
  - linux
  - hardening
---
# Durcir un système Linux

## Qu'est-ce que le durcissement

Le <mark style="background: #ADCCFFA6;">durcissement</mark> (*hardening*) consiste à **réduire la surface d'attaque** d'un système et à le configurer de façon **sûre par défaut**. Un Linux fraîchement installé n'est pas durci : services inutiles actifs, SSH permissif, etc. On applique le [[Les principes de la sécurité|moindre privilège + réduction de surface]] de manière systématique.

## Les chantiers prioritaires

### 1. SSH — la porte d'entrée à verrouiller

[[Le shell & se connecter (SSH)|SSH]] est la cible n°1 d'un serveur exposé. Durcir `/etc/ssh/sshd_config` :

```
PermitRootLogin no              # interdire la connexion directe en root
PasswordAuthentication no       # clés UNIQUEMENT (pas de mot de passe)
Port 2222                       # (optionnel) port non standard = moins de bruit
AllowUsers nicolas              # liste blanche d'utilisateurs
```

> [!danger] Tester avant de fermer la session
> Avant `systemctl restart sshd` avec `PasswordAuthentication no` : **vérifie que ta clé fonctionne** (garde une session ouverte). Sinon tu peux te **verrouiller dehors**. Réflexe : ouvrir une 2ᵉ connexion de test avant de couper la première.

### 2. fail2ban — bloquer le bruteforce

**fail2ban** surveille les [[Les journaux (journald & journalctl)|logs]] (ex. `/var/log/auth.log`) et **bannit** (via le [[Pare-feu (firewall & UFW)|pare-feu]]) les IP qui multiplient les échecs de connexion.

```bash
sudo apt install fail2ban
# jail SSH activée par défaut → bannit après N tentatives échouées
sudo fail2ban-client status sshd
```

### 3. Mises à jour — patcher en continu

> La majorité des intrusions exploitent des failles **connues et non corrigées**. Garder le système à jour ([[Gérer les paquets (apt & dnf)|apt/dnf upgrade]]) est du durcissement de base. Activer les **mises à jour de sécurité automatiques** (`unattended-upgrades`).

### 4. Réduire la surface

| Action | Pourquoi |
|---|---|
| Désinstaller les services inutiles | moins de [[TCP, UDP & les ports|ports]] ouverts à attaquer |
| [[Pare-feu (firewall & UFW)|Pare-feu]] `default deny` | n'exposer que le nécessaire |
| Désactiver les protocoles obsolètes (Telnet, FTP) | non chiffrés |
| `ss -tulnp` régulièrement | vérifier ce qui écoute |

### 5. Comptes & privilèges

- Pas de connexion **root** directe → [[sudo & élévation de privilèges|sudo]] avec traçabilité.
- [[Le contrôle d'accès (IAM)|MFA]] sur les accès sensibles.
- Désactiver les comptes inutilisés ; mots de passe forts.

## Automatiser & auditer : les benchmarks CIS

Plutôt que tout faire à la main, on suit des **référentiels** de durcissement reconnus :

| Référentiel | Quoi |
|---|---|
| **CIS Benchmarks** | guides de durcissement détaillés par OS/produit (la référence) |
| **DISA STIG** | équivalent (secteur public/défense) |

On **vérifie** la conformité avec des outils :

```bash
# auditer un système contre un profil CIS
cinc-auditor exec <profil-cis>     # (fork open source d'InSpec)
lynis audit system                 # audit de durcissement généraliste
```

> [!tip] Durcir avec l'Infra as Code
> En pratique, on n'applique pas le durcissement manuellement serveur par serveur : on l'**automatise** (Ansible, scripts) pour que **tous** les serveurs soient durcis de façon identique et reproductible (section Infra as Code à venir). On **audite** ensuite avec cinc-auditor/Lynis.

## Au-delà : durcissement noyau & MAC

- **seccomp**, **AppArmor**/**SELinux** : limiter ce que les processus peuvent faire ([[Durcir images & exécution|déjà vu côté conteneurs]]).
- Chiffrement du disque (LUKS) pour la confidentialité au repos.

## Points clés

- **Durcissement** = réduire la surface + config sûre par défaut (moindre privilège appliqué au système).
- **SSH** : `PermitRootLogin no`, clés only — **tester avant de couper la session**.
- **fail2ban** (anti-bruteforce), **mises à jour** auto (failles connues), réduire les services/ports.
- Suivre les **CIS Benchmarks** ; auditer avec **cinc-auditor**/**Lynis**.
- **Automatiser** le durcissement (IaC) pour la cohérence ; durcissement noyau (seccomp/AppArmor/SELinux).

## Liens

- [[Les principes de la sécurité]] · [[Le shell & se connecter (SSH)]] · [[Pare-feu (firewall & UFW)]] · [[sudo & élévation de privilèges]]
- [[Gérer les paquets (apt & dnf)]] · [[Durcir images & exécution]] · [[OS immuable (NixOS)]]
- [[🔐 Sécuriser (MOC)]]
