---
created: 03.08.2026 | 15:10
tags:
  - linux
  - depannage
  - systemd
  - services
---
# Dépanner un service (ne démarre pas, ne répond pas)

Les deux pannes de service les plus courantes : un service qui **refuse de démarrer** (état `failed` dans [[systemd & les services|systemd]]) et — plus vicieux — un service **`active (running)` qui ne répond plus**. La démarche s'appuie sur [[Méthode de dépannage]] et sur [[Les journaux (journald & journalctl)]].

## Cas A — Le service ne démarre pas : la démarche en 5 étapes

```bash
# 1. État du service : lire Active:, Result:, le code de sortie et les derniers logs
systemctl status nginx

# 2. Journal détaillé (-x = explications, -e = fin du journal, -u = filtrer l'unité)
journalctl -xeu nginx
journalctl -u nginx --since "5 min ago"   # variante : fenêtre temporelle

# 3. Tester la config AVANT de relancer (chaque service a sa commande)
nginx -t

# 4. Corriger la cause identifiée (voir tableau des suspects)

# 5. Relancer et confirmer
sudo systemctl daemon-reload      # OBLIGATOIRE si le fichier .service a changé
sudo systemctl restart nginx
systemctl status nginx
```

> [!warning] `daemon-reload` d'abord
> Après toute modification d'un fichier d'unité (`.service`), systemd garde **l'ancienne version en mémoire**. Sans `systemctl daemon-reload`, tu redémarres sur la config périmée.

### Valider la config selon le service

| Service | Test de config |
|---|---|
| Nginx | `nginx -t` |
| Apache | `apachectl configtest` |
| OpenSSH | `sshd -t` |
| Postfix | `postfix check` |
| BIND | `named-checkconf` |

## Les 7 causes classiques d'échec au démarrage

| # | Cause | Indice dans les logs | Diagnostic | Correction |
|---|---|---|---|---|
| 1 | Config invalide | `unknown directive`, `Failed to parse` | `nginx -t` (etc.) | corriger le fichier, retester |
| 2 | Port déjà occupé | `bind() failed (98: Address already in use)` | `sudo ss -tlnp \| grep :80` | stopper le concurrent ou changer de port |
| 3 | Fichier/répertoire manquant | `No such file or directory` | lire le chemin dans le log | `mkdir -p`, recréer le fichier |
| 4 | Permissions | `Permission denied` | `ls -la` sur le chemin cité | `chown`/`chmod` ([[Les permissions (chmod, chown)]]) |
| 5 | Bibliothèque/paquet absent | `error while loading shared libraries` | `ldd /usr/sbin/nginx \| grep "not found"` | installer le paquet |
| 6 | Fichier unité incorrect | `Invalid argument`, `Failed to parse service type` | `systemctl cat nginx.service` | `systemctl edit` + `daemon-reload` |
| 7 | Ordre de démarrage | démarre avant sa dépendance (BDD…) | `systemctl cat app \| grep -E "After\|Requires"` | ajouter `After=`/`Requires=` dans `[Unit]` |

## Décoder les codes de sortie systemd

