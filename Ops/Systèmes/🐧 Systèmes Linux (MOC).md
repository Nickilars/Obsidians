---
created: 24.06.2026 | 11:00
updated: 03.08.2026 | 18:00
tags:
  - linux
  - systemes
  - moc
  - index
---
# 🐧 Systèmes (Linux) — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [Administration Linux — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/).
> Le parcours suit la logique du métier : **comprendre** (A–C) → **exploiter** (D–G) → **maintenir** (H–K) → **sécuriser** (L) → **dépanner** (M) → **aller plus loin** (N–P).

## 🚧 A. Fondamentaux — *comprendre le système*

1. [[Qu'est-ce que Linux]] — noyau, distributions, où on le trouve
2. [[Choisir sa distribution serveur (Debian, Ubuntu, AlmaLinux)]] — comparatif, cycles de support
3. [[L'arborescence des fichiers (FHS)]] — `/`, `/etc`, `/var`, `/home`…
4. [[Le shell & se connecter (SSH)]] — terminal, Bash, connexion distante
5. [[Anatomie d'une commande & obtenir de l'aide (man)]] — options, code retour `$?`, man/apropos/tldr
6. [[Liens physiques & symboliques]] — inodes, `ln`/`ln -s`, liens cassés
7. [[Variables d'environnement & expansions du shell]] — PATH, export, globs, `$()`, quoting

## ✅ B. Ligne de commande — *le travail quotidien*

8. [[Naviguer & manipuler des fichiers]] — ls/cd/cp/mv/rm, lire, globbing
9. [[Rechercher (find, grep)]] — fichiers (find) vs texte (grep), audits SUID
10. [[Pipes, redirections & filtres]] — `|`, `>`/`>>`, stdin/stdout/stderr
11. [[Éditer un fichier (vi & nano)]] — nano (simple), vi/vim (partout, à modes)
12. [[Vim avancé, Neovim & micro]] — text objects, macros, splits, LSP

## ✅ C. Traiter du texte & des données — *le cœur du métier admin*

13. [[Expressions régulières (bases)]] — BRE vs ERE, ancres, classes, quantificateurs
14. [[awk (traiter des colonnes)]] — champs `$1`…`$NF`, BEGIN/END, tableaux associatifs
15. [[sed (éditer un flux)]] — substitutions, adresses, `-i` en place
16. [[cut, tr & paste (transformer du texte)]] — colonnes, traduire/supprimer, recoller
17. [[sort, uniq & wc (trier, compter, dédoublonner)]] — le pipeline « top N »
18. [[jq (traiter du JSON)]] — filtrer/transformer du JSON, APIs
19. [[diff (comparer des fichiers)]] — patchs, dérive de configuration
20. [[Rechercher-remplacer dans des fichiers]] — sed en masse vs interactif
21. [[Redirections avancées, xargs & parallel]] — here-docs, `<(…)`, traitement de masse
22. [[Suivre un log en temps réel (tail -f, less +F)]] — `-F`, buffering, `journalctl -f`

## ✅ D. Utilisateurs & permissions — *qui peut faire quoi*

23. [[Utilisateurs & groupes]] — UID, root, comptes de service, groupes
24. [[Les permissions (chmod, chown)]] — rwx, octal (755/644/600), propriétaire
25. [[sudo & élévation de privilèges]] — élever ponctuellement, visudo, moindre privilège
26. [[ACL (permissions fines)]] — getfacl/setfacl, mask, héritage

## ✅ E. Processus & services — *ce qui tourne sur la machine*

27. [[Les processus (ps, top, signaux)]] — PID, états STAT, kill & signaux, nice
28. [[Jobs & arrière-plan (&, nohup, disown)]] — fg/bg, survivre à la déconnexion
29. [[Limites de ressources & origine des processus (ulimit, witr)]] — soft/hard, LimitNOFILE
30. [[systemd & les services]] — units, targets, drop-ins, dépendances
31. [[Les journaux (journald & journalctl)]] — journalctl, persistance, filtres
32. [[logrotate (rotation des journaux)]] — rétention des logs texte

## ✅ F. Scripts & automatisation

33. [[Scripter en Bash]] — shebang, `set -euo pipefail`, ShellCheck
34. [[Variables & paramètres (Bash)]] — `$@`, expansions, tableaux
35. [[Conditions & tests (Bash)]] — `[[ ]]` vs `(( ))`, regex `=~`, `case`
36. [[Boucles for, while, until (Bash)]] — `while IFS= read -r`, piège du sous-shell
37. [[Fonctions (Bash)]] — `local`, echo vs return, bibliothèques
38. [[Scripts robustes (set -euo pipefail, trap)]] — trap, mktemp, secrets
39. [[Déboguer un script Bash]] — `bash -n`/`-x`, PS4, trap ERR
40. [[Personnaliser son shell (bash, zsh, fish)]] — PS1, alias, zsh/fish
41. [[Planifier des tâches (cron & timers)]] — cron, `at`, timers systemd

## ✅ G. SSH & accès distant

42. [[Clés SSH (créer & gérer)]] — Ed25519, ssh-copy-id, ssh-agent
43. [[SSH client & fichier config]] — `~/.ssh/config`, alias, ProxyJump
44. [[Serveur OpenSSH (sshd_config)]] — `sshd -t`, reload sans se verrouiller
45. [[Exécuter des commandes à distance (SSH)]] — quoting, `-t`, `bash -s`
46. [[Tunnels SSH (-L, -R, -D, ProxyJump)]] — port forwarding, SOCKS, autossh

## ✅ H. Archives & transferts

47. [[tar & compression (archiver, restaurer)]] — gzip/xz/zstd, incrémental
48. [[curl, wget & httpie (télécharger, requêter)]] — `-fsSL`, reprise, APIs
49. [[scp & sftp (copier via SSH)]] — one-shot vs session, batch
50. [[rsync (synchroniser)]] — différentiel, règle du slash, `--delete`
51. [[Vérifier l'intégrité d'un fichier (checksums)]] — sha256sum, GPG

## ✅ I. Paquets & logiciels

52. [[Gérer les paquets (apt & dnf)]] — dépôts, deb822, pinning, history
53. [[Autres gestionnaires de paquets (apk, pacman, zypper)]] — Alpine, Arch, SUSE
54. [[Autres méthodes d'installation]] — Snap/Flatpak, .deb/.rpm, sources
55. [[fpm & Flatpak (créer des paquets, apps sandboxées)]] — fabriquer ses paquets
56. [[Mises à jour de sécurité & dépendances cassées]] — unattended-upgrades, réparation

## ✅ J. Stockage & systèmes de fichiers

57. [[Disques, partitions & montage]] — lsblk, parted/GPT, fstab (UUID)
58. [[Choisir un système de fichiers (ext4, XFS, Btrfs)]] — comparatif & admin
59. [[LVM (volumes logiques)]] — PV/VG/LV, agrandir à chaud
60. [[LVM avancé (snapshots, thin provisioning, pvmove)]] — CoW, surallocation
61. [[RAID logiciel (mdadm)]] — niveaux, `/proc/mdstat`, remplacement de disque
62. [[Chiffrement de disque (LUKS)]] — cryptsetup, crypttab, TPM2/Clevis
63. [[Le swap]] — swapfile, priorités, zram, swappiness
64. [[autofs (automontage à la demande)]] — maps, timeout
65. [[Surveiller l'espace disque (df, du)]] — df vs du, inodes, disque plein
66. [[Quotas disque & capacité]] — quotas ext4/XFS, fichiers supprimés ouverts
67. [[Performances disques (iostat, fio)]] — IOPS vs latence, benchmarks fiables
68. [[Stockage réseau (NFS, SMB, iSCSI)]] — fichiers vs blocs

## ✅ K. Réseau & observation

69. [[Le réseau sous Linux (ip, ss, résolution DNS)]] — interfaces, routes, ports
70. [[Configurer le réseau (Netplan, NetworkManager)]] — YAML vs nmcli, persistance
71. [[Bond & bridge (agrégation de liens)]] — LACP, active-backup, bridges VM
72. [[Identifier son système (os-release, uname, hostnamectl)]] — avant d'intervenir
73. [[Surveiller un système (ressources & santé)]] — CPU/RAM/disque/réseau, méthode USE
74. [[Surveiller la mémoire]] — `available`, OOM killer, vmstat si/so
75. [[Performances & charge système (load average)]] — load ÷ cœurs, PSI
76. [[tuned (profils de performance)]] — profils cohérents
77. [[Démarrage, reboot & paramètres noyau]] — targets, rescue, cmdline GRUB

## ✅ L. Sécuriser un serveur

**Principes & conformité**
78. [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
79. [[Référentiels de durcissement (CIS, ANSSI BP-028)]] — niveaux, remédiation
80. [[Auditer un serveur (OpenSCAP, Lynis)]] — mesurer la conformité

**Comptes & privilèges**
81. [[Administrer les comptes (politique de mots de passe, comptes de service)]]
82. [[Authentification centralisée (LDAP & SSSD)]] — annuaire, NSS/PAM
83. [[Déléguer & durcir sudo (sudoers)]] — alias, sudoreplay, R38–R44
84. [[Durcir les points de montage (noexec, nosuid, nodev)]] — /tmp, /dev/shm

**Réseau & exposition**
85. [[Introduction aux pare-feux Linux (netfilter)]] — hooks, conntrack, deny-by-default
86. [[nftables]] — le pare-feu moderne du noyau
87. [[firewalld & UFW]] — les frontends de distribution
88. [[NAT & redirection de ports]] — masquerade, DNAT, ip_forward
89. [[Durcir SSH]] — clés uniquement, crypto moderne, ssh-audit

**Noyau, services & MAC**
90. [[Durcir le noyau (sysctl)]] — anti-spoofing, ASLR, kptr_restrict
91. [[Modules noyau, GRUB & noyau durci (KSPP)]] — blacklist, mot de passe GRUB
92. [[Sandboxing systemd (durcir un service)]] — Protect*, SystemCallFilter
93. [[SELinux & AppArmor (contrôle d'accès obligatoire)]] — DAC vs MAC, contextes
94. [[fapolicyd (liste blanche d'exécutables)]] — whitelisting RHEL
95. [[auditd (journalisation d'audit)]] — piste d'audit, mode immuable

## ✅ M. Dépannage

96. [[Méthode de dépannage]] — démarche systématique, checklist des 2 minutes
97. [[Dépanner un service (ne démarre pas, ne répond pas)]] — `journalctl -xeu`, codes d'échec
98. [[Retrouver l'accès SSH]] — qualifier l'erreur, SELinux, StrictModes
99. [[Dépannages critiques (fs en lecture seule, boot bloqué)]] — EROFS vs EIO, mode urgence

## 🔬 N. Internals — *comment ça marche vraiment*

100. [[Cgroups]] — plafonner CPU/mémoire/IO (v2, systemd)
101. [[Namespaces]] — les 8 namespaces qui isolent un processus
102. [[Capabilities]] — découper root en privilèges granulaires

## 🐝 O. eBPF — *observer & durcir le noyau*

103. [[eBPF (comprendre)]] — hooks, JIT, premier programme
104. [[eBPF (maps, vérificateur, CO-RE & BTF)]] — le socle technique
105. [[Tracer avec eBPF (bpftrace, BCC, libbpf)]] — les trois outils
106. [[Sécurité eBPF (surface d'attaque, rootkits, durcissement)]] — BPFDoor, BPF LSM

## 🧰 P. Environnements & outils

107. [[WSL2 (Linux sous Windows)]] — noyau Linux sous Windows, interop
108. [[Nix & NixOS (aperçu)]] — store immuable, générations, flakes
109. [[Périphériques & matériel (lspci, lsusb, dmidecode)]] — inventaire, udev
110. [[Certifications Linux (RHCSA, LFCS)]] — choisir et préparer

## 📋 Mémos

- [[📋 Linux - Cheat Sheet]] — les commandes du quotidien en un coup d'œil
- [[📋 Sécurité Linux - Cheat Sheet]] — durcissement, firewall, audit, MAC

## 🧭 Pratiques d'exploitation (hors technique pure)

- [[Travail ingrat & dette technique (toil)]] — règle des 50 %, quadrant de Fowler
- [[Patch management, baselines & drift]] — cycle de patching, dérive de conf
- [[Capacity planning & responsabilités de l'admin]] — runway, seuils, PCA/PRA

## 🔗 Déjà dans le vault

- [[Comment fonctionnent les conteneurs]] — les conteneurs reposent sur [[Namespaces]] et [[Cgroups]]
- [[Le shell & se connecter (SSH)|SSH]] ↔ [[Inspecter sa configuration (ip, ss)|outils réseau]] · [[Pare-feu (firewall & UFW)|UFW côté réseau]]
- [[🌿 Git (MOC)|Git]] et la plupart des outils Dev/Ops s'utilisent en ligne de commande
- [[Qu'est-ce que l'observabilité]] — la suite logique de la section K (observation)

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] · [[🗺️ Carte du savoir]]
