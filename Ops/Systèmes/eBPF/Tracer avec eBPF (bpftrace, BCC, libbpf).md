---
created: 03.08.2026 | 14:20
tags:
  - ebpf
  - linux
  - observabilite
  - tracing
---

# Tracer avec eBPF (bpftrace, BCC, libbpf)

Trois outils pour tracer le système avec [[eBPF (comprendre)|eBPF]], du plus immédiat au plus industriel : **bpftrace** (une ligne pour une réponse immédiate), **BCC** (programmes C pilotés par Python, pour explorer) et **libbpf** (binaires portables via [[eBPF (maps, vérificateur, CO-RE & BTF)|CO-RE]], pour livrer).

> [!tip] La règle de progression
> *bpftrace pour une réponse immédiate, BCC pour l'exploration, libbpf pour la livraison.* On prototype en bpftrace → on explore avec BCC → on livre avec libbpf.

## bpftrace : le traçage en une ligne

`bpftrace` répond en une ligne à la question « que fait ma machine en ce moment ? ». Idéal pour une investigation ponctuelle, sans écrire de C.

### Syntaxe

Tout programme bpftrace suit ce schéma en trois parties :

```
sonde /filtre optionnel/ { action }
```

- **sonde** : l'événement déclencheur (« quand ceci se produit »)
- **filtre** (optionnel) : condition entre `/…/`
- **action** : code exécuté à chaque déclenchement, entre `{…}`

### Variables intégrées

| Variable | Signification |
|---|---|
| `comm` | nom du processus (16 caractères) |
| `pid` / `tid` | identifiant de processus / thread |
| `uid` | identifiant utilisateur |
| `args` | arguments de la sonde (ex. `args->filename`) |
| `retval` | valeur de retour (sondes de sortie) |
| `nsecs` | horodatage en nanosecondes |

### Types de sondes

- **tracepoint** — points d'observation stables du noyau : `tracepoint:syscalls:sys_enter_openat`
- **kprobe / kretprobe** — entrée/sortie d'une fonction noyau : `kretprobe:vfs_read`
- **uprobe / uretprobe** — fonctions d'un binaire en espace utilisateur
- **interval / profile** — déclenchements périodiques pour l'échantillonnage

### Agrégations

Les maps, préfixées par `@`, accumulent les données dans le noyau :

```
@[comm] = count()      // compter par processus
@octets = hist(retval) // histogramme
```

### Exemples

```bash
# Fréquence des appels système par processus, sur 5 secondes
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }
                  interval:s:5 { exit(); }'

# Quels fichiers sont ouverts, et par qui
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat {
                  printf("%-14s %s\n", comm, str(args->filename)); }'

# Histogramme des tailles de lecture
sudo bpftrace -e 'kretprobe:vfs_read /retval>0/ {
                  @octets = hist(retval); } interval:s:5 { exit(); }'

# Tracer une fonction d'un binaire en espace utilisateur
sudo bpftrace -e 'uprobe:/tmp/prog:calcule {
                  printf("calcule() appelee avec arg=%d\n", arg0); }'
```

> [!warning] Limites de bpftrace
> - Nécessite root, ou les capabilities `CAP_BPF` + `CAP_PERFMON`.
> - Conçu pour l'investigation ad hoc, **pas pour la surveillance continue** (préférez Parca/Pyroscope) ni la corrélation Kubernetes (Inspektor Gadget).
> - Les noms de `kprobe` peuvent changer d'un noyau à l'autre : préférez les **tracepoints** quand ils existent.
> - Les sondes à haute fréquence ajoutent une surcharge mesurable.

## BCC : explorer avec des outils prêts à l'emploi

**BCC** (*BPF Compiler Collection*) embarque des programmes C dans des scripts Python et **recompile sur chaque machine cible** avec les en-têtes noyau locaux — pratique pour l'exploration, mais dépendant de clang.

Le paquet `bpfcc-tools` fournit des diagnostics prêts à l'emploi :

| Outil | Ce qu'il montre |
|---|---|
| `execsnoop-bpfcc` | nouveaux processus (PID, PPID, arguments) |
| `opensnoop-bpfcc` | quels fichiers sont ouverts, par quel processus |
| `biolatency-bpfcc` | histogramme de distribution des latences disque |
| `tcplife-bpfcc` | durée de vie et volume des connexions TCP |
| `runqlat-bpfcc` | temps d'attente d'ordonnancement des processus |

## libbpf : livrer un binaire portable

**libbpf** est la bibliothèque officielle du noyau : combinée à [[eBPF (maps, vérificateur, CO-RE & BTF)|CO-RE]], elle **compile une fois** et produit un binaire portable, sans dépendance à clang sur la cible.

```bash
# 1. Compiler une fois
clang -O2 -g -target bpf -c ok.bpf.c -o ok.bpf.o

# 2. Générer le squelette (skeleton)
bpftool gen skeleton ok.bpf.o > ok.skel.h

# 3. Charger via l'en-tête généré : accès typé aux maps/programmes
#    -> obj->maps.compteur  au lieu de recherches par chaîne
```

Le squelette expose maps, programmes et hooks sous forme de structures C nommées, au lieu de recherches textuelles. Le projet BCC maintient aussi des **libbpf-tools** : versions portables des diagnostics standard (libbpf + CO-RE), sans surcoût de compilation à chaque lancement.

## BCC vs libbpf

| Aspect | BCC | libbpf |
|---|---|---|
| Compilation | sur la cible, à chaque lancement | une seule fois |
| Dépendances | clang + en-têtes noyau | seulement le BTF présent |
| Portabilité | recompile par noyau | binaire portable via CO-RE |
| Cas d'usage | apprentissage, prototypage rapide | déploiement en production |

> [!warning] Sécurité
> - Le chargement exige toujours root ou `CAP_BPF` + `CAP_PERFMON`.
> - N'embarquez jamais clang en production pour des outils BCC.
> - CO-RE requiert `/sys/kernel/btf/vmlinux` sur la cible.
> - Les maps épinglées dans `/sys/fs/bpf` doivent être protégées en accès.

## Points clés

- **Trois outils, trois moments** : bpftrace (réponse immédiate) → BCC (exploration) → libbpf (livraison).
- **Un programme bpftrace = `sonde /filtre/ { action }`** avec des variables intégrées (`comm`, `pid`, `args`, `retval`).
- **Les agrégations `@[clé] = count()` et `hist()`** accumulent dans le noyau et évitent de remonter chaque événement.
- **Préférez les tracepoints aux kprobes** : ils sont stables entre versions de noyau.
- **BCC fournit des outils clés en main** (`execsnoop`, `opensnoop`, `biolatency`, `tcplife`, `runqlat`) mais recompile localement.
- **libbpf + CO-RE compile une fois** et produit un binaire portable avec un squelette C typé.
- **bpftrace n'est pas fait pour la surveillance continue** : passez à Parca/Pyroscope ou Inspektor Gadget.
- **Le chargement reste un privilège sensible** : root ou `CAP_BPF` + `CAP_PERFMON`.

## Liens

- [[eBPF (comprendre)]] — les fondamentaux et le premier programme
- [[eBPF (maps, vérificateur, CO-RE & BTF)]] — pourquoi libbpf est portable
- [[Sécurité eBPF (surface d'attaque, rootkits, durcissement)]]
- [[Capabilities]] — `CAP_BPF` et `CAP_PERFMON`
- [[Les processus (ps, top, signaux)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [bpftrace](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/tracer/bpftrace/) · [BCC & libbpf](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/tracer/bcc-libbpf/)
