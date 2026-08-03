---
created: 03.08.2026 | 14:22
tags:
  - linux
  - securite
  - durcissement
  - systemd
  - sandboxing
---

# Sandboxing systemd (durcir un service)

systemd sait confiner chaque service via des directives de sandboxing (namespaces, seccomp, capabilities) **sans modifier le code applicatif** : filesystem en lecture seule, /tmp privé, appels système filtrés. C'est le complément par-service du MAC ([[SELinux & AppArmor (contrôle d'accès obligatoire)]]) et l'application directe du moindre privilège ([[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]) — bases dans [[systemd & les services]].

## Mesurer l'exposition

```bash
systemd-analyze security                 # tous les services, score 0-10
systemd-analyze security nginx.service   # détail d'un service
```

Score bas = mieux confiné ; libellés : `SAFE` → `OK` → `MEDIUM` → `EXPOSED` → `UNSAFE` → `DANGEROUS`. Un nginx par défaut affiche ~9.6 (UNSAFE) ; la liste détaille chaque directive absente.

## Méthodologie : le drop-in

> [!tip] Jamais d'édition du fichier du paquet
> Ne touchez pas `/lib/systemd/system/*.service` (écrasé aux mises à jour). Utilisez un drop-in :
> ```bash
> sudo systemctl edit nginx.service     # crée /etc/systemd/system/nginx.service.d/override.conf
> sudo systemctl daemon-reload && sudo systemctl restart nginx.service
> systemctl cat nginx.service           # unité fusionnée (paquet + drop-ins)
> systemctl revert nginx.service        # supprimer les surcharges
> ```

## Base de durcissement validée (nginx : 9.6 → 3.5 OK)

```ini
[Service]
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/log/nginx /var/lib/nginx /run
ProtectHome=true
PrivateTmp=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
RestrictNamespaces=true
RestrictSUIDSGID=true
LockPersonality=true
SystemCallFilter=@system-service
SystemCallArchitectures=native
CapabilityBoundingSet=CAP_NET_BIND_SERVICE CAP_SETUID CAP_SETGID CAP_CHOWN CAP_DAC_OVERRIDE
UMask=0077
```

## Directives et risques de casse

| Directive | Effet | Casse potentielle |
|---|---|---|
| `NoNewPrivileges=true` | Bloque l'élévation via execve setuid/caps | Binaires setuid appelés (ping, sudo) |
| `ProtectSystem=strict` | FS entier en lecture seule | Toute écriture hors `ReadWritePaths` |
| `ReadWritePaths=` | Chemins inscriptibles explicites | Oubli d'un chemin nécessaire |
| `ProtectHome=true` | Masque `/home` et `/root` | Service lisant des données utilisateur |
| `PrivateTmp=true` | `/tmp` isolé par service | Échanges de fichiers inter-services |
| `ProtectKernelTunables=true` | `/proc/sys` en lecture seule | Service ajustant des sysctl |
| `ProtectKernelModules=true` | Interdit modprobe/rmmod | Chargement de modules |
| `ProtectControlGroups=true` | Masque `/sys/fs/cgroup` | Manipulation de cgroups |
| `RestrictAddressFamilies=` | Familles de sockets autorisées | Socket d'une famille absente |
| `RestrictNamespaces=true` | Interdit clone/unshare de namespaces | Sandboxing interne, conteneurs |
| `RestrictSUIDSGID=true` | Interdit de poser des bits setuid/setgid | chmod spéciaux |
| `LockPersonality=true` | Bloque personality() | Changement d'architecture d'exécution |
| `SystemCallFilter=@system-service` | Filtre seccomp par groupes | Appel hors du groupe |
| `SystemCallArchitectures=native` | Une seule ABI acceptée | Code 32-bit sur 64-bit |
| `CapabilityBoundingSet=` | Liste blanche de capabilities | Capability essentielle retirée |
| `UMask=0077` | Fichiers créés en `rw-------` | Partage de fichiers attendu |
| `MemoryDenyWriteExecute=true` | W^X strict en mémoire | **Casse tout JIT** |
| `PrivateNetwork=true` / `PrivateIPC=true` | Coupe réseau système / IPC | Services réseau (nginx : à éviter) |
| `ProcSubset=pid` | Masque presque tout /proc | Inadapté à la plupart des services |

