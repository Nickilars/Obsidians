---
created: 03.08.2026 | 10:05
tags:
  - linux
  - processus
  - ulimit
  - limites
---
# Limites de ressources & origine des processus (ulimit, witr)

Deux questions complémentaires sur les [[Les processus (ps, top, signaux)|processus]] : **combien de ressources ont-ils le droit de consommer** (ulimit, limits.conf, directives [[systemd & les services|systemd]]) et **d'où viennent-ils** (`witr`, qui reconstruit la généalogie d'un processus jusqu'à systemd).

## Limites de ressources : soft vs hard

Chaque ressource a deux plafonds :

| Type | Rôle |
|---|---|
| **soft** (souple) | valeur **réellement appliquée**, modifiable par l'utilisateur (jusqu'au hard) |
| **hard** (stricte) | plafond absolu, infranchissable sans root |

Ressources limitables principales : `nofile` (fichiers ouverts), `nproc` (processus par utilisateur), `memlock` (mémoire verrouillable), `fsize` (taille de fichier), `cpu` (temps CPU), `msgqueue` (files de messages).

## Lire les limites

```bash
ulimit -a               # toutes les limites de la SESSION courante
ulimit -Sn              # soft nofile (souvent 1024)
ulimit -Hn              # hard nofile (souvent 524288)
ulimit -Su ; ulimit -Hu # processus (soft / hard)

prlimit --pid 1234 --all        # limites d'un AUTRE processus
prlimit --nofile=256 -- mon_prog  # lancer un programme sous limite imposée

cat /proc/1234/limits             # SOURCE DE VÉRITÉ (ce que le noyau applique)
grep 'Max open files' /proc/1234/limits
```

> [!tip] Source de vérité
> `ulimit` ne parle que du shell courant. Pour savoir ce qui s'applique **vraiment** à un processus donné : `/proc/<pid>/limits` (ou `prlimit --pid`). C'est toujours par là que commence le diagnostic.

## Limites persistantes par utilisateur : `limits.conf`

Le module PAM **`pam_limits`** lit `/etc/security/limits.conf` (ou `/etc/security/limits.d/*.conf`) **au login uniquement** (SSH, `login`, `su -`, `runuser -l`, `sudo`).

Format : `<domaine> <type> <item> <valeur>` — domaine = utilisateur, `@groupe` ou `*` :

```bash
# /etc/security/limits.d/90-appuser.conf
appuser      soft  nofile  2048
appuser      hard  nofile  4096
appuser      hard  nproc   100      # anti fork bomb
@developers  soft  nofile  4096
*            hard  nofile  65536
```

Vérifier (nécessite une **nouvelle session de login**) :

```bash
runuser -l appuser -c 'ulimit -Sn; ulimit -Hn; ulimit -Su'
```

> [!warning] Les deux pièges classiques
> 1. **La limite ne change pas** → la session était ouverte avant la modification : `limits.conf` n'est lu qu'au **login**, il faut se reconnecter.
> 2. **Un service systemd ignore totalement `limits.conf`** : il ne passe pas par la pile PAM. C'est l'erreur la plus fréquente en production → utiliser les directives `Limit*=` de l'unité.

## Limites d'un service systemd

Directives dans la section `[Service]` : `LimitNOFILE=`, `LimitNPROC=`, `LimitMEMLOCK=`, `LimitCPU=`, `LimitAS=`, `LimitRSS=`…

```bash
sudo systemctl edit mon-service   # crée un override.conf (mieux que d'éditer l'unité)
```

```ini
[Service]
LimitNOFILE=65536       # ex. serveur web : connexions simultanées
LimitNPROC=512
```

Appliquer et vérifier configuré **vs** appliqué :

```bash
sudo systemctl daemon-reload && sudo systemctl restart mon-service
systemctl show -p LimitNOFILE -p LimitNOFILESoft mon-service
pid=$(systemctl show -p MainPID --value mon-service)
grep 'Max open files' /proc/$pid/limits
```

Exemples typiques : base de données → `LimitNOFILE=100000`, `LimitMEMLOCK=unlimited` (buffer pool) ; nginx → `LimitNOFILE=65536`.

### Arbre de décision « la limite ne s'applique pas »

1. C'est un **service** ? → chercher `Limit*=` dans l'unité (pas limits.conf).
2. Session ouverte **avant** la modif de limits.conf ? → se reconnecter.
3. Vérifier `/proc/<pid>/limits` : valeur inattendue → chercher un override ailleurs ; valeur correcte → le problème est côté application.

## `witr` : pourquoi ce processus existe-t-il ?

`ps`/`top`/`lsof`/`ss` montrent l'**état** ; **witr** (*Why Is This Running*) montre la **lignée** : qui a lancé quoi, via quel service ou conteneur, en remontant jusqu'à systemd (PID 1). Binaire Go statique, dispo via script d'install, `.deb`/`.rpm`, `brew`, `apt` (Ubuntu 26.04+)…

```bash
witr auditd             # par nom (propose les candidats si plusieurs)
witr nginx --exact      # correspondance exacte (pas de fuzzy)
witr --pid 1096         # par PID
witr --port 8080        # QUI écoute sur ce port et d'où il vient
witr --file /var/lib/dpkg/lock   # qui tient ce fichier ouvert (verrous !)
witr --container redis  # origine d'un processus conteneurisé
witr                    # sans argument : TUI interactif d'exploration
```

La sortie donne : processus/PID, utilisateur, **service systemd associé** (+ chemin de l'unit file), commande complète, ancienneté, la chaîne « Why It Exists » (ex. `systemd → auditd`), et des **avertissements** de sécurité (exécution en root, répertoire de travail suspect comme `/`).

> [!tip] Cas d'usage : « port already in use »
> Au lieu d'enchaîner `ss -tlnp`, `lsof -i`, `systemctl status` et de tuer un PID à l'aveugle : `witr --port 8080` dit en une commande quel processus occupe le port, s'il vient d'un service systemd, de Docker ou d'un shell, et toute sa généalogie.

| Question | Outil classique | witr |
|---|---|---|
| Quel PID / quelle commande ? | `ps`, `top` | oui |
| Qui écoute sur le port ? | `ss -tlnp`, `lsof -i` | `witr --port` |
| **Pourquoi il existe ?** | corrélation manuelle | **chaîne d'ancêtres directe** |
| Quel service systemd le gère ? | `systemctl status` | affiché directement |

## Points clés

- **Deux plafonds** par ressource : **soft** (appliqué) et **hard** (absolu, root only).
- Lire : `ulimit` (session), **`prlimit --pid`** / **`/proc/<pid>/limits`** (source de vérité).
- Persistance **utilisateur** : `/etc/security/limits.d/` via PAM — appliqué **au login seulement** (se reconnecter !).
- Persistance **service** : directives **`LimitNOFILE=` etc. dans l'unité systemd** — les services ignorent limits.conf.
- Cas d'usage : anti fork bomb (`hard nproc`), serveurs web/BDD (`nofile` élevé, `memlock unlimited`).
- **`witr`** trace la **généalogie** d'un processus (nom, PID, port, fichier, conteneur) jusqu'à systemd, avec warnings de sécurité.

## Liens

- [[Les processus (ps, top, signaux)]] · [[systemd & les services]] · [[Jobs & arrière-plan (&, nohup, disown)]]
- [[Performances & charge système (load average)]] · [[Méthode de dépannage]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [witr](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/processus/witr/) · [Limites de ressources](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/processus/limites-ressources/)
