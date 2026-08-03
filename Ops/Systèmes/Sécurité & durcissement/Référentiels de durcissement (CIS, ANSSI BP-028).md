---
created: 03.08.2026 | 09:38
tags:
  - linux
  - securite
  - durcissement
  - conformite
---

# Référentiels de durcissement (CIS, ANSSI BP-028)

Les référentiels de durcissement transforment les [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]] en listes de contrôles vérifiables : les **CIS Benchmarks** (industrie, internationaux) et le guide **ANSSI-BP-028** (France, 4 niveaux). Leur application s'audite avec les outils décrits dans [[Auditer un serveur (OpenSCAP, Lynis)]].

## CIS Benchmarks

Recommandations standardisées publiées par le **Center for Internet Security** (fondé en 2000) pour configurer OS et logiciels de façon sécurisée. Un benchmark typique compte **plus de 250 contrôles** — d'où le besoin d'automatisation : la vérification manuelle prend des heures, produit des oublis, et les configurations dérivent entre deux audits. La conformité est en outre exigée par PCI-DSS, ISO 27001, HDS, SOC 2 ou NIS2.

### Grands thèmes couverts

- **Moindre privilège** : n'accorder que les permissions nécessaires (pas de root pour lire un fichier).
- **Services inutiles** : désinstaller/désactiver ce qui est activé par défaut sans être essentiel (ex. telnet).
- **Gestion des accès** : authentification forte, mots de passe ≥ 12 caractères, préférer les clés SSH — voir [[Durcir SSH]].
- **Journalisation** : tracer échecs de connexion, modifications de fichiers système, accès non autorisés — voir [[auditd (journalisation d'audit)]].
- **Patch management** : maintenir les systèmes à jour, idéalement de façon automatisée.

### Niveaux et profils

| Niveau | Philosophie | Exemple SSH |
|---|---|---|
| **L1** | Sécurité de base, sans impact significatif sur les performances | Authentification par clés publiques obligatoire |
| **L2** | Restrictif, sécurité prioritaire même au prix d'impacts opérationnels | Interdire SSH root, restreindre via `AllowUsers` |

S'y ajoutent des profils **Server** (infrastructure) et **Workstation** (postes de travail). Les PDF sont téléchargeables gratuitement via un compte CIS WorkBench.

> [!warning] Ne jamais appliquer un profil L2 d'un bloc en production
> Un L2 complet casse des serveurs : services essentiels désactivés, `/tmp` en `noexec` (casse `pip` et certains installeurs — voir [[Durcir les points de montage (noexec, nosuid, nodev)]]), durcissement PAM/sudo avec risque de **lock-out administrateur**. La méthode : auditer d'abord, profiler par rôle de machine, documenter les exemptions, tester sur VM jetable, appliquer par section.

### CIS-CAT : l'outil officiel

CIS-CAT **évalue** la conformité et génère des rapports (avec, pour chaque écart, la procédure de remédiation en texte) — il **n'applique aucun correctif**. La remédiation automatisée (CIS Build Kit : scripts Linux, GPO Windows) est réservée à l'adhésion payante **CIS SecureSuite**.

| Version | Caractéristiques |
|---|---|
| CIS-CAT Lite (gratuit) | Quelques benchmarks seulement (Ubuntu côté Linux), GUI, rapport HTML — point de départ, insuffisant pour un parc hétérogène |
| CIS-CAT Pro (payant) | Plateformes étendues (Docker, Kubernetes…), rapports personnalisables, intégration conformité, support |

### Outils alternatifs et complémentaires

```bash
# OpenSCAP : audit selon un profil SCAP (ex. CentOS 7)
oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_standard \
  /usr/share/xml/scap/ssg/content/ssg-centos7-ds.xml

# Lynis : audit générique Linux/Unix (au-delà du seul CIS)
sudo lynis audit system

# Chef InSpec : conformité en code, profil communautaire dev-sec
inspec exec https://github.com/dev-sec/linux-baseline
```

**Ansible Lockdown** : rôles Ansible implémentant les CIS Benchmarks (rôles maintenus : `UBUNTU22-CIS`, `UBUNTU24-CIS`, `RHEL9-CIS` ; les rôles `ubuntu1804-cis` et antérieurs sont archivés).

```yaml
- hosts: all
  roles:
    - role: UBUNTU22-CIS
      vars:
        audit_only: true   # mode audit sans modification ; false pour remédier
```

> [!info] Le `--check` d'Ansible n'est pas garanti par ces rôles : utiliser la variable `audit_only` à la place.

**Rudder** (Enterprise, plugin payant) va au-delà de l'audit : en mode **Enforce**, l'agent détecte et **corrige automatiquement les écarts toutes les 5 minutes** (250+ contrôles CIS sur RHEL 8/9, Ubuntu 20.04/22.04, Debian 11/12). Exemple : si `MaxAuthTries` passe de 4 à 6 dans `sshd_config`, OpenSCAP/Lynis le signaleront au prochain audit, Rudder le rétablit en moins de 5 minutes.

## ANSSI-BP-028

Guide français de l'ANSSI (v2.0, octobre 2022, **80 recommandations**) pour durcir un système Linux déjà installé : réduire ce qu'un attaquant peut atteindre et accomplir. Il repose sur trois principes : **minimisation**, **moindre privilège**, **défense en profondeur**.

### Les quatre niveaux (cumulatifs)

| Niveau | Nom | Cible | Effort indicatif |
|---|---|---|---|
| **M** | Minimal | Tous les serveurs | 1–2 h |
| **I** | Intermédiaire | Serveurs de production | 2–4 h (cumulé) |
| **R** | Renforcé | Services exposés à Internet | 4–8 h (cumulé) |
| **E** | Élevé | Infrastructures critiques, données sensibles | 1–2 j (cumulé) |

Atteindre le niveau I suppose d'avoir d'abord appliqué tout le niveau M. Chaque recommandation se lit `R61  M . . .  Titre` : identifiant (utilisé dans les tickets et audits), niveaux applicables, titre. Monter en niveau signifie **resserrer la mise en œuvre**, pas découvrir de nouveaux contrôles.

### Démarche en 4 phases

**1. Auditer l'état initial** (un système fraîchement installé score 50–65 avec Lynis ; 80–85 après niveau I) :

```bash
sudo apt install lynis            # dnf install lynis sur RHEL
sudo lynis audit system
cat /var/log/lynis-report.dat     # résultats détaillés
```

**2. Niveau M** — quelques recommandations phares :

```bash
# R61 : mises à jour régulières + automatisation
sudo apt update && sudo apt upgrade -y
sudo apt install unattended-upgrades && sudo dpkg-reconfigure unattended-upgrades

# R9 : ASLR (doit retourner 2)
cat /proc/sys/kernel/randomize_va_space
echo "kernel.randomize_va_space = 2" | sudo tee -a /etc/sysctl.conf

# R14 : désactiver les core dumps setuid (doit retourner 0)
echo "fs.suid_dumpable = 0" | sudo tee -a /etc/sysctl.conf

# R31 : mot de passe root fort (≥ 15 caractères, 4 classes)
sudo passwd root

# R59 : dépôts officiels uniquement
cat /etc/apt/sources.list && ls /etc/apt/sources.list.d/

# R62 : supprimer les services inutiles
systemctl list-units --type=service --state=running
sudo systemctl stop avahi-daemon && sudo systemctl disable avahi-daemon
```

**3. Niveau I** — durcissement noyau/réseau via `/etc/sysctl.d/99-hardening.conf` :

```bash
sudo tee /etc/sysctl.d/99-hardening.conf << 'EOF'
# R12 : réseau
net.ipv4.ip_forward = 0
net.ipv4.conf.all.rp_filter = 1              # anti-spoofing
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.tcp_syncookies = 1                  # anti-DDoS SYN
net.ipv4.conf.all.log_martians = 1
# R9 : noyau
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
fs.protected_symlinks = 1
fs.protected_hardlinks = 1
kernel.sysrq = 0
# R13 : IPv6 si inutilisé
net.ipv6.conf.all.disable_ipv6 = 1
EOF
sudo sysctl --system
```

Autres chantiers du niveau I : permissions des fichiers sensibles (R50), sudo par groupe dédié + journalisation (R38/R39 — voir [[Déléguer & durcir sudo (sudoers)]]), pare-feu en refus par défaut (R78) :

```bash
# UFW : tout refuser en entrée, autoriser SSH AVANT d'activer
sudo ufw default deny incoming && sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable
```

**4. Vérifier** : relancer `lynis audit system` et comparer le score, ou auditer spécifiquement le profil ANSSI avec OpenSCAP :

```bash
sudo oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_anssi_bp28_enhanced \
  --results results.xml --report rapport.html \
  /usr/share/xml/scap/ssg/content/ssg-debian12-ds.xml
```

### Recommandations à connaître

| Code | Sujet | Vérification |
|---|---|---|
| R3 | Secure Boot UEFI | `mokutil --sb-state` |
| R5 | Mot de passe GRUB | Config bootloader |
| R10 | Verrouiller le chargement de modules | `cat /proc/sys/kernel/modules_disabled` |
| R28 | Partitionnement type (`noexec,nosuid,nodev`) | [[Durcir les points de montage (noexec, nosuid, nodev)]] |
| R46 | SELinux / AppArmor | `getenforce` / `aa-status` |
| R56 | Chasse aux setuid/setgid | `find / -perm /6000 -type f` |
| R73 | Journalisation auditd | [[auditd (journalisation d'audit)]] |
| R79 | Durcissement SSH | [[Durcir SSH]] |
| R80 | Réduire la surface des services | `ss -tlnp` |

> [!warning] Pièges de mise en œuvre
> - **Jamais `chmod 700 /etc/ssh`** : cela casse le client SSH des utilisateurs non-root (lecture de `ssh_config` / `ssh_known_hosts`).
> - `sysctl -w` est immédiat mais **non persistant** : toujours écrire dans `/etc/sysctl.d/`.
> - Autoriser SSH dans le pare-feu **avant** de l'activer, sous peine de perdre la main.
> - Sur Debian/Ubuntu, `/etc/shadow` appartient à `root:shadow` en `640` : retirer ce groupe casse l'authentification PAM (`unix_chkpwd`).
> - `kernel.modules_disabled=1` bloque **tout** chargement de module jusqu'au reboot, y compris les pilotes légitimes.

## CIS vs STIG vs ANSSI-BP-028

| Aspect | CIS | STIG | ANSSI-BP-028 |
|---|---|---|---|
| Origine | Industrie (CIS) | DoD américain | ANSSI (France) |
| Flexibilité | L1/L2, adaptable par rôle | Rigide | 4 niveaux cumulatifs M/I/R/E |
| Format | PDF + XML SCAP | PDF + SCAP | Guide structuré + profils SCAP |

## Points clés

- **CIS Benchmarks = 250+ contrôles par plateforme**, en deux niveaux : L1 (sûr) et L2 (strict, risque de casse).
- **CIS-CAT évalue, ne remédie pas** ; la remédiation automatique est un produit payant (SecureSuite/Build Kit).
- **Alternatives open source** : OpenSCAP (profils cis/anssi), Lynis, Ansible Lockdown (`audit_only`), InSpec dev-sec.
- **ANSSI-BP-028 v2.0 : 80 recommandations, 4 niveaux cumulatifs** (M → I → R → E) identifiées par code Rxx.
- **Méthode : auditer → niveau M → niveau I → re-auditer**, par section et jamais un profil entier d'un bloc.
- **Persistance sysctl dans `/etc/sysctl.d/`**, pare-feu en deny by default avec SSH autorisé avant activation.
- **Rudder Enforce corrige la dérive automatiquement toutes les 5 minutes** ; Lynis/OpenSCAP ne font que constater.
- **La conformité se maintient dans le temps** : audits mensuels planifiés et surveillance de la dérive.

## Liens

- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[Auditer un serveur (OpenSCAP, Lynis)]]
- [[Déléguer & durcir sudo (sudoers)]]
- [[Durcir les points de montage (noexec, nosuid, nodev)]]
- [[auditd (journalisation d'audit)]]
- [[Durcir SSH]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [CIS Benchmarks](https://blog.stephane-robert.info/docs/securiser/durcissement/cis-benchmarks/), [ANSSI BP-028](https://blog.stephane-robert.info/docs/securiser/durcissement/anssi-bp-28/)
