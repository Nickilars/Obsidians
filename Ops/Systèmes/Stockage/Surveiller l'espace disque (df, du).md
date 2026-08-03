---
created: 24.06.2026 | 13:30
tags:
  - linux
  - stockage
  - df
  - du
---
# Surveiller l'espace disque (df, du)

Un **disque plein** est une cause de panne extrêmement fréquente (un service ne peut plus écrire, [[Les journaux (journald & journalctl)|logs]] bloqués, base corrompue). Deux outils complémentaires : **`df`** (vue d'ensemble) et **`du`** (qui consomme).

## `df` — l'espace par système de fichiers

```bash
df -h                    # espace utilisé/libre par point de montage (-h = lisible)
df -h /var               # pour un chemin précis
df -i                    # INODES (voir plus bas)
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        99G   80G   14G  86% /
/dev/data-vg...  50G   12G   36G  25% /var/www
```

> `df -h` répond à « **quelle partition** est pleine, et à combien % ». La colonne `Use%` proche de 100 % = alerte. Chaque ligne = un [[Disques, partitions & montage|montage]].

## `du` — qui consomme l'espace

`df` dit *qu'*une partition est pleine ; **`du`** dit *quoi* la remplit.

```bash
du -sh /var/*            # taille de chaque dossier de /var (-s résumé, -h lisible)
du -sh * | sort -rh | head -10   # top 10 des plus gros (combiné à un [[Pipes, redirections & filtres|pipe]])
du -ah . | sort -rh | head       # fichiers ET dossiers, les plus gros
```

> [!tip] La séquence anti « disque plein »
> 1. `df -h` → **quelle** partition sature.
> 2. `cd` dedans, puis `du -sh * | sort -rh | head` → **quel dossier** est le coupable.
> 3. Descendre récursivement jusqu'au fichier/dossier fautif (souvent des [[Les journaux (journald & journalctl)|logs]] dans `/var/log`, un cache, ou un dump oublié).
> `ncdu` (à installer) fait ça interactivement, en naviguant.

## df vs du (et pourquoi ils diffèrent parfois)

| | `df` | `du` |
|---|---|---|
| Mesure | espace **du système de fichiers** | taille **des fichiers** d'un dossier |
| Répond à | « quelle partition est pleine ? » | « qu'est-ce qui prend de la place ? » |

> [!warning] « df dit plein mais du ne trouve rien »
> Cas classique : un **fichier supprimé mais encore ouvert** par un processus garde son espace **réservé** (invisible pour `du`). `df` le voit, pas `du`. Solution : **redémarrer le service** qui tient le fichier (souvent un log supprimé sous un service actif) → l'espace est libéré. `lsof | grep deleted` repère le coupable.

## Les inodes (l'autre façon d'être « plein »)

Un système de fichiers a un nombre **limité d'inodes** (un par fichier). On peut tomber à court d'inodes — donc « disque plein » — **alors qu'il reste de l'espace**, à cause d'une **myriade de petits fichiers**.

```bash
df -i                    # taux d'utilisation des inodes
```

> Si `df -h` montre de la place libre mais que tu obtiens « No space left on device », vérifie **`df -i`** : ce sont peut-être les **inodes** qui sont épuisés (typique d'un dossier avec des millions de petits fichiers).

## Prévenir plutôt que guérir

- **logrotate** archive/compresse les [[Les journaux (journald & journalctl)|logs]] (évite que `/var/log` déborde).
- Nettoyer les caches : `apt clean`, images Docker (`docker system prune`).
- **Surveiller** : une [[🛠️ Ops (MOC)|alerte]] à 80 % d'usage disque (sujet observabilité).
- [[LVM (volumes logiques)|LVM]] : agrandir le volume si le besoin est réel.

## Points clés

- Disque plein = panne fréquente → surveiller.
- **`df -h`** : quelle partition est pleine (et à quel %) ; **`du -sh * \| sort -rh`** : quel dossier la remplit.
- Séquence : `df` (où) → `du` (quoi) → descendre jusqu'au coupable (souvent `/var/log`).
- « df plein, du vide » = **fichier supprimé encore ouvert** → redémarrer le service.
- **Inodes** (`df -i`) : on peut être « plein » sans espace épuisé (trop de petits fichiers).

## Liens

- [[Disques, partitions & montage]] · [[LVM (volumes logiques)]] · [[Les journaux (journald & journalctl)]]
- [[Pipes, redirections & filtres]] · [[🐧 Systèmes Linux (MOC)]]
