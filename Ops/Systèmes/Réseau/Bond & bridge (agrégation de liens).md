---
created: 03.08.2026 | 10:15
tags:
  - linux
  - reseau
  - bonding
  - bridge
  - haute-disponibilite
---

# Bond & bridge (agrégation de liens)

Le **bond** fusionne plusieurs cartes réseau en une interface logique (redondance et/ou débit) ; le **bridge** est un commutateur logiciel qui relie interfaces, VM et conteneurs sur un même segment. Les deux se combinent — le bond assure la tolérance de panne matérielle, le bridge porte le trafic des VM — et se configurent via [[Configurer le réseau (Netplan, NetworkManager)]].

## Deux mécanismes complémentaires

| Mécanisme | Rôle | Niveau |
|---|---|---|
| **Bond** | Agréger N interfaces physiques en une seule (failover, débit) | Liens physiques |
| **Bridge** | Switch logiciel connectant interfaces, VM, conteneurs | Segment L2 (cf. [[La commutation (switch, niveau 2)]]) |

Hiérarchie typique d'un hôte de virtualisation :

```
eth0   → administration (HORS du bond, accès de secours)
ens19  → esclave (SLAVE) du bond
ens20  → esclave (SLAVE) du bond
bond0  → MASTER, agrège ens19/ens20
br0    → bridge posé sur bond0, porte l'adresse IP
```

Les esclaves partagent l'adresse MAC du bond : l'extérieur ne voit qu'une seule interface.

## Modes de bonding

| Mode | Fonctionnement | Cas d'usage | Config switch |
|---|---|---|---|
| **active-backup** (mode 1) | Un lien actif, l'autre en secours | Redondance simple | Aucune |
| **802.3ad** (mode 4, LACP) | Liens additionnés, négociation LACP | Débit + redondance | **Obligatoire** (port-channel) |
| **balance-rr** (mode 0) | Distribution paquet par paquet | Débit maximal | Risque de déséquencement TCP |

> [!warning] 802.3ad sans LACP côté switch = liens inutilisables
> Sans configuration LACP sur le commutateur, les ports obtiennent des agrégateurs différents et le bond ne passe aucun trafic. En cas de doute (ou de switch non administrable), rester en `active-backup`.

## Configuration Netplan (Ubuntu/Debian)

```yaml
# /etc/netplan/60-bond.yaml  (chmod 600 !)
network:
  version: 2
  ethernets:
    ens19:
      dhcp4: false
    ens20:
      dhcp4: false
  bonds:
    bond0:
      interfaces: [ens19, ens20]
      parameters:
        mode: active-backup
        primary: ens19               # lien préféré (reprend la main au retour)
        mii-monitor-interval: 100    # surveillance de l'état toutes les 100 ms
  bridges:
    br0:
      interfaces: [bond0]
      addresses: [10.10.0.1/24]      # l'IP va sur br0, PAS sur le bond ni les esclaves
```

Application : `sudo netplan apply` (ou mieux, `netplan try` — cf. [[Configurer le réseau (Netplan, NetworkManager)]]).

> [!info] L'IP se pose au sommet de la pile
> Dans un empilement esclaves → bond → bridge, seule l'interface la plus haute (`br0`) porte l'adresse. Poser une IP sur un esclave ou sur le bond bridgé casse le montage. Même règle pour un bridge simple : IP sur `br0`, pas sur `enp3s0`.

## Configuration nmcli (RHEL/AlmaLinux)

```bash
# Créer le bond et y attacher les deux cartes
sudo nmcli connection add type bond ifname bond0 \
  bond.options "mode=active-backup,miimon=100"
sudo nmcli connection add type ethernet ifname ens19 master bond0
sudo nmcli connection add type ethernet ifname ens20 master bond0

# Créer le bridge et y rattacher le bond
sudo nmcli connection add type bridge ifname br0
sudo nmcli connection modify bond0 master br0 slave-type bridge
```

Variante bond seul en LACP via Netplan : `mode: 802.3ad` + `lacp-rate: fast`.

## Vérifier et tester le basculement

```bash
ip -br link show                 # vue compacte des interfaces (MASTER/SLAVE)
cat /proc/net/bonding/bond0      # mode, lien actif, MII Status de chaque esclave
```

Test de bascule (à faire **avant** la mise en production) :

```bash
sudo ip link set ens19 down      # couper le lien actif
cat /proc/net/bonding/bond0      # le secours devient actif, bond0 reste UP
sudo ip link set ens19 up        # le lien "primary" reprend la main
```

> [!tip] Un bond non testé = redondance douteuse
> Simulez la panne (câble, port switch, `ip link set down`) et vérifiez que le service ne s'interrompt pas. Surveillez ensuite `/proc/net/bonding/bond0` régulièrement : un esclave silencieusement down signifie que la redondance n'existe plus.

## Pièges et dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Bond reste DOWN | Aucun esclave up, ou LACP attendu mais absent | `/proc/net/bonding`, tester en `active-backup` |
| Perte SSH pendant la config | L'interface d'admin a été mise dans le bond | Console de secours, sortir cette interface |
| Pas de basculement à la coupure | `mii-monitor-interval` absent | Ajouter `mii-monitor-interval: 100` |
| 802.3ad ne passe rien | LACP non configuré côté switch | Port-channel, ou repli `active-backup` |
| Bridge bloqué ~30 s au boot | Convergence STP | Patienter ou `stp: no` sur le bridge |

> [!warning] Jamais l'interface d'administration dans le bond
> Ne mettez jamais l'interface qui porte SSH dans le bond avant d'avoir validé le montage. Gardez une interface d'administration **séparée** pour la récupération d'urgence, et protégez le YAML (`chmod 600 /etc/netplan/60-bond.yaml`).

## Cas d'usage

- Redondance matérielle pour serveurs critiques (panne de câble, de carte ou de port switch).
- Hôtes de virtualisation : bond + bridge pour les VM (cf. [[Hyperviseurs (type 1 vs type 2)]]).
- Agrégation de bande passante en LACP quand le switch le permet.

## Points clés

- **Bond = agrégation de liens** (failover/débit), **bridge = switch logiciel** (VM/conteneurs) ; ils s'empilent.
- **3 modes à connaître** : active-backup (simple, sans config switch), 802.3ad/LACP (débit + redondance, switch obligatoire), balance-rr (débit max, déséquencement).
- **`primary` + `mii-monitor-interval: 100`** : lien préféré et détection de panne — sans miimon, pas de basculement.
- **L'IP se pose sur l'interface la plus haute** (br0), jamais sur les esclaves.
- **`cat /proc/net/bonding/bond0`** : l'état de vérité du bond.
- **Tester la bascule avant la prod** et garder une interface d'admin hors du bond.

## Liens

- [[Configurer le réseau (Netplan, NetworkManager)]]
- [[Le réseau sous Linux (ip, ss, résolution DNS)]]
- [[La commutation (switch, niveau 2)]]
- [[Le réseau Docker]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Bond et bridge](https://blog.stephane-robert.info/docs/admin-serveurs/linux/reseau/bond-bridge/)
