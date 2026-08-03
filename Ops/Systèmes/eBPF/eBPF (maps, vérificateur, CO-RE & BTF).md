---
created: 03.08.2026 | 11:47
tags:
  - ebpf
  - linux
  - noyau
  - portabilite
---

# eBPF (maps, vérificateur, CO-RE & BTF)

Cette note approfondit le socle technique d'[[eBPF (comprendre)|eBPF]] : les **maps** (comment noyau et espace utilisateur communiquent), le **vérificateur** (comment le noyau garantit la sûreté) et le duo **BTF + CO-RE** (comment un même binaire tourne sur des noyaux différents).

## Les maps : mémoire et communication

Un programme eBPF a deux limites natives : ses variables disparaissent à chaque exécution, et il ne peut pas dialoguer directement avec l'espace utilisateur. **Les maps lèvent ces deux limites d'un coup** : ce sont des structures persistantes et partagées, points de rendez-vous entre noyau et espace utilisateur.

### Types de maps

| Type | Usage |
|---|---|
| **Hash** | associations clé→valeur (compteurs par processus, suivi d'IP) |
| **Array** | tableaux à taille fixe indexés par entier, accès rapide |
| **Per-CPU hash/array** | une copie par cœur → supprime la contention entre processeurs |
| **LRU hash** | évince automatiquement les entrées les moins récentes quand la map est pleine |
| **Ring buffer** | diffusion d'un flux d'événements vers l'espace utilisateur |
| **Stack trace** | stockage de piles d'appels pour le profiling |

### Exemple : compter les appels système par processus

```c
// Programme noyau (BCC)
struct cle_t { char nom[16]; };
BPF_HASH(compteur, struct cle_t, u64);

TRACEPOINT_PROBE(raw_syscalls, sys_enter) {
    struct cle_t cle = {};
    bpf_get_current_comm(&cle.nom, sizeof(cle.nom));
    u64 zero = 0, *valeur;
    valeur = compteur.lookup_or_try_init(&cle, &zero);
    if (valeur)                 // toujours tester le retour !
        (*valeur)++;
    return 0;
}
```

```python
# Lecture côté espace utilisateur (Python)
from bcc import BPF
b = BPF(text=programme)
items = sorted(b["compteur"].items(), key=lambda kv: kv[1].value)
for cle, valeur in items[-8:]:
    print(f"{cle.nom.decode():<16} {valeur.value:>8}")
# id     10560
# ls      7104
# bash    6430
```

### Deux modèles d'usage

- **Stockage d'état** : on agrège (compteurs, statistiques) dans la map, l'espace utilisateur la lit périodiquement. La map contient un résumé, quel que soit le volume d'événements.
- **Flux d'événements** : le **ring buffer** pousse un enregistrement par occurrence, l'espace utilisateur consomme en continu. Préféré à l'ancien *perf buffer* depuis le noyau 5.8.

### Inspecter les maps

```bash
sudo bpftool map show
sudo bpftool map dump id <map_id>
```

> [!warning] Pièges des maps
> - **Toujours tester le retour d'un `lookup` contre `NULL`** — le vérificateur l'exige.
> - **Contention** : un compteur très sollicité doit utiliser une map per-CPU, sinon plusieurs cœurs se disputent le verrou.
> - **Capacité bornée** : une hash map pleine refuse les nouvelles clés ; la variante LRU évince les plus anciennes.
> - **Mémoire verrouillée** : les maps consomment de la RAM non swappable (champ `memlock` de `bpftool`).
> - **Pinning** : une map épinglée dans `/sys/fs/bpf` survit à la fin du programme — donnée partagée à protéger.

## Le vérificateur

Le vérificateur analyse **statiquement** le programme avant chargement, en simulant tous les chemins d'exécution et en suivant l'état de chaque registre. Il garantit qu'aucun code ne peut figer ni corrompre le noyau.

### Les quatre grandes règles

**1. Terminaison prouvable** — les boucles infinies sont refusées ; les boucles bornées sont acceptées depuis le noyau 5.3.

```
infinite loop detected at insn 1
Failed to load BPF program: Invalid argument
```
> Correction : compteur à limite constante, ou `bpf_loop()` (noyau 5.17+).

**2. Accès mémoire typés** — lectures/écritures uniquement via `PTR_TO_CTX` (contexte), `PTR_TO_MAP` (map) ou `PTR_TO_STACK` (pile), et toujours dans les bornes.

**3. Pile initialisée avant lecture** — on ne lit une zone de pile qu'après l'avoir écrite (anti-fuite d'information).

```
invalid indirect read from stack
```
```c
__builtin_memset(&buf, 0, sizeof(buf));   // initialiser avant usage
```

**4. Valeur de map testée contre NULL** — toute recherche peut renvoyer NULL ; le pointeur est marqué `map_value_or_null` et interdit tant qu'on ne l'a pas comparé à NULL.

```c
// REFUSÉ
__u64 *valeur = bpf_map_lookup_elem(&compteur, &cle);
*valeur += 1;
```
```
7: (79) r1 = *(u64 *)(r0 +0)
   R0 invalid mem access 'map_value_or_null'
processed 7 insns (limit 1000000)
```
```c
// ACCEPTÉ
__u64 *valeur = bpf_map_lookup_elem(&compteur, &cle);
if (!valeur) return 0;
*valeur += 1;
```

### Lire les journaux et connaître les limites

Chaque ligne du journal donne : numéro d'instruction, code opération entre parenthèses (`85` = appel, `79` = lecture mémoire), état des registres (`R0_w=type(…)`), puis le verdict. La clé du débogage : repérer la dernière instruction citée et le type de registre en cause. Le vérificateur borne sa propre analyse à **1 000 000 d'instructions** (`limit 1000000`).

| Message | Cause | Solution |
|---|---|---|
| `infinite loop detected` | boucle non bornée | compteur + limite, ou `bpf_loop()` |
| `invalid mem access 'map_value_or_null'` | pointeur non testé | `if (!ptr) return 0;` |
| `invalid indirect read from stack` | pile non initialisée | `__builtin_memset(&buf, 0, sizeof(buf))` |
| `R1 type=… expected=…` | mauvais type de pointeur | utiliser contexte, map ou pile |
| `math between … pointer` | arithmétique non bornée | masquer avec `& (taille - 1)` |
| `BPF program is too large` | > 1M instructions | simplifier ou découper |

> [!tip] La sévérité est une fonctionnalité
> Un refus n'est **jamais** un crash : rien n'est chargé, le noyau reste intègre. Ne cherchez pas à contourner le vérificateur — cela réintroduit les risques qu'il élimine.

## BTF et CO-RE : la portabilité

### Le problème

Les programmes eBPF accèdent aux structures du noyau via des **offsets en octets**, qui changent entre versions : un champ à l'octet 40 peut migrer à l'octet 48. Un binaire compilé pour un noyau produit alors des lectures fausses ailleurs. L'ancienne approche [[Tracer avec eBPF (bpftrace, BCC, libbpf)|BCC]] recompilait donc sur chaque machine cible (clang + en-têtes locaux) : images lourdes, démarrage coûteux, ne passe pas à l'échelle sur un parc hétérogène.

### BTF : la carte des types du noyau

**BTF** (BPF Type Format) est une description compacte de tous les types du noyau (structures, champs, tailles), intégrée aux noyaux modernes.

```bash
ls -l /sys/kernel/btf/vmlinux                                # ~6 Mo sur Ubuntu 24.04
test -f /sys/kernel/btf/vmlinux && echo "BTF disponible" || echo "BTF absent"
sudo bpftool btf dump file /sys/kernel/btf/vmlinux format c | head -20
```

BTF nécessite `CONFIG_DEBUG_INFO_BTF=y` (Ubuntu 20.04+, Debian 11+, RHEL 8.2+).

### vmlinux.h : en-têtes portables générés

```bash
sudo bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h
wc -l vmlinux.h        # ~150 631 lignes décrivant tout le noyau courant
```

Le programme inclut ce fichier unique et n'a plus besoin des en-têtes système installés.

### CO-RE : *Compile Once, Run Everywhere*

Grâce à l'attribut `preserve_access_index` du `vmlinux.h` généré, CO-RE procède en trois temps :

1. **Compilation avec relocations** — le compilateur ne fixe pas les offsets ; il annote « accède au champ X de la structure Y » et laisse un placeholder.
2. **Distribution** — le même binaire, avec ses relocations, part partout.
3. **Relocation au chargement** — sur la cible, `libbpf` lit le BTF local (`/sys/kernel/btf/vmlinux`), retrouve l'offset réel de chaque champ et réécrit les instructions avant de passer au vérificateur.

Résultat : le même binaire lit les bons champs sur un noyau 5.15 comme sur un 6.8.

| Critère | BCC (recompilation) | libbpf + CO-RE |
|---|---|---|
| Compilation | sur **chaque** machine | **une seule fois** |
| Dépendances cible | clang + en-têtes | aucune (BTF du noyau) |
| Démarrage | lent | rapide (binaire prêt) |
| Cas d'usage | prototypage, apprentissage | distribution sur parc hétérogène |

> [!warning] Points de vigilance CO-RE
> - **Sans BTF** (vieux noyaux sans `/sys/kernel/btf/vmlinux`), CO-RE n'est pas disponible → recompiler ou fournir un BTF externe.
> - **CO-RE relocalise, il n'invente pas** : si un champ disparaît entre versions, le programme doit gérer la variation explicitement (libbpf offre des tests de présence de champ).
> - **`vmlinux.h` reflète SON noyau** : deux noyaux → deux fichiers différents, c'est normal. La portabilité vient de la relocation au chargement, pas du `vmlinux.h` de compilation.

## Points clés

- **Les maps donnent aux programmes eBPF mémoire et communication** avec l'espace utilisateur ; on choisit le type selon l'usage (hash/array pour agréger, ring buffer pour un flux, per-CPU contre la contention).
- **Toujours tester le retour d'un `lookup` contre NULL** — c'est autant une bonne pratique qu'une exigence du vérificateur.
- **Le vérificateur applique quatre règles** : terminaison prouvable, accès mémoire typés et bornés, pile initialisée, valeur de map testée.
- **Un refus n'est jamais un crash** : rien n'est chargé, l'analyse est plafonnée à 1M d'instructions.
- **BTF décrit tous les types du noyau** et s'expose dans `/sys/kernel/btf/vmlinux`.
- **`vmlinux.h`, généré depuis le BTF, remplace les paquets d'en-têtes** noyau.
- **CO-RE = compiler une fois, relocaliser au chargement** via libbpf et le BTF local.
- **BCC recompile partout ; libbpf + CO-RE distribue un binaire portable** — le bon choix pour un parc hétérogène.

## Liens

- [[eBPF (comprendre)]] — les fondamentaux
- [[Tracer avec eBPF (bpftrace, BCC, libbpf)]] — BCC vs libbpf en pratique
- [[Sécurité eBPF (surface d'attaque, rootkits, durcissement)]]
- [[Cgroups]] · [[Namespaces]] · [[Capabilities]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Maps noyau/userspace](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/comprendre/maps-noyau-userspace/) · [Le vérificateur](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/comprendre/verificateur/) · [CO-RE & BTF](https://blog.stephane-robert.info/docs/admin-serveurs/linux/ebpf/comprendre/co-re-btf/)