Règle générale : **code < 125** = le programme lui-même a échoué ; **code ≥ 200** = systemd n'a pas pu préparer l'environnement (le problème est dans le fichier d'unité).

| Code | Nom | Cause typique |
|---|---|---|
| 1 / 2 | erreur générique / mauvais usage | bug ou arguments invalides du programme |
| 200 | EXIT_CHDIR | `WorkingDirectory=` introuvable |
| 203 | EXIT_EXEC | binaire d'`ExecStart=` introuvable **ou** non exécutable |
| 216 / 217 | EXIT_GROUP / EXIT_USER | le `Group=` / `User=` n'existe pas |
| 226 | EXIT_NAMESPACE | directive d'isolation en échec (`PrivateTmp=`, `ProtectSystem=`…) |

```bash
systemctl show nginx -p ExecMainStatus    # code de sortie exact
systemctl show nginx -p NRestarts         # nombre de redémarrages
systemctl list-units --state=failed       # tous les services en échec
sudo systemctl reset-failed nginx         # nettoyer l'état failed après correction
```

> [!warning] Trois pièges des codes de sortie
> 1. Le **même code** (ex. 203) couvre des messages différents (fichier absent *vs* non exécutable) → lire le **message**, pas seulement le code.
> 2. `systemctl status` affiche `status=78` là où `journalctl` affiche `status=78/CONFIG` : c'est le **même** code.
> 3. Un service avec `Restart=always` qui plante **en boucle** peut ne **jamais** apparaître en `failed` (le seuil par défaut est 5 redémarrages en 10 s) → surveiller `NRestarts`.

### Diagnostic avancé

```bash
systemctl cat app.service | grep ExecStart   # récupérer la commande…
sudo /usr/sbin/nginx -t                      # …et l'exécuter à la main : erreur complète
systemctl show nginx -p LimitNOFILE,MemoryMax  # limites de ressources (cgroups)
```

## Cas B — Le service est `active` mais ne répond pas

C'est le pire scénario : systemd est un **miroir menteur** — il vérifie que le processus **existe**, pas qu'il **fonctionne**. Première étape : **qualifier** le symptôme avec `curl`.

```bash
curl -s -o /dev/null -w 'http %{http_code} en %{time_total}s\n' -m 5 http://IP:80
# Code retour 28 = timeout (5 s pleines)  → processus gelé ou I/O bloquée
# Code retour 7  = refus immédiat        → rien n'écoute sur CETTE adresse
```

### B1 — Processus gelé (curl timeout, code 28)

```bash
MAIN=$(systemctl show -p MainPID --value nginx)   # PID principal
ps -o pid,stat,wchan:20,cmd -p "$MAIN"            # lettre d'état + wchan
grep -E '^(Name|State):' /proc/$MAIN/status       # état réel via /proc
timeout 5 strace -p "$MAIN"                       # confirmation (dernier recours)
```

| État `ps` | Signification | Action |
|---|---|---|
| `S` / `R` | sommeil normal / en cours | normal |
| `T` | **stoppé** (SIGSTOP reçu) | `systemctl kill --signal=SIGCONT nginx` |
| `D` | **sommeil ininterruptible** (I/O morte : NFS, disque HS) | traiter la cause (voir [[Dépannages critiques (fs en lecture seule, boot bloqué)]]) |

Autres signatures : `ss -tlnp` montre un `Recv-Q` **> 0** sur un socket LISTEN = l'application n'accepte plus les connexions.

> [!warning] Journal vide ≠ pas de problème
> Un processus gelé **n'écrit plus ses logs**. L'absence d'erreur dans le journal pendant une panne est une **information**, pas un soulagement — aller lire l'état réel dans `/proc`.

### B2 — Mauvaise adresse d'écoute (curl refus, code 7)

```bash
ss -tlnp | grep ':80\b'
# 127.0.0.1:80 → n'accepte QUE le trafic local
# 0.0.0.0:80  → accepte le réseau
```

Symptôme classique : « ça marche en local, pas à distance ». `nginx -t` **passe** (il valide la syntaxe, pas l'intention). Correction : `listen 0.0.0.0:80;` dans la config, puis `systemctl reload` et revérifier avec `ss`.

> [!tip] Tester depuis le point de vue du vrai client
> Un `curl 127.0.0.1` qui répond ne prouve rien pour les clients du réseau. Toujours tester **aussi** sur l'IP réelle du serveur.

## Tableau de dépannage rapide

| Symptôme | Cause probable | Solution |
|---|---|---|
| `failed (Result: exit-code)` | config invalide, dépendance absente | `journalctl -xeu svc` + corriger |
| `failed (Result: timeout)` | démarrage trop lent | augmenter `TimeoutStartSec` |
| `failed (Result: signal)` | processus tué (OOM ?) | `dmesg \| grep -i oom` |
| `status=203/EXEC` | binaire introuvable / non exécutable | vérifier `ExecStart` |
| `status=200/CHDIR` | répertoire de travail manquant | vérifier `WorkingDirectory` |
| démarre puis s'arrête | mauvais `Type=` (forking vs simple) | corriger le fichier d'unité |
| actif mais curl timeout (28) | processus gelé (`T`/`D`) | `SIGCONT` ou traiter l'I/O |
| actif mais curl refus (7) | écoute sur 127.0.0.1 | corriger le `listen`, reload |
| lent mais répond | saturation ressources | `uptime`, `vmstat` → [[Surveiller un système (ressources & santé)]] |

> [!tip] Installer les outils AVANT la crise
> `strace` et `lsof` sont absents des images cloud minimales. En pleine panne, on ne peut pas toujours installer des paquets — les prévoir dans l'image de base.

## Points clés

- **`systemctl status` + `journalctl -xeu svc`** résolvent ~90 % des cas « ne démarre pas ».
- **Tester la config** (`nginx -t`, `sshd -t`…) avant tout restart ; **`daemon-reload`** après toute modif d'unité.
- Codes de sortie : **≥ 200 = problème d'unité systemd** (203 = binaire, 217 = user inexistant).
- Un service en boucle de crash peut **ne jamais passer `failed`** → surveiller `NRestarts` ; nettoyer avec `reset-failed`.
- « Actif mais muet » : **qualifier avec `curl -m 5`** — code 28 = processus gelé, code 7 = mauvaise adresse d'écoute.
- État `T` → **`SIGCONT`** ; état `D` (I/O morte) → traiter le stockage, le signal ne suffit pas.
- **`127.0.0.1` vs `0.0.0.0`** explique « local OK, distant KO » — c'est la config du service, pas le pare-feu.
- Processus gelé = **plus de logs** : vérifier `/proc/PID/status`, pas seulement le journal.

## Liens

- [[Méthode de dépannage]] · [[systemd & les services]] · [[Les journaux (journald & journalctl)]]
- [[Retrouver l'accès SSH]] · [[Dépannages critiques (fs en lecture seule, boot bloqué)]]
- [[Surveiller un système (ressources & santé)]] · [[Les permissions (chmod, chown)]] · [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Un service qui ne démarre pas](https://blog.stephane-robert.info/docs/admin-serveurs/linux/depanner/service-ne-demarre-pas/) · [Un service actif qui ne répond pas](https://blog.stephane-robert.info/docs/admin-serveurs/linux/depanner/service-ne-repond-pas/)