> [!warning] MemoryDenyWriteExecute et les moteurs JIT
> Node.js/V8 → SIGTRAP, JVM → exit immédiat, .NET/CoreCLR → crash, LuaJIT → échec. OK pour Python (sans JIT), Go, nginx (C). À réserver aux services sans interpréteur JIT.

## Codes d'échec typiques

| Code | Nom | Cause | Correction |
|---|---|---|---|
| **226** | EXIT_NAMESPACE | `ProtectSystem=strict` sans `ReadWritePaths` corrects, chemin inexistant | `journalctl -u svc` (« Failed to setup namespace ») ; lister les accès réels : `strace -f -e trace=%file ...` puis compléter `ReadWritePaths` |
| **228** | EXIT_SECCOMP | `SystemCallFilter` trop restrictif | Repartir de `@system-service`, affiner ensuite ; `@privileged` et `@resources` en exclusion cassent souvent |
| **232** | EXIT_ADDRESS_FAMILIES | Famille de socket bloquée | `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6` |

> [!warning] Service « actif » mais qui ne sert plus
> `systemctl is-active` dit `active`, le port écoute, mais `curl` retourne 000 : causes fréquentes `ProcSubset=pid`, `SystemCallFilter=~@privileged ~@resources` trop agressif, capability manquante. Retirer les directives pointues puis les réintroduire **une par une** avec test fonctionnel entre chaque.

## Validation post-durcissement

```bash
systemd-analyze security nginx.service | grep "Overall"   # avant : 9.6 UNSAFE
sudo systemctl daemon-reload && sudo systemctl restart nginx.service
systemd-analyze security nginx.service | grep "Overall"   # après : 3.5 OK
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1/  # test fonctionnel : 200
journalctl -u nginx --follow                                # observer les kills éventuels
```

Lynis détecte ce durcissement via le test **BOOT-5264** (services EXPOSED/UNSAFE remontés). Conformité **ANSSI-BP-028 R64** (privilèges des services) et **R65** (cloisonnement).

## Checklist de déploiement

1. VM de test dédiée ; baseline `systemd-analyze security <svc>`.
2. Drop-in via `systemctl edit`, base consolidée ci-dessus.
3. `daemon-reload` + restart, test fonctionnel complet (requête réelle, logs, écritures).
4. Score final vérifié, puis déploiement en production.
5. Audit Lynis : BOOT-5264 ne remonte plus le service.

## Points clés

- **`systemd-analyze security`** donne un score d'exposition 0-10 par service — mesurer avant/après.
- **Toujours passer par un drop-in** (`systemctl edit`), jamais par le fichier du paquet ; `systemctl revert` pour annuler.
- **Trio de base** : `NoNewPrivileges` + `ProtectSystem=strict` + `ReadWritePaths` explicites.
- **Codes d'échec parlants** : 226 = namespace/chemins, 228 = seccomp, 232 = famille de socket.
- **`SystemCallFilter=@system-service`** comme point de départ permissif, affiner ensuite.
- **`MemoryDenyWriteExecute` interdit aux services JIT** (Node, JVM, .NET).
- **Réintroduire les directives une par une** avec test fonctionnel — un service peut être « actif » mais hors service.
- Couvre **ANSSI R64/R65** ; complément du MAC, pas un substitut.

## Liens

- [[systemd & les services]] — fonctionnement des unités
- [[SELinux & AppArmor (contrôle d'accès obligatoire)]] — le MAC complémentaire
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[Durcir le noyau (sysctl)]] — ce que `ProtectKernelTunables` fige côté service
- [[fapolicyd (liste blanche d'exécutables)]] · [[Durcir SSH]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [Sandboxing systemd — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/securiser/durcissement/systemd/)
