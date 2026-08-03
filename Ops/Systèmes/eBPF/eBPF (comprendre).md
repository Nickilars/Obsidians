---
created: 03.08.2026 | 11:02
tags:
  - linux
  - ebpf
  - noyau
  - observabilite
---

# eBPF (comprendre)

**eBPF** permet d'exécuter ses propres petits programmes à l'intérieur du noyau Linux, déclenchés par des événements, **sans recompiler le noyau ni charger de module**. C'est une machine virtuelle embarquée dans le noyau qui vérifie la sûreté du code avant de l'exécuter. eBPF s'appuie directement sur les mécanismes vus dans les [[Namespaces]], [[Cgroups]] et [[Capabilities]] pour observer et sécuriser le système.

## Trois propriétés fondamentales

1. **Sécurité par vérification** — un [[eBPF (maps, vérificateur, CO-RE & BTF)|vérificateur]] refuse tout programme qui pourrait boucler à l'infini ou accéder à une mémoire interdite.
2. **Absence d'instrumentation** — eBPF observe sans modifier le code observé (ni l'application, ni le noyau).
3. **Performance** — le programme s'exécute là où l'événement se produit, dans le noyau, à vitesse native.

## Un peu d'histoire

- **BPF classique (1992)** : un mini-langage conçu pour filtrer les paquets réseau dans `tcpdump`, exécutant du code dans le noyau sans remonter chaque paquet en espace utilisateur.
- **eBPF (2014+)** : généralisation du concept. Le langage s'enrichit et les points de déclenchement s'ouvrent bien au-delà du réseau — appels système, fonctions du noyau, événements de performance. Le « e » (extended) est aujourd'hui souvent implicite.

## Architecture

### Le vérificateur

Composant critique qui analyse **statiquement** tous les chemins d'exécution possibles et refuse le programme s'il ne peut pas prouver qu'il est sûr : pas de boucle infinie, pas d'accès mémoire non autorisé, pas de fuite d'informations. Il préfère refuser un programme sûr plutôt qu'accepter un programme dangereux.

### La compilation JIT

Une fois vérifié, le bytecode eBPF est traduit en **code machine natif** (Just-In-Time) : il s'exécute à vitesse noyau, non interprété.

### Les hooks (points de déclenchement)

| Hook | Ce qu'il observe |
|---|---|
| **kprobe** | n'importe quelle fonction interne du noyau (entrée/sortie) |
| **tracepoint** | points d'observation stables, prédéfinis par les développeurs noyau |
| **uprobe** | fonctions d'un programme en espace utilisateur |
| **XDP / tc** | paquet réseau au plus tôt, avant la remontée de pile |
| **LSM** | points de décision de sécurité du noyau (autoriser/refuser une action) |

### Les maps

Structures de données partagées (tables de hachage, tableaux, files, ring buffers) reliant le programme noyau à l'espace utilisateur. Elles transportent les données observées et configurent le programme en cours d'exécution. Voir [[eBPF (maps, vérificateur, CO-RE & BTF)]].

## Cycle de vie d'un programme

1. **Écriture et compilation** : C restreint → bytecode eBPF (ou via des outils abstraits comme `bpftrace`).
2. **Vérification** : le vérificateur prouve la sûreté, ou refuse.
3. **Attachement + JIT** : le programme s'accroche à un hook, le bytecode devient du code natif.
4. **Communication** : les maps relient noyau et espace utilisateur pour l'observation et la configuration.

## Pourquoi eBPF plutôt qu'autre chose ?

| Approche | Puissance | Sûreté | Coût |
|---|---|---|---|
| Module noyau | totale | un bug plante le système | recompilation, risque élevé |
| Agent en espace utilisateur | limitée, vue partielle | bonne | franchissements coûteux |
| **eBPF** | **proche du noyau** | **vérifiée avant chargement** | **faible, exécution in-kernel** |

## Installer les outils

> [!warning] Jamais en conteneur
> Testez eBPF dans une VM jetable (noyau 5.x/6.x, accès root). Les labs sont validés en VM, jamais dans un conteneur.

```bash
# Ubuntu / Debian
sudo apt update
sudo apt install -y bpftrace bpfcc-tools python3-bpfcc \
    linux-headers-$(uname -r) linux-tools-$(uname -r) \
    clang llvm libbpf-dev

# RHEL / Fedora
sudo dnf install -y bpftrace bcc-tools python3-bcc \
    kernel-devel bpftool clang llvm libbpf-devel

# Vérifier
bpftrace --version ; clang --version ; sudo bpftool version
```

## Premier programme

