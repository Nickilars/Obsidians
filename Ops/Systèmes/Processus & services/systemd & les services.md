---
created: 24.06.2026 | 12:30
tags:
  - linux
  - systemd
  - services
---
# systemd & les services

## Qu'est-ce que systemd

<mark style="background: #ADCCFFA6;">systemd</mark> est le **gestionnaire de système et de services** de la plupart des distributions Linux modernes. C'est le **PID 1** (le premier [[Les processus (ps, top, signaux)|processus]], lancé par le noyau) : il démarre le système et **supervise les services** (les *daemons*) — les lancer, les redémarrer s'ils tombent, gérer leurs dépendances.

> Un **service** (ou *daemon*) est un programme qui tourne en arrière-plan en permanence : nginx, ssh, postgresql, docker… systemd les maintient en vie. C'est l'alternative propre au [[Les processus (ps, top, signaux)|`&`/nohup]] pour un programme durable.

### systemd vs l'ancien SysV init

| Aspect | SysV init | systemd |
|---|---|---|
| Démarrage | séquentiel, un script à la fois | **parallèle**, graphe de dépendances |
| Supervision | aucune après lancement | permanente, politique de redémarrage |
| Suivi des processus | fichier PID (souvent faux) | **cgroups** (tous les enfants suivis) |
| Journaux | dispersés dans `/var/log/` | centralisés ([[Les journaux (journald & journalctl)|journald]]) |
| Format | scripts shell de 100-300 lignes | fichiers déclaratifs de 10-20 lignes |

> [!info] Les cgroups : pourquoi `stop` ne laisse pas d'orphelins
> Chaque service vit dans son propre **cgroup** : tous ses processus enfants sont suivis (même détachés), `systemctl stop` élimine le groupe entier, et les limites CPU/mémoire s'appliquent au groupe. `systemctl status` affiche l'arborescence réelle (ligne `CGroup:`).

Vocabulaire à ne pas confondre : **systemd** (le processus PID 1) ≠ **systemctl** (la commande cliente) ; une **unit** est la notion générale, un *service* n'est qu'**un type** d'unit.

## `systemctl` — piloter les services

La commande centrale. Le quotidien :

```bash
systemctl status nginx        # état d'un service (actif ? depuis quand ? logs récents)
sudo systemctl start nginx    # démarrer
sudo systemctl stop nginx     # arrêter
sudo systemctl restart nginx  # redémarrer (tue et relance le processus)
sudo systemctl reload nginx   # recharger la CONFIG sans couper (si ExecReload= existe)
```

> En production, préférer `reload` à `restart` quand le service le supporte : la config est relue **sans interruption** des requêtes en cours.

Vérifications « en un mot », idéales pour les scripts :

```bash
systemctl is-active nginx     # active | inactive | failed | activating
systemctl is-enabled nginx    # enabled | disabled | static | masked
systemctl is-failed nginx     # failed si en échec
systemctl reset-failed nginx  # réinitialiser l'état d'échec
```

### Les états d'un service

| État | Signification |
|---|---|
| `active (running)` | tourne, processus vivant |
| `active (exited)` | tâche terminée avec succès (normal pour `Type=oneshot`) |
| `inactive (dead)` | arrêté proprement |
| `failed` | échec — la raison est dans le journal |
| `activating` / `deactivating` | transitoire |
| `masked` | bloqué vers `/dev/null`, indémarrable |

## Démarrage automatique : `enable` vs `start`

