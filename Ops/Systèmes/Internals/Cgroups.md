---
created: 03.08.2026 | 09:14
tags:
  - linux
  - internals
  - cgroups
  - systemd
---

# Cgroups

Les **control groups** (cgroups) sont le mécanisme du noyau Linux qui regroupe des processus et plafonne leur consommation de CPU, mémoire, entrées/sorties disque et nombre de processus. C'est l'une des deux briques (avec les [[Namespaces]]) qui rendent possibles les [[Comment fonctionnent les conteneurs|conteneurs]] : les cgroups décident *ce qu'on consomme*, les namespaces *ce qu'on voit*.

## v1 vs v2 : deux générations

Deux générations coexistent, mais la v2 s'est imposée.

| | cgroups v1 (2007) | cgroups v2 (stabilisé 2016) |
|---|---|---|
| Hiérarchie | une par contrôleur, arbres incohérents | **hiérarchie unique unifiée** |
| Défaut sur | distributions anciennes | Ubuntu 22.04+, Debian 11+, RHEL 9+ |
| Réseau | `net_cls` / `net_prio` (marquage seulement) | aucun équivalent |

> [!warning] Documentation datée
> Toute documentation antérieure à 2019 parle probablement de la v1 ; ses chemins n'existent plus sur un système moderne.

Vérifier la version active :

```bash
stat -fc %T /sys/fs/cgroup
# cgroup2fs  -> v2
# tmpfs      -> v1 ou mode hybride
```

## Les contrôleurs

Un contrôleur est le module noyau qui applique concrètement une limite.

```bash
cat /sys/fs/cgroup/cgroup.controllers
# cpuset cpu io memory hugetlb pids rdma misc
```

| Contrôleur | Ressource | Fichier clé | Que se passe-t-il au plafond |
|---|---|---|---|
| `cpu` | temps CPU | `cpu.max` | étranglement (throttling), progressif |
| `memory` | RAM | `memory.max` | **tue** le processus (OOM kill) |
| `io` | I/O disque | `io.max` | ralentissement |
| `pids` | nombre de processus | `pids.max` | refus des `fork()` |
| `cpuset` | cœurs autorisés | — | fixe l'affinité CPU |

> [!info] Pas de limite réseau en v2
> cgroups v2 ne plafonne aucun débit réseau. Pour cela, utilisez `tc` (traffic control) ou [[eBPF (comprendre)|eBPF]].

## Manipuler un cgroup à la main

Utile pour comprendre et dépanner à chaud (jamais en production, voir plus bas).

```bash
# Créer un cgroup : ses fichiers de contrôle apparaissent aussitôt
sudo mkdir /sys/fs/cgroup/demo

cat /sys/fs/cgroup/demo/cpu.max      # max
cat /sys/fs/cgroup/demo/memory.max   # max
cat /sys/fs/cgroup/demo/pids.max     # max

# Rattacher un processus par son PID
echo 718500 | sudo tee /sys/fs/cgroup/demo/cgroup.procs
cat /proc/718500/cgroup              # 0::/demo
```

### Limiter le CPU

```bash
# 20 ms par tranche de 100 ms = 20 % d'un cœur
echo "20000 100000" | sudo tee /sys/fs/cgroup/demo/cpu.max

# Diagnostiquer l'étranglement
cat /sys/fs/cgroup/demo/cpu.stat
# nr_periods 72
# nr_throttled 72       <- toutes les périodes étranglées
# throttled_usec 5719555
```

> [!tip] Lire nr_throttled
> Un `nr_throttled` qui grimpe est le symptôme d'un quota trop serré, pas d'une machine surchargée.

### Limiter la mémoire (OOM kill)

```bash
echo "64M" | sudo tee /sys/fs/cgroup/demo/memory.max
echo "0"   | sudo tee /sys/fs/cgroup/demo/memory.swap.max
# Un processus qui dépasse 64 Mo est tué -> code de sortie 137 (128 + signal 9)

# Post-mortem
cat /sys/fs/cgroup/demo/memory.events
# max 35        <- 35 passages au plafond
# oom 1         <- allocation impossible
# oom_kill 1    <- processus tué
```

Distinguer un OOM de cgroup d'un OOM système :

```bash
sudo dmesg | tail -2
# CONSTRAINT_MEMCG -> une app dépasse SON quota (OOM de cgroup)
# CONSTRAINT_NONE  -> toute la RAM de la machine est saturée
```

### Limiter les I/O disque

```bash
# Toujours viser le disque physique, JAMAIS le volume LVM
lsblk -o NAME,MAJ:MIN,TYPE
# nvme0n1                259:0  disk   <- viser celui-ci
# ubuntu--vg-ubuntu--lv  252:0  lvm    <- pas celui-ci

echo "259:0 rbps=1048576" | sudo tee /sys/fs/cgroup/demo/io.max   # 1 Mo/s en lecture

# Tester en contournant le cache page
dd if=fichier-test of=/dev/null bs=1M count=20 iflag=direct
```

> [!warning] io.max sans effet ?
> Cibler le major:minor du volume LVM (252:0) au lieu du disque (259:0) rend la limite inopérante. Testez toujours avec `iflag=direct`.

### Limiter le nombre de processus

```bash
echo 5 | sudo tee /sys/fs/cgroup/demo/pids.max
# Les fork() supplémentaires échouent :
# fork: retry: Resource temporarily unavailable
cat /sys/fs/cgroup/demo/pids.events   # max 5
```

## Le piège « no internal processes »

```bash
echo "+cpu +memory" | sudo tee /sys/fs/cgroup/demo/cgroup.subtree_control
echo 721148 | sudo tee /sys/fs/cgroup/demo/cgroup.procs
# tee: .../cgroup.procs: Device or resource busy
```

