---
created: 24.06.2026 | 14:30
tags:
  - linux
  - depannage
  - troubleshooting
  - methode
---
# Méthode de dépannage

> Note de **synthèse** : une démarche systématique pour résoudre un problème, qui mobilise tous les réflexes de la section. Le but : **arrêter de bricoler au hasard** et diagnostiquer méthodiquement.

## Le principe : observer avant d'agir

L'erreur de débutant = **changer des choses au hasard** en espérant que ça marche (et souvent aggraver). La démarche pro : **comprendre** d'abord (lire les [[Les journaux (journald & journalctl)|logs]], reproduire), **agir** ensuite, **un changement à la fois**.

## La démarche en 6 étapes

```
1. DÉFINIR   quel est le symptôme exact ? que devrait-il se passer ?
2. REPRODUIRE  peut-on déclencher le problème à volonté ?
3. ISOLER    quelle couche / quel composant ? (réduire le périmètre)
4. CONSULTER les LOGS  → la cause est presque toujours là
5. CORRIGER  un seul changement à la fois, puis retester
6. VÉRIFIER  le symptôme a disparu ? noter ce qui a marché
```

> [!tip] Un changement à la fois
> Si tu modifies cinq choses puis « ça remarche », tu ne sais **pas** ce qui a corrigé — ni comment éviter la récidive. Change **une** variable, teste, recommence. C'est lent en apparence, rapide en réalité.

### Bien définir le symptôme (étape 1)

« Le serveur est lent » ne se diagnostique pas. « Depuis 14h, les pages mettent 15 s au lieu de 2, tous les utilisateurs sont touchés, aucun déploiement aujourd'hui » — ça, oui. Questions à poser : **depuis quand** exactement ? permanent ou **intermittent** ? **qui** est affecté ? **qu'est-ce qui a changé** récemment ? message d'erreur **mot pour mot** ?

### Formuler et tester des hypothèses (étapes 4-5)

