---
created: 03.08.2026 | 11:27
tags:
  - linux
  - securite
  - durcissement
  - noyau
  - sysctl
---

# Durcir le noyau (sysctl)

`sysctl` permet de régler à chaud des centaines de paramètres du noyau : c'est le premier levier de durcissement runtime (réseau, mémoire, exposition du noyau), aligné sur les **CIS Benchmarks** et **ANSSI-BP-028 v2.0**. Il s'inscrit dans les [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]] et complète [[Modules noyau, GRUB & noyau durci (KSPP)]].

## Mécanique sysctl

```bash
sysctl -n kernel.kptr_restrict            # lire une valeur
sudo sysctl -w kernel.kptr_restrict=2     # modifier à chaud (perdu au reboot)
sudo sysctl --system                      # recharger tous les fichiers sysctl.d
sudo sysctl -p /etc/sysctl.d/99-hardening.conf   # appliquer/valider UN fichier
```

Persistance dans `/etc/sysctl.d/99-hardening.conf` : le préfixe `99-` garantit un chargement en dernier. Précédence : `/etc` > `/run` > `/usr/lib` ; entre fichiers d'un même répertoire, l'ordre lexical tranche.

> [!warning] Erreurs silencieuses
> `sysctl --system` implique `-e` : une clé inconnue ou mal orthographiée passe **totalement inaperçue**. Pour détecter les fautes, appliquer le fichier ciblé avec `sysctl -p <fichier>` puis relire les valeurs effectives.

## Paramètres réseau

### Routage et redirections ICMP

```bash
net.ipv4.ip_forward = 0                        # pas de routage (0 sauf routeur/K8s)
net.ipv4.conf.all.accept_redirects = 0         # refuser les redirections ICMP
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
net.ipv4.conf.all.send_redirects = 0           # ne pas en émettre non plus
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0      # pas de routage dicté par la source
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
```

Objectif : empêcher le détournement de trafic via redirections ICMP ou routage forcé par la source.

### Anti-spoofing et robustesse TCP

```bash
net.ipv4.conf.all.rp_filter = 1                # reverse path filtering strict
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.log_martians = 1             # journaliser les paquets aberrants
net.ipv4.conf.default.log_martians = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1       # anti-smurf
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.tcp_syncookies = 1                    # anti SYN flood
net.ipv4.tcp_rfc1337 = 1                       # protection TIME-WAIT assassination
net.ipv6.conf.all.accept_ra = 0                # ignorer les Router Advertisements
net.ipv6.conf.default.accept_ra = 0
```

## Paramètres noyau (exposition et mémoire)

```bash
kernel.kptr_restrict = 2            # masque les adresses noyau à tous, root compris
kernel.dmesg_restrict = 1           # dmesg réservé aux privilégiés
kernel.randomize_va_space = 2       # ASLR complet
kernel.yama.ptrace_scope = 1        # ptrace restreint (exige le LSM Yama)
kernel.unprivileged_bpf_disabled = 2  # eBPF fermé aux non-privilégiés
net.core.bpf_jit_harden = 2         # durcit le JIT BPF
kernel.kexec_load_disabled = 1      # interdit kexec (charge un autre noyau)
```

## Paramètres système de fichiers

```bash
fs.protected_hardlinks = 1     # anti-attaques par liens durs
fs.protected_symlinks = 1      # anti-attaques par symlinks (répertoires sticky)
fs.protected_fifos = 2         # FIFO dans répertoires world-writable
fs.protected_regular = 2       # fichiers réguliers idem
fs.suid_dumpable = 0           # pas de core dump des binaires setuid
```

## Vérification

```bash
sysctl net.ipv4.conf.all.rp_filter kernel.kptr_restrict kernel.yama.ptrace_scope
# Preuve visuelle de kptr_restrict=2 : les adresses de /proc/kallsyms sont à zéro, même pour root
sudo head /proc/kallsyms
```

## Réglages qui cassent

> [!warning] Quatre paramètres à contextualiser
> - **`ip_forward = 0`** casse Kubernetes, Docker et tout NAT — un routeur ou nœud K8s le remet à 1 (cf. [[NAT & redirection de ports]]).
> - **`rp_filter = 1`** (strict) casse le routage asymétrique et les hôtes multi-homés ; la valeur `2` (loose) est souvent préférable. Le noyau applique `max(conf.all, conf.<iface>)`.
> - **`accept_ra = 0`** suppose une conf IPv6 statique — problème si l'adresse vient des Router Advertisements.
> - **`kexec_load_disabled = 1`** désactive kdump (capture de crash noyau).

> [!info] Interactions à connaître
> - **NetworkManager / systemd-networkd** réappliquent leurs réglages *après* systemd-sysctl : corriger côté gestionnaire réseau (ex. `IPv4ReversePathFilter=` pour networkd) plutôt qu'empiler des sysctl.
> - **`kernel.yama.ptrace_scope` n'existe que si le LSM Yama est chargé** : vérifier `cat /sys/kernel/security/lsm`, sinon ajouter `yama` au paramètre `lsm=` du boot (cf. [[Modules noyau, GRUB & noyau durci (KSPP)]]).

## Conteneurs vs VM

La plupart des clés noyau ne sont **pas namespacées** : depuis un conteneur, elles sont en lecture seule.

| Famille | Conteneur | VM / physique |
|---|---|---|
| `kernel.*` (hors IPC) | Lecture seule | Modifiable |
| `fs.*` | Lecture seule | Modifiable |
| `kernel.*` IPC | Modifiable | Modifiable |
| `net.*` | Modifiable (namespace réseau) | Modifiable |

Le durcissement noyau complet se fait donc sur **l'hôte ou la VM**, jamais depuis un conteneur applicatif.

## Correspondance ANSSI

R8 (mémoire/ASLR), R9 (noyau), R11 (Yama/ptrace), R12 (réseau IPv4), R13 (IPv6), R14 (systèmes de fichiers).

## Points clés

- **Persistance** dans `/etc/sysctl.d/99-hardening.conf`, application par `sysctl --system`, validation fichier par fichier avec `sysctl -p`.
- **Réseau** : refuser redirections ICMP et source routing, `rp_filter`, `tcp_syncookies=1`, `log_martians=1`.
- **Noyau** : `kptr_restrict=2`, `dmesg_restrict=1`, ASLR complet (`randomize_va_space=2`), ptrace restreint via Yama, eBPF non privilégié fermé.
- **FS** : `protected_symlinks/hardlinks/fifos/regular` + `suid_dumpable=0`.
- **`sysctl --system` avale les clés inconnues sans erreur** — toujours relire les valeurs effectives.
- **Tester sur VM ou avec console de secours** : un mauvais réglage réseau appliqué à distance coupe l'accès.
- **Les conteneurs ne peuvent pas durcir le noyau** : agir sur l'hôte.
- **Adapter au rôle** : routeur, nœud K8s et serveur applicatif n'ont pas le même jeu de valeurs.

## Liens

- [[Modules noyau, GRUB & noyau durci (KSPP)]] — la suite du durcissement noyau
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[NAT & redirection de ports]] — le cas légitime de `ip_forward=1`
- [[Sandboxing systemd (durcir un service)]] — `ProtectKernelTunables` protège ces réglages
- [[Introduction aux pare-feux Linux (netfilter)]] · [[Durcir SSH]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [Durcissement sysctl — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/securiser/durcissement/sysctl/)