### Méthode 1 — une ligne avec bpftrace

Observer les `execve` sans écrire une ligne de C :

```bash
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_execve { printf("%-16s -> %s\n", comm, str(args->filename)); }'
# bash  -> /usr/bin/uname
# bash  -> /usr/bin/id
```

### Méthode 2 — programme C piloté par Python (BCC)

```python
#!/usr/bin/env python3
# hello.py — attache un kprobe sur execve et affiche le nom du processus appelant
from bcc import BPF

programme = r"""int au_demarrage_execve(void *ctx) {
    char nom[16];
    bpf_get_current_comm(&nom, sizeof(nom));      // helper : nom du processus courant
    bpf_trace_printk("execve appele par %s\n", nom);
    return 0;
}"""

b = BPF(text=programme)
b.attach_kprobe(event=b.get_syscall_fnname("execve"),
                fn_name="au_demarrage_execve")

print("En ecoute...\n")
for _ in range(5):
    (task, pid, cpu, flags, ts, msg) = b.trace_fields()
    print(f"{ts:14.6f}  PID {pid:<6d}  {msg.decode()}")
```

```bash
sudo python3 hello.py
#   422.733187  PID 22427   execve appele par bash
```

L'appel `BPF(text=…)` enchaîne instantanément : **compilation** (clang → bytecode) → **vérification** → **JIT** → **attachement**.

### Inspecter les programmes chargés

```bash
sudo bpftool prog show
# 147: cgroup_device  name sd_devices  tag fbee7646fdd03110  gpl
#   loaded_at 2026-07-14T…  uid 0  xlated 184B  jited 103B
```

## Quand le vérificateur refuse

Une boucle infinie est rejetée sans jamais planter le noyau :

```python
programme = r"""int boucle_sans_fin(void *ctx) {
    #pragma clang loop unroll(disable)
    for (;;) { bpf_ktime_get_ns(); }
    return 0;
}"""
```

```
infinite loop detected at insn 1
processed 10 insns (limit 1000000)
Failed to load BPF program 'boucle_sans_fin': Invalid argument
```

Le vérificateur détecte les retours en arrière (back-edges), impose des itérations bornées, plafonne l'analyse à 1 000 000 d'instructions et **ne fait que refuser** : rien n'est chargé.

## Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `Failed to compile BPF module` | en-têtes noyau manquants | `sudo apt install linux-headers-$(uname -r)` |
| `Permission denied` | exécution non-root | `sudo`, ou accorder `CAP_BPF`/`CAP_PERFMON` |
| `infinite loop detected` | boucle non bornée | borner avec un compteur fixe |
| aucune sortie | aucun événement déclenché | provoquer des `execve` dans un autre terminal |

## Écosystème

| Domaine | Outils | Fonction |
|---|---|---|
| Observabilité | [[Tracer avec eBPF (bpftrace, BCC, libbpf)|bpftrace, BCC]], Parca, Pyroscope, Inspektor Gadget | traçage et profiling |
| Réseau Kubernetes | Cilium, Hubble | routage par identité, remplace `iptables` |
| Sécurité runtime | Falco, Tetragon, Tracee | détection et blocage dans le noyau |

## Points clés

- **eBPF exécute du code dans le noyau, à la demande, sans module ni recompilation.**
- **Le vérificateur garantit la sûreté avant chargement** : il refuse plutôt que de risquer un crash.
- **La compilation JIT** donne au bytecode vérifié une vitesse d'exécution native.
- **Les hooks (kprobe, tracepoint, uprobe, XDP/tc, LSM)** déclenchent le programme sur presque n'importe quel événement.
- **Les maps** font le pont entre le noyau et l'espace utilisateur.
- **eBPF n'est pas qu'un outil réseau** : c'est un mécanisme général de greffe de code dans le noyau.
- **`bpftrace` pour une ligne, BCC pour explorer** : deux points d'entrée pour débuter.
- **À tester en VM, jamais en conteneur** ; charger un programme est un privilège sensible (`CAP_BPF`).

## Liens

- [[eBPF (maps, vérificateur, CO-RE & BTF)]] — le socle technique en détail
- [[Tracer avec eBPF (bpftrace, BCC, libbpf)]] — les outils d'observabilité
- [[Sécurité eBPF (surface d'attaque, rootkits, durcissement)]]
- [[Namespaces]] · [[Cgroups]] · [[Capabilities]]
- [[Comment fonctionnent les conteneurs]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [eBPF (intro)](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/) · [eBPF c'est quoi](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/comprendre/ebpf-c-est-quoi/) · [Premier programme](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/comprendre/premier-programme/)