> [!warning] Règle du noyau
> `cgroup.subtree_control` active les contrôleurs pour les **futurs sous-groupes**, pas pour le cgroup courant. Un cgroup qui délègue des contrôleurs à ses enfants ne peut plus contenir de processus. Retirez la délégation pour y replacer un processus :
> ```bash
> echo "-cpu -memory" | sudo tee /sys/fs/cgroup/demo/cgroup.subtree_control
> ```

## systemd est le vrai propriétaire

Écrire directement dans `/sys/fs/cgroup` ne survit pas : systemd réapplique ses valeurs au moindre `daemon-reload`.

```bash
echo "80000 100000" | sudo tee /sys/fs/cgroup/system.slice/demo-burn.service/cpu.max
sudo systemctl daemon-reload
cat /sys/fs/cgroup/system.slice/demo-burn.service/cpu.max   # 20000 100000 (restauré !)
```

> [!tip] En production, passer par systemd
> L'écriture directe est un exercice pédagogique et un outil de dépannage à chaud. Ce n'est **jamais** la façon de limiter un service en production.

### Appliquer des limites via systemd

```bash
sudo systemctl set-property demo-burn.service CPUQuota=20% MemoryMax=256M
# Génère un drop-in : /etc/systemd/system.control/<svc>.d/50-CPUQuota.conf
sudo systemctl revert demo-burn.service   # annule et restaure l'état d'origine
```

| Directive systemd | Fichier cgroup | Format écrit |
|---|---|---|
| `CPUQuota=20%` | `cpu.max` | `20000 100000` |
| `MemoryMax=256M` | `memory.max` | octets (`268435456`) |
| `TasksMax=100` | `pids.max` | entier |
| `IOReadBandwidthMax=/dev/nvme0n1 5M` | `io.max` | `major:minor rbps=…` |

> [!warning] Directive n'est pas propriété
> `systemctl show svc -p CPUQuota` ne renvoie rien : `CPUQuota` est une directive de configuration, pas une propriété exposée. Lire plutôt :
> ```bash
> systemctl show demo-burn.service -p CPUQuotaPerSecUSec -p MemoryMax
> # CPUQuotaPerSecUSec=200ms  (= 20 %)
> # MemoryMax=268435456
> ```

## Explorer et surveiller

```bash
systemd-cgls --no-pager -u system.slice     # arborescence des cgroups
systemd-cgtop -b -n 1 --depth=2              # top par cgroup (CPU, mémoire, tâches)
```

## Docker et Kubernetes

Docker délègue à systemd et se contente de traduire ses paramètres en fichiers cgroup :

```bash
docker info | grep -i cgroup
#  Cgroup Driver: systemd
#  Cgroup Version: 2

docker run -d --rm --name demo --cpus=0.5 --memory=128m alpine:3.22 sleep 120
cat /sys/fs/cgroup/system.slice/docker-<id>.scope/cpu.max      # 50000 100000  (0.5 cœur)
cat /sys/fs/cgroup/system.slice/docker-<id>.scope/memory.max   # 134217728    (128 Mo)
```

Dans Kubernetes, les `requests` d'un Pod deviennent des poids (`cpu.weight`) et les `limits` des plafonds (`cpu.max`, `memory.max`). Un conteneur qui dépasse sa `limits.memory` finit en `OOMKilled` avec le code 137 : c'est exactement le même OOM kill de cgroup.

## Table de dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `Permission denied` sur `echo … >` | redirection par shell non-root | `echo "…" \| sudo tee …` |
| `Device or resource busy` sur `cgroup.procs` | contrôleurs dans `subtree_control` | retirer avec `-cpu -memory` |
| `io.max` sans effet | mauvais major:minor (LVM) | viser le disque, tester `iflag=direct` |
| `fork: Resource temporarily unavailable` | `pids.max` atteint | relever `pids.max` |
| Limite revient à l'ancienne valeur | systemd réapplique au reload | `systemctl set-property` |
| Cgroup disparu après reboot | `/sys/fs/cgroup` recréé vide au boot | déclarer dans une unité systemd |

## Points clés

- **Un cgroup regroupe des processus et plafonne leurs ressources** : CPU, mémoire, I/O, nombre de processus.
- **cgroups v2 (hiérarchie unique) est le seul mode par défaut aujourd'hui** ; oubliez les chemins de la v1.
- **CPU = étranglement, mémoire = OOM kill (code 137)** : les contrôleurs ne réagissent pas de la même façon au plafond.
- **La règle « no internal processes »** : un cgroup qui délègue des contrôleurs à ses enfants ne peut plus héberger de processus.
- **systemd est le propriétaire réel** : en production on utilise `systemctl set-property`, jamais l'écriture directe dans `/sys/fs/cgroup`.
- **Diagnostiquer, c'est lire les fichiers `*.stat` et `*.events`** (`cpu.stat`, `memory.events`) et `dmesg` pour distinguer `CONSTRAINT_MEMCG` de `CONSTRAINT_NONE`.
- **Docker et Kubernetes ne font que traduire** leurs paramètres (`--cpus`, `--memory`, `limits`) en fichiers cgroup.
- **cgroups ne limite pas le réseau** : recourir à `tc` ou à eBPF.

## Liens

- [[Namespaces]] — l'autre brique des conteneurs (ce qu'on voit vs ce qu'on consomme)
- [[Capabilities]] — ce qu'un processus a le droit de faire
- [[Comment fonctionnent les conteneurs]] — namespaces + cgroups en action
- [[Qu'est-ce qu'un conteneur]]
- [[Les processus (ps, top, signaux)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Comprendre les cgroups Linux — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/internals/cgroups/)
