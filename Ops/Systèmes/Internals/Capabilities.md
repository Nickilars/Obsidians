---
created: 03.08.2026 | 10:08
tags:
  - linux
  - internals
  - capabilities
  - securite
---

# Capabilities

Les **capabilities** Linux découpent les privilèges du compte `root` en une quarantaine de permissions granulaires et indépendantes. Au lieu du « tout ou rien », un processus reçoit exactement les droits dont il a besoin : un serveur web peut obtenir `CAP_NET_BIND_SERVICE` (écouter sur le port 80) sans jamais pouvoir lire `/etc/shadow`. C'est la troisième brique des [[Comment fonctionnent les conteneurs|conteneurs]], aux côtés des [[Namespaces]] et des [[Cgroups]] : elle décide *ce qu'un processus a le droit de faire*.

## Les cinq ensembles

Chaque processus porte cinq masques de capabilities.

| Ensemble | Nom | Rôle |
|---|---|---|
| **CapPrm** | Permitted | plafond activable — ce que le processus *peut* utiliser |
| **CapEff** | Effective | actif maintenant — ce que le noyau vérifie réellement |
| **CapInh** | Inheritable | transmis à travers `execve()` avec le fichier exécuté |
| **CapBnd** | Bounding set | plafond absolu, irréversible — le maximum jamais accessible |
| **CapAmb** | Ambient | persiste après exécution d'un binaire non privilégié |

## Quelques capabilities courantes

