---
created: 03.08.2026 | 10:05
tags:
  - linux
  - securite
  - durcissement
  - audit
---

# Auditer un serveur (OpenSCAP, Lynis)

Avant et après tout durcissement, il faut mesurer : **OpenSCAP** audite la conformité à des référentiels reconnus (CIS, ANSSI-BP-028, PCI-DSS, STIG) via le protocole SCAP, tandis que **Lynis** fournit un audit rapide avec recommandations concrètes. Les deux outillent la démarche décrite dans [[Référentiels de durcissement (CIS, ANSSI BP-028)]].

## OpenSCAP

### Concepts

| Terme | Définition |
|---|---|
| **SCAP** | Security Content Automation Protocol — suite de normes NIST pour automatiser l'évaluation de conformité |
| **XCCDF** | Format XML décrivant les listes de contrôle de configuration (ex. « `sshd_config` contient `PermitRootLogin no` ») |
| **OVAL** | Langage standardisé décrivant les vulnérabilités — détecte les **CVE**, là où XCCDF valide la **configuration** |
| **DataStream** | Fichier `-ds.xml` combinant XCCDF, tests OVAL et profils multiples (ex. `ssg-rhel9-ds.xml`) |

Profils disponibles : CIS Level 1 (production générale — **toujours commencer là**), CIS Level 2 (strict), PCI-DSS, ANSSI-BP-028 (4 niveaux minimal → high), DISA STIG.

### Installation

```bash
# RHEL / Rocky / AlmaLinux
dnf install -y openscap-scanner scap-security-guide

# Debian 11/12
apt install -y openscap-scanner ssg-base ssg-debian ssg-debderived

# Ubuntu : compilation depuis ComplianceAsCode requise
git clone https://github.com/ComplianceAsCode/content.git && cd content
./build_product ubuntu2404
cp build/ssg-ubuntu*.xml /usr/share/xml/scap/ssg/content/

# Vérifier
oscap --version
ls /usr/share/xml/scap/ssg/content/
```

### Lancer un audit

```bash
# 1. Lister les profils du datastream (copier l'Id exact, pas le titre !)
oscap info /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml

# 2. Auditer (ex. CIS L1 sur RHEL 9)
oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \
  --report rapport-cis-l1.html \          # rapport HTML lisible
  --results resultats-cis-l1.xml \        # XML pour traitement automatisé
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
```

> [!info] Le datastream est spécifique à la distribution (`ssg-rhel9-ds.xml`, `ssg-debian12-ds.xml`…). Une faute de frappe dans l'Id du profil fait échouer l'audit.

### Interpréter les résultats

| Statut | Sens | Action |
|---|---|---|
| `pass` | Règle respectée | Aucune |
| `fail` | Règle non respectée | Corriger |
| `notapplicable` | Hors périmètre du système | Aucune |
| `notchecked` | Non vérifiée automatiquement | Vérif manuelle |
| `error` | Erreur d'exécution | Diagnostiquer |

Codes de sortie : `0` = tout passe, `1` = erreur d'exécution, `2` = au moins une règle échoue (pratique pour scripter des alertes ; en Ansible, poser `failed_when: false`).

### Scanner les CVE (OVAL éditeur)

> [!warning] `oscap oval eval` sur le SSG évalue la configuration, pas les CVE. Pour un vrai scan de vulnérabilités, télécharger le flux OVAL de l'éditeur (AlmaLinux : `security.almalinux.org/oval/`, Debian : `www.debian.org/security/oval/`, RHEL : `security.access.redhat.com/data/oval/v2/`).

```bash
wget -O alma9.xml.bz2 https://security.almalinux.org/oval/org.almalinux.alsa-9.xml.bz2
bunzip2 alma9.xml.bz2
oscap oval eval --report rapport-cve.html alma9.xml
```

### Remédiation : générer, relire, tester

> [!warning] Ne jamais utiliser `--remediate` en production
> Cette option applique les correctifs **pendant le scan**, sans relecture — risque de verrouillage (ex. SSH durci pendant que vous êtes connecté par mot de passe).

```bash
# Générer un script bash de remédiation (à RELIRE puis tester)
oscap xccdf generate fix \
  --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \
  --fix-type bash --output remediation.sh \
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml

# Ou un playbook Ansible (recommandé : idempotent, versionnable en Git)
oscap xccdf generate fix --fix-type ansible --output remediation.yml \
  --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
```

### Personnalisation et automatisation

- **SCAP Workbench** (GUI, paquet `scap-workbench`) : désactiver des règles, modifier des seuils, exporter un profil personnalisé.
- **Tailoring** : `oscap xccdf eval --tailoring-file mon-tailoring.xml ...`
- **Planification** : cron hebdomadaire ou timer systemd (`OnCalendar=weekly`, `Persistent=true`) exécutant l'audit et déposant le rapport dans `/var/log/openscap/`.
- **Mise à jour des définitions** : `dnf update scap-security-guide` / `apt upgrade ssg-debian ssg-base`, ou compiler la dernière version depuis ComplianceAsCode.

## Lynis

Outil d'audit sécurité Unix/Linux qui accompagne chaque constat de conseils pratiques. Trois types de remontées :

- **Warnings** : problèmes réels à traiter obligatoirement ;
- **Suggestions** : réductions de surface à évaluer selon le contexte ;
- **Hardening Index** : indicateur de progression — **pas une note de sécurité** (l'auteur Michael Boelen insiste : c'est un indicateur des mesures prises, pas un pourcentage de sûreté).

### Installation et premier audit