> [!tip] La distinction qui piège tout le monde
> - **`start`** = démarrer **maintenant** (s'arrête au prochain reboot).
> - **`enable`** = démarrer **automatiquement au boot** (mais pas tout de suite).
> Pour qu'un service tourne **et** survive au redémarrage : `enable --now` (les deux).

```bash
sudo systemctl enable nginx          # au démarrage du système (crée un symlink dans *.target.wants/)
sudo systemctl enable --now nginx    # au boot ET tout de suite (le réflexe dans 99% des cas)
sudo systemctl disable nginx         # ne plus démarrer au boot (start manuel toujours possible)
sudo systemctl disable --now nginx   # désactiver ET arrêter
systemctl is-enabled nginx           # est-il activé au boot ?
```

Les deux états sont **indépendants** : `active + disabled` = tourne maintenant mais disparaîtra au reboot (le pire cas du déploiement) ; `inactive + enabled` = arrêté mais repartira au boot.

### `mask` : interdire totalement un service

```bash
sudo systemctl mask bluetooth       # lien vers /dev/null → indémarrable, même manuellement
sudo systemctl unmask bluetooth     # débloquer
```

> `disable` empêche l'autostart mais laisse le `start` manuel possible ; **`mask`** interdit tout démarrage (manuel ou par dépendance). Utile pour bloquer durablement les services indésirables (Bluetooth, Avahi, CUPS…).

> [!warning] Les pièges de l'activation
> - **`enable --runtime`** crée le lien dans `/run/` (mémoire) : état `enabled-runtime`, qui ressemble à `enabled` mais **ne survit pas au reboot**.
> - Sur Debian/Ubuntu, la sortie d'`enable` parle de synchronisation SysV : ne pas se fier au message, **`is-enabled` est la seule vérité** (et `enable` est idempotent — pas de « Created symlink » à la 2e exécution).
> - `is-enabled` prouve l'**intention**, pas le résultat : un service `enabled` peut échouer au boot (config cassée, dépendance masquée). Seule vérification définitive : un **vrai reboot** + `is-active` + `systemctl --failed`.
> - Après avoir modifié `WantedBy=` : `sudo systemctl reenable <svc>` (supprime et recrée les liens). `systemctl preset <svc>` remet l'état recommandé par la distribution.

## Explorer les services

```bash
systemctl list-units --type=service                          # units CHARGÉES en mémoire
systemctl list-units --type=service --state=running          # celles qui tournent vraiment
systemctl list-unit-files --type=service                     # fichiers INSTALLÉS sur le disque
systemctl list-unit-files --type=service --state=enabled     # ce qui démarrera au prochain boot (AUDIT)
systemctl --failed                                           # services en ÉCHEC (debug !)
systemctl list-dependencies multi-user.target --type=service # services accrochés à une target
```

> `systemctl --failed` est un excellent réflexe de diagnostic : « qu'est-ce qui n'a pas démarré ? ».

> [!warning] `list-units` ≠ `list-unit-files`
> `list-units` montre ce qui est **chargé en mémoire** (~14 sur un serveur minimal), `list-unit-files` ce qui **existe sur le disque** (~119). Un service installé mais jamais lancé est invisible dans `list-units`. Pour auditer un serveur (« que remontera-t-il au reboot ? ») : `list-unit-files --state=enabled`.

## Les units (fichiers de définition)

Un service est décrit par un fichier **unit** (`.service`). systemd gère plusieurs types d'units :

| Type | Rôle |
|---|---|
| `.service` | un service/daemon |
| `.timer` | une tâche **planifiée** (alternative à cron → sous-thème G) |
| `.socket` | activation par socket réseau (à la demande) |
| `.mount` | un point de [[L'arborescence des fichiers (FHS)|montage]] |
| `.target` | un groupe d'units (≈ « niveau » du système) |
| `.path` | surveillance d'un fichier/dossier |
| `.device` | périphérique du noyau |
| `.slice` | limites CPU/mémoire (cgroup) |

### Les targets (remplaçants des runlevels)

| Target | Ancien runlevel | État |
|---|---|---|
| `rescue.target` | 1 | maintenance, mono-utilisateur |
| `multi-user.target` | 3 | serveur opérationnel, réseau actif |
| `graphical.target` | 5 | idem + bureau graphique |
| `reboot.target` | 6 | redémarrage |

```bash
systemctl get-default            # target atteinte au boot (serveur : multi-user.target)
```

> La quasi-totalité des services déclarent `WantedBy=multi-user.target` — même si le système boote en `graphical.target`, ils démarrent car celle-ci requiert `multi-user.target`.

### Dépendances vs ordre de démarrage

> [!warning] `After=` n'exige rien, `Requires=` n'ordonne rien
> Piège classique produisant des **pannes intermittentes** : `After=` fixe seulement l'**ordre** (sans exiger l'autre unit) ; `Requires=` **exige** l'autre unit (sans fixer l'ordre → lancement en parallèle possible) ; `Wants=` est la version souple (essaie, sans échouer). Pour une dépendance vitale, déclarer **les deux** :

```ini
[Unit]
Description=API de facturation
Requires=postgresql.service     # exige la base
After=postgresql.service        # ET démarre après elle
```

```bash
systemctl list-dependencies mon-app    # valider le graphe construit
```

### Où vivent les fichiers units (et les drop-ins)

| Répertoire | Écrit par | Priorité |
|---|---|---|
| `/etc/systemd/system/` | l'admin | 1re (gagne) |
| `/run/systemd/system/` | générateurs (volatil) | 2e |
| `/usr/lib/systemd/system/` | les paquets (écrasé aux màj) | 3e |

> [!warning] Ne JAMAIS modifier `/usr/lib/systemd/system/`
> Les mises à jour de paquets écrasent ces fichiers. Pour surcharger une unit fournie par un paquet : un **drop-in** dans `<unit>.service.d/` — ou plus simple, `sudo systemctl edit <unit>` qui le crée pour toi (`--full --force` pour créer une unit complète).

```bash
sudo systemctl edit mon-app          # crée un drop-in de surcharge
systemctl cat mon-app                # fichier FINAL (original + drop-ins fusionnés)
systemctl show mon-app -p FragmentPath   # quel fichier est réellement utilisé
```

### Un fichier `.service` complet

```ini
# /etc/systemd/system/mon-app.service
[Unit]
Description=Mon application
After=network-online.target postgresql.service
Wants=network-online.target
Requires=postgresql.service

[Service]
Type=exec                       # attend le succès de l'exec() — voir piège ci-dessous
User=appuser                    # compte NON-root (moindre privilège)
Group=appgroup
WorkingDirectory=/opt/app
ExecStart=/usr/bin/python3 /opt/app/main.py
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure              # redémarrer si ça plante
RestartSec=5s
NoNewPrivileges=true            # interdit l'élévation de privilèges
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target      # démarrage au boot normal
```

```bash
sudo systemctl daemon-reload         # après avoir créé/modifié un fichier unit
sudo systemctl enable --now mon-app
sleep 3 && systemctl is-active mon-app   # vérifier QUELQUES SECONDES après
```

> [!warning] `daemon-reload` après toute modif d'unit
> systemd garde un **graphe compilé en mémoire** : modifier un fichier sur disque n'a aucun effet tant que **`systemctl daemon-reload`** n'est pas lancé (il relancerait l'ancienne version !). À ne pas confondre avec `systemctl reload nginx` qui recharge la config **du service**, pas les units.

> [!warning] Sans section `[Install]`, `enable` ne fait rien
> Une unit sans `[Install]` est **static** : `systemctl enable` retourne 0… et ne crée aucun lien. Ajouter `WantedBy=multi-user.target` (ou vérifier qu'elle est tirée par dépendance). `RequiredBy=` est la variante stricte, `Also=` active d'autres units en même temps (ex. socket associé).

### Choisir le bon `Type=`

| Type | Comportement | Usage |
|---|---|---|
| `simple` | « démarré » dès le fork, **avant** l'exec() | ⚠️ à éviter |
| `exec` | attend le succès de l'exec() | ✅ bon défaut (systemd ≥ 240) |
| `forking` | daemon traditionnel qui se fork (PIDFile) | Apache ancien |
| `oneshot` | s'exécute une fois puis se termine | scripts, maintenance |
| `notify` | le service signale lui-même qu'il est prêt (sd_notify) | Docker, apps compatibles |

> [!warning] `Type=simple` ment
> Avec `simple`, `systemctl start` retourne **0** et `is-active` peut dire « active » alors que le binaire n'existe même pas (le service est déjà mort). Avec **`Type=exec`**, le démarrage **échoue** franchement si l'exec() rate. Ne jamais se fier au code retour d'un `start` en `Type=simple` : vérifier l'état quelques secondes après.

### Politique de redémarrage automatique

```ini
Restart=on-failure          # si code ≠ 0, signal ou timeout (always = sauf stop explicite)
RestartSec=5s               # délai entre tentatives
StartLimitBurst=5           # max 5 tentatives...
StartLimitIntervalSec=60s   # ...dans cette fenêtre, puis systemd abandonne
```

### Diagnostiquer un échec

```bash
systemctl status mon-app          # 1. vue rapide + dernières lignes du journal
journalctl -xeu mon-app           # 2. journal complet (-x explications, -e fin, -u unit)
# 3. repérer le code d'échec, corriger, puis :
sudo systemctl daemon-reload && sudo systemctl restart mon-app
```

| Code | Signification | Cause probable |
|---|---|---|
| `203/EXEC` | exec a échoué | chemin `ExecStart=` invalide ou non exécutable |
| `217/USER` | utilisateur introuvable | le `User=` n'existe pas |
| `200/CHDIR` | changement de répertoire raté | `WorkingDirectory=` absent |
| `226/NAMESPACE` | sandbox impossible | directive de durcissement trop stricte |
| `1/FAILURE` | erreur applicative | lancer le binaire à la main pour voir |

### Durcir et limiter un service

```ini
[Service]
User=appuser
NoNewPrivileges=true         # pas d'élévation (suid)
PrivateTmp=true              # /tmp isolé
ProtectSystem=strict         # système en lecture seule
ReadWritePaths=/var/lib/app  # exceptions explicites
ProtectHome=true
MemoryMax=512M               # limites de ressources (cgroup)
CPUQuota=50%
TasksMax=100
```

```bash
systemd-analyze security mon-app     # note d'exposition 0-10 (plus bas = mieux)
sudo systemctl set-property mon-app MemoryMax=256M   # limite à chaud, sans éditer le fichier
```

> [!tip] Ajouter les directives de sandboxing UNE par UNE
> Une directive trop stricte empêche le démarrage (`226/NAMESPACE`). Ajouter, tester, recommencer — la dernière ajoutée est la coupable.

### Timers : le cron de systemd

Un couple `backup.service` (`Type=oneshot`, `ExecStart=/opt/scripts/backup.sh`) + `backup.timer` :

```ini
# /etc/systemd/system/backup.timer
[Timer]
OnCalendar=*-*-* 03:00:00    # quotidien à 3h (aussi : daily, hourly, Mon *-*-* 08:00, *:0/15)
Persistent=true              # rattrape l'exécution si la machine était éteinte
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl enable --now backup.timer && systemctl list-timers
```

### Analyser le boot

```bash
systemd-analyze                  # temps de boot total
systemd-analyze blame            # services les plus lents
systemd-analyze critical-chain   # chaîne de dépendances critique
```

## Pourquoi systemd plutôt qu'un script lancé à la main

| Besoin | systemd fournit |
|---|---|
| Démarrer au boot | `enable` |
| Redémarrer si ça plante | `Restart=on-failure` |
| Gérer les dépendances | `After=`, `Wants=` |
| Tourner sous un compte dédié | `User=` |
| Centraliser les logs | → [[Les journaux (journald & journalctl)|journald]] |

> systemd, c'est « l'orchestrateur des services d'**une machine** » — un parallèle conceptuel avec ce que [[Introduction à Kubernetes|Kubernetes]] fait pour un **cluster** (état désiré, redémarrage auto).

## Points clés

- **systemd** = gestionnaire de services (**PID 1**) : démarrage **parallèle** par graphe de dépendances, supervision via **cgroups**, relance auto.
- **`systemctl`** : `status` / `start` / `stop` / `restart` / `reload` ; `is-active` / `is-enabled` / `is-failed` pour les scripts.
- **`enable`** (au boot) ≠ **`start`** (maintenant) → `enable --now` ; **`mask`** interdit tout démarrage ; `is-enabled` = seule vérité (pas les messages).
- **`list-units`** (chargé en mémoire) ≠ **`list-unit-files`** (sur disque) ; audit = `list-unit-files --state=enabled`.
- Dépendance vitale = **`Requires=` ET `After=`** (l'un exige, l'autre ordonne) ; jamais modifier `/usr/lib/systemd/` → **drop-ins** (`systemctl edit`, `systemctl cat`).
- **`daemon-reload`** obligatoire après toute modif d'unit (graphe compilé en mémoire) ; sans `[Install]`, `enable` ne fait rien (unit *static*).
- **`Type=exec` > `Type=simple`** (qui « réussit » même si le binaire n'existe pas) ; échecs décodés via `journalctl -xeu` (203/EXEC, 217/USER…).
- Durcissement (`NoNewPrivileges`, `ProtectSystem=strict`…) une directive à la fois + `systemd-analyze security` ; limites via `MemoryMax=`, `CPUQuota=`.
- **Timers** (`OnCalendar=`, `Persistent=true`) remplacent cron ; `systemd-analyze blame` pour le boot.

## Liens

- [[Les processus (ps, top, signaux)]] · [[Les journaux (journald & journalctl)]] · [[logrotate (rotation des journaux)]] · [[L'arborescence des fichiers (FHS)]]
- [[Gérer les paquets (apt & dnf)]] · [[Introduction à Kubernetes]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [systemd](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/systemd/) · [services (systemctl)](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/systemd/services/) · [activer au démarrage](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/services/activer-service-demarrage/)
