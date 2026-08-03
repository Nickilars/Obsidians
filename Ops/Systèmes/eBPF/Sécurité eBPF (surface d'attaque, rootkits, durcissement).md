---
created: 03.08.2026 | 15:33
tags:
  - ebpf
  - linux
  - securite
  - durcissement
---

# Sécurité eBPF (surface d'attaque, rootkits, durcissement)

[[eBPF (comprendre)|eBPF]] est une technologie à double tranchant : outil défensif puissant, mais aussi surface d'attaque au niveau du noyau. Cette note couvre les trois zones de risque, le fonctionnement des rootkits eBPF et les leviers de durcissement. Le fil conducteur : charger un programme eBPF est un privilège sensible qui s'appuie sur [[Capabilities|CAP_BPF]].

## Les trois zones d'attaque

**Zone 1 — Chargement non privilégié.** Historiquement, un utilisateur non privilégié pouvait charger certains programmes eBPF. C'est le vecteur le plus dangereux : il transforme un compte local ordinaire en levier d'escalade de privilèges. Les distributions modernes le désactivent par défaut via le sysctl `kernel.unprivileged_bpf_disabled`.

**Zone 2 — Failles du vérificateur.** Le vérificateur valide la sûreté des programmes, mais c'est du code complexe, donc faillible.

> [!warning] CVE-2021-3490 (CVSS 7.8, HIGH)
> Un défaut dans le suivi des bornes 32 bits des opérations logiques (ET, OU, OU exclusif) permettait des lectures/écritures hors limites dans le noyau → escalade de privilèges. **Solution : maintenir le noyau à jour.**

**Zone 3 — Abus par un compte déjà privilégié.** Un attaquant disposant déjà de privilèges utilise eBPF pour la persistance et la furtivité (observer le trafic, capturer des identifiants, s'évader). Ce n'est **pas un vecteur d'entrée** mais un mécanisme de persistance.

## Les rootkits eBPF

Ces programmes malveillants opèrent au niveau du noyau et poursuivent quatre objectifs.

- **Dissimulation** — ils interceptent les fonctions noyau utilisées par les outils système et filtrent ce que voit l'administrateur : un processus reste caché de `ps`, un fichier de `ls`, une connexion de `netstat`, tout en existant.
- **Portes dérobées passives** — au lieu d'ouvrir un port en écoute, ils guettent des « magic packets » dans le trafic normal et déclenchent un accès sans service détectable.
- **Vol de données** — en accrochant les bonnes fonctions, ils lisent l'information « en clair en mémoire, avant chiffrement ».
- **Altération des réponses du noyau** — certains types de programmes (`modify_return`) modifient les valeurs de retour de fonctions noyau pour tromper les contrôles.

### Cas documentés

| Nom | Nature |
|---|---|
| **BPFDoor** | backdoor observée en production, attribuée à des acteurs étatiques ; écoute passive par filtrage BPF, sans port ouvert, active des années |
| **Symbiote** | documenté en 2022 ; filtre le trafic réseau et dissimule les communications de commande |
| **ebpfkit / TripleCross** | rootkits de recherche, code open source publié à des fins de formation défensive |

### Détecter

L'avantage défensif : *eBPF surveille eBPF*. Un rootkit peut tromper `ps`, `ls`, `netstat`, mais il **reste visible dans `bpftool prog show`** — il ne peut pas facilement se cacher du sous-système eBPF lui-même.

```bash
sudo bpftool prog show                       # tous les programmes chargés
sudo bpftool link show                        # tous les hooks actifs
sudo bpftool prog dump xlated id <numero>     # inspecter le bytecode
```

Démarche en quatre temps :

1. **Référence de base** — documenter un système sain avec `bpftool prog show` et `bpftool link show`.
2. **Comparaison régulière** — signaler tout programme `kprobe`, `tracing` ou `modify_return` absent de la référence (`modify_return` mérite une attention particulière).
3. **Surveiller les chargements** — suivre les appels système `bpf()` avec un outil de sécurité runtime (Tetragon, Tracee).
4. **Restreindre en amont** — utiliser **BPF LSM** pour n'autoriser le chargement qu'aux processus légitimes.

## Durcir eBPF

### 1. Chargement non privilégié

```bash
sysctl kernel.unprivileged_bpf_disabled
```

| Valeur | Comportement |
|---|---|
| `0` | appels non privilégiés autorisés |
| `1` | désactivé définitivement (verrou irréversible) |
| `2` | désactivé mais réversible (défaut moderne) |

> [!tip] Recommandation
> Garder au minimum `2` ; utiliser `1` sur les infrastructures sensibles pour empêcher toute réactivation.

### 2. Accès par capability (CAP_BPF)

Remplacer `CAP_SYS_ADMIN` (fourre-tout) par des capabilities granulaires : `CAP_BPF` (charger des programmes) et `CAP_PERFMON` (monitoring de performance). Voir [[Capabilities]].

```ini
# unité systemd — principe du moindre privilège
AmbientCapabilities=CAP_BPF CAP_PERFMON
```

### 3. Durcissement du compilateur JIT

Le sysctl `net.core.bpf_jit_harden` atténue les attaques par *JIT spraying*.

| Valeur | Portée |
|---|---|
| `0` | désactivé (défaut) |
| `1` | durcissement pour les utilisateurs non privilégiés |
| `2` | tous les utilisateurs |

```bash
sudo sysctl -w net.core.bpf_jit_harden=1
# Persister :
echo 'net.core.bpf_jit_harden=1' | sudo tee /etc/sysctl.d/99-ebpf-harden.conf
```

### 4. Audit des programmes chargés

```bash
sudo bpftool prog show
# Décompte par type de programme :
sudo bpftool prog show | grep -E '^[0-9]+:' | awk '{print $2}' | sort | uniq -c | sort -rn
```

Sur un système minimal, on attend surtout `cgroup_skb` et `cgroup_device` (issus de systemd) et quelques `tracing` internes. Des `kprobe` ou `tracing` inexpliqués sont un signal de compromission.

### 5. BPF LSM : contrôle fin

```bash
cat /sys/kernel/security/lsm             # liste des LSM actifs
```

Activer via la ligne de commande du noyau (GRUB) :

```
lsm=lockdown,capability,landlock,yama,apparmor,bpf
```

Après reboot, vérifier que `bpf` apparaît dans `/sys/kernel/security/lsm`, puis attacher des politiques aux hooks de sécurité pour autoriser/refuser le chargement par processus ou namespace.

### Checklist de durcissement

| Élément | Réglage | Raison |
|---|---|---|
| eBPF non privilégié | `unprivileged_bpf_disabled=2` ou `1` | bloquer l'exploitation non-root |
| Privilèges des outils | `CAP_BPF` + `CAP_PERFMON` seulement | moindre privilège |
| Durcissement JIT | `bpf_jit_harden=1` sur systèmes sensibles | atténuer le JIT spraying |
| Audit des programmes | `bpftool prog show` régulier | détecter du code non autorisé |
| Mises à jour noyau | rester à jour | corriger les failles du vérificateur (CVE-2021-3490) |

## Points clés

- **Trois zones de risque** : chargement non privilégié (Zone 1), failles du vérificateur (Zone 2), abus par un compte déjà privilégié (Zone 3).
- **eBPF n'est pas un vecteur d'entrée** mais un puissant outil de persistance et de furtivité pour qui a déjà les privilèges.
- **Les rootkits eBPF cachent processus/fichiers/connexions**, mais **restent visibles dans `bpftool prog show`** : eBPF surveille eBPF.
- **Surveiller particulièrement les programmes `modify_return`, `kprobe` et `tracing`** absents de la référence de base.
- **`kernel.unprivileged_bpf_disabled`** : `2` par défaut, `1` (verrou irréversible) sur infra sensible.
- **Remplacer `CAP_SYS_ADMIN` par `CAP_BPF` + `CAP_PERFMON`** applique le moindre privilège.
- **`net.core.bpf_jit_harden=1`** atténue le JIT spraying ; **BPF LSM** restreint qui peut charger.
- **Maintenir le noyau à jour** corrige les failles du vérificateur (ex. CVE-2021-3490, lectures/écritures hors limites).

## Liens

- [[eBPF (comprendre)]] — le vérificateur et le cycle de vie
- [[eBPF (maps, vérificateur, CO-RE & BTF)]] — pourquoi le vérificateur est central
- [[Tracer avec eBPF (bpftrace, BCC, libbpf)]] — Tetragon/Tracee pour surveiller les chargements
- [[Capabilities]] — `CAP_BPF`, `CAP_PERFMON`, `CAP_SYS_ADMIN`
- [[Namespaces]] · [[Cgroups]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Surface d'attaque BPF](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/durcissement/surface-attaque-bpf/) · [Rootkits eBPF](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/durcissement/rootkits-ebpf/) · [Durcir eBPF](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/durcissement/durcir-ebpf/)