Classer les hypothèses **du plus probable au moins probable**, en se basant sur les données collectées (pas l'intuition) et sur ce qui a **changé récemment**. Pour chaque test, noter : hypothèse → commande exacte → résultat attendu → résultat observé → confirmée/infirmée. Si toutes les hypothèses tombent : retourner collecter (logs, contexte : `last -10`, `find /etc -mtime -1 -type f`). Avant de corriger : préparer le **rollback** (copier les fichiers avant modif) et prévenir les personnes concernées.

## Les 4 familles de symptômes

Presque tout incident entre dans l'une de ces familles — chacune a ses commandes de premier contact :

| Famille | Manifestation | Commandes | Interprétation |
|---|---|---|---|
| **CPU** | tout est lent | `htop`, `uptime`, `ps aux --sort=-%cpu \| head -5` | load > nb de cœurs = surcharge ; **%iowait élevé = disque**, pas CPU |
| **Mémoire** | dégradation progressive, processus tués | `free -h`, `ps aux --sort=-%mem \| head -5`, `journalctl -k \| grep -i oom` | lire **available**, pas free/used (le cache est normal) |
| **Disque** | « No space left on device » | `df -h`, `df -i`, `du -sh /* \| sort -rh \| head`, `lsof \| grep deleted` | fichiers supprimés mais encore ouverts = espace non libéré |
| **Réseau** | injoignable, DNS KO | `ip addr`, `ip route`, `ping -c 4 8.8.8.8` puis `ping google.com`, `ss -tlnp`, `dig` | ping IP OK + ping nom KO = **DNS** ; port absent de `ss` = service n'écoute pas |

> [!info] Ping bloqué ≠ réseau mort
> Beaucoup de réseaux d'entreprise filtrent l'ICMP sortant. Si `ping` échoue, tester plutôt `curl -sS -m 5 https://deb.debian.org` avant de conclure.

## Isoler : raisonner par couches

Comme le [[Le trajet d'un paquet (synthèse)|diagnostic réseau par couches]], on remonte du bas vers le haut :

| Couche | Question | Outil |
|---|---|---|
| **Matériel / ressources** | disque plein ? RAM saturée ? | [[Surveiller un système (ressources & santé)|`df -h`, `free -h`, `top`]] |
| **Service** | le service tourne-t-il ? | [[systemd & les services|`systemctl status`]] |
| **Logs** | quelle erreur exacte ? | [[Les journaux (journald & journalctl)|`journalctl -u svc -e`]] |
| **Config** | la config est-elle valide ? | relire `/etc/...`, tester (`nginx -t`) |
| **Réseau** | le port écoute ? joignable ? | [[Inspecter sa configuration (ip, ss)|`ss -tulnp`]], [[Tester la connectivité (ping, traceroute)|`ping`]] |
| **Permissions** | les droits/propriétaire sont bons ? | [[Les permissions (chmod, chown)|`ls -l`]] |

## La checklist des 2 minutes (premiers gestes, ordre strict)

Quatre vérifications dans un ordre **invariable** — même si on croit connaître la cause. Le but : **éliminer** des hypothèses, pas en confirmer une. Si tout passe, le problème est dans la config applicative ou un composant distant.

| # | Vérifier | Commandes |
|---|---|---|
| 1 | **Service** actif ? services en échec ? | `systemctl status svc` · `systemctl --failed` |
| 2 | **Logs** : erreur du service ? du système ? | `journalctl -u svc -n 30` · `journalctl -p err -b` |
| 3 | **Réseau** : connectivité ? port en écoute ? | `ping -c 4 8.8.8.8` · `ss -tlnp \| grep :80` |
| 4 | **Ressources** : disque ? mémoire ? | `df -h` · `free -h` |

> [!tip] Lire les logs de bas en haut
> La dernière ligne dit « Failed to start… » ; la **cause** est 2-3 lignes **plus haut**. 30 lignes (`-n 30`) suffisent presque toujours. Pour voir l'erreur en direct : `journalctl -u svc -f` dans un terminal, `systemctl restart svc` dans un autre.

> [!warning] Deux lectures piégeuses
> - `ss -tlnp` : une écoute sur **`127.0.0.1`** explique « local OK, distant KO » — ça se corrige dans la **config du service**, pas le pare-feu (détail : [[Dépanner un service (ne démarre pas, ne répond pas)]]).
> - Un **Main PID qui change** à chaque `systemctl status` = boucle de redémarrage (config cassée), pas un service arrêté.

## Le réflexe « un service ne démarre pas »

Le scénario le plus courant, étape par étape (détaillé dans [[Dépanner un service (ne démarre pas, ne répond pas)]]) :

```bash
systemctl status mon-service          # 1. état + extrait d'erreur
journalctl -xeu mon-service           # 2. le message d'erreur COMPLET (-x = contexte)
# 3. lire l'erreur → config ? permissions ? port déjà pris ? dépendance ?
ss -tulnp | grep :8080                # port déjà occupé ?
nginx -t                              # config valide ? (selon le service)
sudo systemctl restart mon-service    # 4. corriger PUIS relancer
```

## Les suspects habituels

| Symptôme | Cause fréquente | Vérifier |
|---|---|---|
| Service ne démarre pas | config invalide, port occupé, permission | `journalctl -u`, `ss`, `ls -l` |
| « No space left » | [[Surveiller l'espace disque (df, du)|disque ou inodes pleins]] | `df -h`, `df -i` |
| « Permission denied » | [[Les permissions (chmod, chown)|droits/propriétaire]] | `ls -l`, `id`, [[sudo & élévation de privilèges|sudo]] |
| Lent / qui rame | CPU, RAM, **iowait** disque | `top`, `free -h`, `iostat` |
| Pas de réseau | IP, passerelle, DNS, [[Pare-feu (firewall & UFW)|pare-feu]] | `ip a`, `ping`, `dig` |
| « command not found » | PATH, paquet non installé | `which`, [[Gérer les paquets (apt & dnf)|apt install]] |
| Plus d'accès SSH | config sshd, pare-feu, clés/permissions | [[Retrouver l'accès SSH]] |
| Écritures impossibles / boot bloqué | fs en lecture seule, fstab cassé | [[Dépannages critiques (fs en lecture seule, boot bloqué)]] |

## Commandes de diagnostic transverses

```bash
dmesg | tail              # messages récents du NOYAU (matériel, OOM killer…)
journalctl -p err -b      # toutes les erreurs depuis le boot
systemctl --failed        # services en échec
last / lastb              # connexions réussies / échouées
```

> **OOM killer** : si la RAM est saturée, le noyau **tue** un processus pour survivre — visible dans `dmesg`/journal. Symptôme « mon service s'arrête tout seul » → vérifier la mémoire.

> [!warning] Purger les logs efface les preuves
> `journalctl --vacuum-time=3d` supprime **définitivement** les journaux de plus de 3 jours — y compris la trace de l'incident en cours. Toujours **lire avant de purger**.

## Anti-patterns à éviter

Les dix erreurs classiques du dépannage :

1. **Redémarrer sans comprendre** (le symptôme disparaît, la cause reste — et parfois des données avec).
2. Lancer des commandes **au hasard**.
3. **Ignorer les logs** — la réponse y est presque toujours.
4. Modifier la prod **sans sauvegarde/rollback**.
5. S'acharner **seul plus de 30 min** sans progrès → demander de l'aide.
6. Ne rien **documenter**.
7. **Supposer** sans vérifier.
8. Plusieurs changements **simultanés**.
9. Ignorer les **avertissements** (SMART, `Buffer I/O error`… souvent visibles des jours avant la panne).
10. Pas de **post-mortem**.

> [!tip] La première action est une lecture, pas une modification
> Tant qu'on n'a pas de cause identifiée, on **observe** (logs, métriques, contexte). Corriger au hasard crée souvent un **second** problème par-dessus le premier.

## Garder une trace

Noter ce qui a été testé et ce qui a corrigé (dans une note du vault !) : la prochaine occurrence se résout en minutes. C'est l'esprit du **post-mortem** (sans blâme) : comprendre la cause racine pour qu'elle ne revienne pas.

## Points clés

- **Observer avant d'agir** ; **un seul changement à la fois**, puis retester.
- Démarche : définir → reproduire → **isoler par couches** → lire les **logs** → **hypothèses classées** → tester → corriger → vérifier → documenter.
- **Checklist des 2 minutes** (ordre strict) : service → logs → réseau → ressources — pour **éliminer** des hypothèses.
- Réflexe service : **`systemctl status`** → **`journalctl -xeu …`** → corriger → restart ; logs lus **de bas en haut**.
- 4 familles de symptômes : **CPU** (load, iowait), **RAM** (available, OOM), **disque** (df, lsof deleted), **réseau** (ping IP puis nom).
- Suspects fréquents : disque/inodes pleins, permissions, port occupé, config invalide, RAM (OOM), écoute sur `127.0.0.1`.
- Outils transverses : `dmesg`, `journalctl -p err -b`, `systemctl --failed`. **Documenter** la solution.
- Anti-patterns : redémarrer sans comprendre, modifier sans backup, purger les logs avant de les lire, s'acharner seul > 30 min.

## Liens

- [[Dépanner un service (ne démarre pas, ne répond pas)]] · [[Retrouver l'accès SSH]] · [[Dépannages critiques (fs en lecture seule, boot bloqué)]]
- [[Surveiller un système (ressources & santé)]] · [[Les journaux (journald & journalctl)]] · [[systemd & les services]]
- [[Le trajet d'un paquet (synthèse)]] · [[Surveiller l'espace disque (df, du)]] · [[Les permissions (chmod, chown)]] · [[Le shell & se connecter (SSH)]] · [[Disques, partitions & montage]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Méthode de diagnostic](https://blog.stephane-robert.info/docs/admin-serveurs/linux/depanner/methode-diagnostic/) · [Premiers gestes de dépannage](https://blog.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/reseau-services-logs/depannage-linux/)