| Capability | Fonction | Usage typique |
|---|---|---|
| `CAP_NET_BIND_SERVICE` | ports < 1024 | serveurs web (80/443) |
| `CAP_NET_RAW` | paquets bruts | `ping`, `mtr`, `tcpdump` |
| `CAP_CHOWN` | changer le propriétaire d'un fichier | administration FS |
| `CAP_SYS_TIME` | modifier l'horloge | démons NTP |
| `CAP_SYS_PTRACE` | attacher un débogueur | `strace`, `gdb` — **sensible** |
| `CAP_DAC_OVERRIDE` | ignorer les permissions de fichiers | **dangereuse** : lecture illimitée |
| `CAP_SYS_ADMIN` | montages, namespaces… | **à éviter** : fourre-tout |
| `CAP_BPF` | charger des programmes eBPF | voir [[Sécurité eBPF (surface d'attaque, rootkits, durcissement)]] |

## Commandes essentielles

```bash
# Lire les capabilities attachées à un fichier (attributs étendus)
getcap /usr/local/bin/mon-service
getcap -r /usr/bin /usr/sbin 2>/dev/null      # audit récursif

# Interroger un processus vivant
getpcaps 1
getpcaps "$(systemctl show -p MainPID --value nginx)"
# 1: =ep   -> toutes les capabilities en Effective et Permitted

# Poser / retirer une capability sur un fichier
sudo setcap cap_net_bind_service=+ep /usr/local/bin/mon-service
sudo setcap -r /usr/local/bin/mon-service     # supprimer

# Décoder un masque hexadécimal
capsh --decode=0x0000000000002000
# 0x0000000000002000=cap_net_raw

# Lire les cinq masques d'un processus dans /proc
grep -E '^Cap' /proc/1/status
```

Le suffixe de `setcap` : `+` ajoute, `p` = permitted, `e` = effective.

## Cas d'usage : Nginx sur le port 80 sans root

L'objectif est de faire écouter Nginx sur le port 80 avec un compte de service non privilégié, en lui accordant la seule capability nécessaire via systemd.

```bash
# 1. Compte de service dédié
sudo useradd --system --no-create-home --shell /usr/sbin/nologin nginx-svc
```

```ini
# 2. sudo systemctl edit nginx.service
[Service]
Type=simple
PIDFile=
User=nginx-svc
Group=nginx-svc
RuntimeDirectory=nginx
RuntimeDirectoryMode=0750
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
ExecStartPre=
ExecStart=
ExecStart=/usr/sbin/nginx -g 'daemon off; master_process on;'
ExecReload=
ExecReload=/bin/kill -s HUP $MAINPID
```

```nginx
# 3. /etc/nginx/nginx.conf
pid /run/nginx/nginx.pid;
# commenter :  user www-data;
```

```bash
# 4. Permissions
sudo chown -R nginx-svc:nginx-svc /var/log/nginx /var/lib/nginx
sudo chown -R root:root /etc/nginx
sudo chmod -R go-w /etc/nginx
sudo chown root:nginx-svc /etc/ssl/private/mon-site.key   # clé TLS
sudo chmod 0640 /etc/ssl/private/mon-site.key

# 5. Vérifier
sudo systemctl daemon-reload && sudo systemctl start nginx
ss -tulpn | grep ':80'
getpcaps "$(systemctl show -p MainPID --value nginx)"     # cap_net_bind_service=ep uniquement
```

> [!info] Détails critiques de l'unité
> - Les lignes `ExecStart=` et `ExecReload=` **vides** réinitialisent la liste avant d'ajouter la nouvelle valeur (sinon : `Service has more than one ExecStart=`).
> - `Type=simple` remplace `forking` car `daemon off;` empêche Nginx de forker.
> - `AmbientCapabilities=` est **rejouée à chaque démarrage** : elle survit aux mises à jour de paquet.

## Pièges majeurs

> [!warning] Ne jamais poser une capability sur un interpréteur
> ```bash
> # À PROSCRIRE :
> sudo setcap cap_net_bind_service=+ep /usr/bin/python3
> ```
> Tout script Python de n'importe quel utilisateur hériterait alors la capability, permettant l'usurpation de services. Solutions : `AmbientCapabilities=` dans systemd (préféré), ou copier un binaire dédié (`/usr/local/lib/mon-app/bin/python3`).

> [!warning] Les file capabilities disparaissent à la mise à jour
> Les attributs étendus vivent dans l'inode. Un `apt upgrade` remplace le fichier par un nouvel inode sans l'attribut : la panne survient des semaines plus tard, sans avertissement. Préférez `AmbientCapabilities=` dans systemd.

> [!warning] Ne pas sur-durcir les permissions du binaire
> `sudo chmod 750 /usr/sbin/nginx` rend le binaire inexécutable pour le compte de service (ni propriétaire, ni membre du groupe root).

## Lien avec les conteneurs

Les capabilities sont le fondement du modèle de sécurité des conteneurs. Docker et Podman accordent par défaut une liste réduite (une quinzaine de capabilities), retirent les dangereuses (`CAP_SYS_ADMIN`), et permettent d'affiner avec `--cap-add` et `--cap-drop`.

## Contexte historique

- Introduites dans le noyau **2.2** (1999), inspirées du brouillon **POSIX 1003.1e** (jamais standardisé) → **aucune portabilité** vers d'autres Unix.
- **Bounding set** par processus : noyau 2.6.25.
- **Ambient set** : noyau 4.3 (2015).

## Réflexes d'audit et dépannage

```bash
getcap -r / 2>/dev/null            # tous les binaires privilégiés du système
getpcaps $$                        # les capabilities du shell courant
capsh --decode=0x000001ff          # traduire un masque en noms lisibles
```

| Symptôme | Cause | Solution |
|---|---|---|
| `Permission denied` sur bind port 80 | capability manquante | `getpcaps <PID>`; préférer `AmbientCapabilities=` |
| `getcap` vide après `setcap` | FS sans attributs étendus | vérifier avec `findmnt` |
| `Service has more than one ExecStart=` | surcharge sans réinitialisation | ajouter un `ExecStart=` vide avant |
| Service bloqué en `activating` | `Type=forking` + `daemon off;` | passer à `Type=simple` |
| Capability disparue après `apt upgrade` | attribut perdu avec l'inode | basculer sur `AmbientCapabilities=` |

## Points clés

- **Les capabilities découpent `root` en ~41 privilèges indépendants** : on n'accorde que le strict nécessaire.
- **Cinq ensembles** : Permitted, Effective, Inheritable, Bounding (plafond irréversible) et Ambient (survit à `execve`).
- **`getcap`/`setcap` sur les fichiers, `getpcaps` sur les processus, `capsh --decode` pour les masques hexa.**
- **`AmbientCapabilities=` dans systemd est la bonne méthode en production** : rejouée à chaque démarrage, insensible aux mises à jour de paquet.
- **Ne jamais poser de capability sur un interpréteur** (`python3`, shell) ni sur-durcir les permissions du binaire.
- **Les file capabilities sont fragiles** : elles disparaissent quand `apt upgrade` remplace l'inode.
- **Docker/Podman s'appuient dessus** : liste réduite par défaut, ajustable avec `--cap-add`/`--cap-drop`.
- **Aucune portabilité** : implémentation propre à Linux, issue d'un POSIX jamais standardisé.

## Liens

- [[Namespaces]] — ce qu'on voit
- [[Cgroups]] — ce qu'on consomme (les capabilities = ce qu'on peut faire)
- [[Comment fonctionnent les conteneurs]]
- [[Qu'est-ce qu'un conteneur]]
- [[Les processus (ps, top, signaux)]]
- [[Sécurité eBPF (surface d'attaque, rootkits, durcissement)]] — `CAP_BPF` en pratique
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Comprendre les capabilities Linux — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/internals/capabilities/)