```bash
# Installation depuis le tarball officiel
cd /tmp && export VERSION=3.1.6
wget https://cisofy.com/files/lynis-${VERSION}.tar.gz
tar -xzf lynis-${VERSION}.tar.gz -C /usr/local
chmod +x /usr/local/lynis/lynis
ln -s /usr/local/lynis/lynis /usr/local/bin

# Audit complet
sudo lynis audit system
# Sortie : Warnings (5), Suggestions (41), Hardening index : 64, Tests : 260
```

### Exploiter le rapport

```bash
# Score exact et détails, depuis le rapport structuré
grep hardening_index /var/log/lynis-report.dat     # hardening_index=64
grep "^warning" /var/log/lynis-report.dat          # tous les warnings
grep "^suggestion" /var/log/lynis-report.dat       # toutes les suggestions

# Détail d'un test précis (ex. configuration SSH)
lynis show details SSH-7408
```

Fichiers clés : `/var/log/lynis.log` (log détaillé), `/var/log/lynis-report.dat` (rapport parsable), `/etc/lynis/default.prf` (profil par défaut).

### Options utiles

| Option | Usage |
|---|---|
| `--quick` | Mode rapide, moins verbeux (CI/CD) |
| `--quiet` + `--no-colors` | Sortie propre pour logs/batch |
| `--cronjob` | Mode adapté aux tâches planifiées |
| `--tests "SSH-7408,SSH-7405"` | Exécuter uniquement certains tests |
| `--pentest` | Mode non privilégié (vue attaquant) |
| `--auditor "Nom"` | Traçabilité des rapports |
| `--profile fichier.prf` | Charger un profil complet **alternatif** |

> [!warning] Pièges d'interprétation
> - `--pentest` tourne **sans root**, donc effectue **moins** de tests — ce n'est pas un audit « renforcé ».
> - L'index peut **baisser** en ajoutant un service (PostgreSQL ajoute des vérifications) : deux scores de machines différentes ne se comparent pas.
> - Gonfler l'index à coups de `skip-test` le rend sans valeur : les skips servent à réduire le **bruit** (ex. tests BIOS sur une VM), jamais à masquer des failles.

### Profil personnalisé

```bash
# custom.prf posé À CÔTÉ de default.prf est chargé automatiquement (sans --profile)
cat > /etc/lynis/custom.prf << 'EOF'
skip-test=BOOT-5104    # pas de vérif BIOS/UEFI en VM
skip-test=FILE-6310    # pas de partition physique
auditor=MonEntreprise
EOF
```

### Workflow de correction

1. Audit de base → 2. identifier les warnings critiques → 3. tester les corrections **sur VM jetable** → 4. noter les actions (pour les rejouer en Ansible) → 5. relancer l'audit et comparer.

```bash
# Exemple : fichier PostgreSQL lisible par tous (DBS-1828)
sudo chmod 600 /etc/postgresql/14/main/postgresql.conf

# Exemple : SSH — désactiver le TCP forwarding signalé
sudo sed -i 's/^AllowTcpForwarding yes/AllowTcpForwarding no/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

### Automatisation (cron, CI/CD)

```bash
# Cron hebdomadaire (dimanche 2h)
0 2 * * 0 /usr/local/lynis/lynis audit system --quiet --no-colors >> /var/log/lynis-cron.log 2>&1
```

En CI (Packer, GitLab CI) : lancer `lynis audit system --quick --no-colors`, extraire `hardening_index` du rapport, conserver `/var/log/lynis-report.dat` en artifact. Bonne pratique : suivre la **dérive des warnings** d'un build à l'autre plutôt qu'un seuil chiffré magique sur l'index.

## Lynis vs OpenSCAP

| Critère | Lynis | OpenSCAP |
|---|---|---|
| Prise en main | Une commande | Profils et datastreams à maîtriser |
| Référentiel | Propre à Lynis | CIS, STIG, ANSSI, PCI-DSS |
| Rapports | Texte / .dat | HTML, XML, ARF |
| Remédiation | Suggestions textuelles | Scripts bash / playbooks Ansible générés |
| Conformité réglementaire | Indicative | Reconnue (PCI-DSS, HIPAA…) |
| Cas d'usage | Apprentissage, audits rapides, DevOps | Conformité formelle, parc d'entreprise |

## Points clés

- **OpenSCAP = conformité formelle à un profil** (CIS, ANSSI…) ; **Lynis = audit rapide avec recommandations**.
- **Copier l'Id exact du profil** depuis `oscap info` ; le datastream est propre à chaque distribution.
- **XCCDF vérifie la configuration, OVAL éditeur détecte les CVE** — deux flux distincts.
- **`generate fix` + relecture + test sur VM** plutôt que `--remediate` aveugle en production.
- **Code de sortie 2 d'oscap = au moins une règle en échec**, exploitable dans les scripts d'alerte.
- **Le Hardening Index de Lynis est un indicateur de progression**, jamais une note de sécurité comparable entre machines.
- **Warnings = à traiter, Suggestions = à évaluer** ; les `skip-test` réduisent le bruit, ne maquillent pas.
- **Automatiser les audits** (cron, systemd timer, CI/CD) et suivre la dérive dans le temps.

## Liens

- [[Référentiels de durcissement (CIS, ANSSI BP-028)]]
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[auditd (journalisation d'audit)]]
- [[Durcir SSH]]
- [[Les journaux (journald & journalctl)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [OpenSCAP](https://blog.stephane-robert.info/docs/securiser/durcissement/openscap/), [Lynis](https://blog.stephane-robert.info/docs/securiser/durcissement/lynis/)
