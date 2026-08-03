---
created: 03.08.2026 | 09:41
tags:
  - linux
  - reseau
  - netplan
  - networkmanager
---

# Configurer le réseau (Netplan, NetworkManager)

Deux outils dominent la configuration réseau persistante : **Netplan** (Ubuntu, YAML déclaratif) et **NetworkManager** (RHEL/AlmaLinux/Fedora, profils via `nmcli`). Cette note prolonge [[Le réseau sous Linux (ip, ss, résolution DNS)]] : on passe de l'inspection à la configuration durable, celle qui survit au reboot.

## Qui gère quoi ?

| Distribution | Outil par défaut |
|---|---|
| Ubuntu Server | **Netplan** (rend vers systemd-networkd) |
| Ubuntu Desktop | Netplan (rend vers NetworkManager) |
| RHEL 9+, Rocky, AlmaLinux, Fedora | **NetworkManager** (`nmcli`) — les scripts `ifcfg` historiques ont disparu |
| Debian classique | `/etc/network/interfaces` (ifupdown) |

> [!warning] Volatile vs persistant
> Une adresse posée avec `ip addr add` **disparaît au reboot**. Seule une configuration Netplan ou un profil NetworkManager avec `autoconnect yes` est persistant. Cette distinction est explicitement testée à l'examen RHCSA.

---

## Netplan (Ubuntu)

### Principe

Netplan (apparu avec Ubuntu 17.10) ne configure rien lui-même : il lit les YAML de `/etc/netplan/` et **génère** la configuration du backend (« renderer ») — `networkd` pour les serveurs, `NetworkManager` pour les postes (Wi-Fi, VPN). C'est aussi le format cible de cloud-init.

```bash
systemctl is-active systemd-networkd NetworkManager   # quel backend tourne ?
```

Les fichiers sont fusionnés **par ordre alphabétique** : en cas de conflit, le dernier gagne (`50-cloud-init.yaml` prime sur `01-mine.yaml`). D'où la convention de nommer ses fichiers `99-*.yaml`.

```bash
sudo netplan get   # voir la configuration réellement fusionnée
```

### Commandes

| Commande | Rôle |
|---|---|
| `netplan generate` | Valide la syntaxe, génère dans `/run/` (test hors-ligne) |
| `netplan try [--timeout 60]` | Applique **avec retour arrière auto** (120 s par défaut) |
| `netplan apply` | Applique définitivement, **sans filet** |
| `netplan get` | Config fusionnée |
| `netplan status` | État réel des interfaces |
| `netplan --debug apply` | Application verbeuse pour déboguer |

> [!warning] Ne jamais lancer `netplan generate` juste avant `netplan try`
> `generate` réécrit `/run/systemd/network/`, que `try` utilise pour son retour arrière : le filet de sécurité est annulé. À distance, `netplan try` est le **seul** geste sûr ; `apply` se réserve à la console locale.

### IP statique (exemple canonique)

```yaml
# /etc/netplan/99-static.yaml
network:
  version: 2            # seule version en usage
  renderer: networkd    # ou NetworkManager
  ethernets:
    enp3s0:
      dhcp4: false
      addresses:
        - 192.168.1.100/24      # notation CIDR obligatoire
      routes:
        - to: default           # remplace gateway4 (déprécié depuis 0.103)
          via: 192.168.1.1
      nameservers:
        addresses: [9.9.9.9, 149.112.112.112]
```

> [!warning] `gateway4:` / `gateway6:` sont dépréciés
> Depuis Netplan 0.103 (2021), utilisez un bloc `routes:` avec `to: default`. La syntaxe est identique en IPv4/IPv6 — Netplan déduit la famille de l'adresse `via`.

### Autres configurations types

```yaml
# DHCP minimal
ethernets:
  enp3s0:
    dhcp4: true

# Route statique supplémentaire (avec métrique)
routes:
  - to: default
    via: 192.168.1.1
  - to: 10.20.0.0/16
    via: 192.168.1.254
    metric: 100

# VLAN 802.1Q
vlans:
  vlan30:
    id: 30
    link: enp3s0
    addresses: [192.168.30.10/24]

# Wi-Fi (renderer: NetworkManager requis)
wifis:
  wlan0:
    access-points:
      "MonSSID":
        password: "motdepassewifi"
    dhcp4: true
```

Les bridges et bonds sont traités dans [[Bond & bridge (agrégation de liens)]].

Vérifications associées : `ip -br addr show enp3s0`, `ip route show`, `ip -d link show vlan30`, `nmcli device wifi list`, `resolvectl status`.

### Procédure sûre

```bash
sudo vim /etc/netplan/99-static.yaml
sudo chmod 600 /etc/netplan/99-static.yaml    # permissions obligatoires
sudo chown root:root /etc/netplan/99-static.yaml
sudo netplan try --timeout 60                  # Entrée pour confirmer
ip -br addr show && ip route show default      # vérifier
sudo reboot                                    # la persistance se prouve au reboot
```

> [!tip] Permissions 600 obligatoires
> Les YAML de `/etc/netplan/` contiennent mots de passe Wi-Fi et plan d'adressage : Netplan refuse les fichiers trop ouverts (« Permissions too open »). Et une config qui « saute » au reboot vient presque toujours d'un conflit avec `50-cloud-init.yaml` — vérifier `netplan get`.

### Dépannage Netplan

| Symptôme | Cause | Correction |
|---|---|---|
| `netplan generate` échoue | Tabulations dans le YAML | Remplacer par des espaces |
| Config appliquée mais IP inchangée | Un fichier alphabétiquement supérieur redéfinit l'interface | `netplan get`, renommer en `99-` |
| Interface ignorée | Renderer déclaré ≠ service actif | Aligner `renderer` sur `systemctl is-active` |
| Ping local OK, Internet KO | Route par défaut absente | Corriger le bloc `routes:` |
| SSH perdu | `apply` utilisé au lieu de `try` | Console de secours, puis `try` systématique |

Logs : `journalctl -u systemd-networkd` (ou `-u NetworkManager`).

---

## NetworkManager (RHEL / AlmaLinux / Fedora)

### Principe

Un démon central pilote l'état réseau via D-Bus et applique des **profils de connexion** persistants. Distinction clé : le *device* (`enp1s0`, le matériel) n'est pas la *connection* (`enp1s0-static`, le profil). Trois familles de commandes : `nmcli device` (matériel), `nmcli connection` (profils), `nmcli general` (état global).

```bash
nmcli device status              # état des cartes
nmcli connection show --active   # profils actifs
```

### Créer des connexions

```bash
# DHCP
sudo nmcli connection add type ethernet ifname enp1s0 \
  con-name enp1s0-dhcp autoconnect yes
sudo nmcli connection up enp1s0-dhcp

# IP statique (ip4/gw4 = raccourcis qui posent ipv4.method manual)
sudo nmcli connection add type ethernet ifname enp1s0 \
  con-name enp1s0-static ip4 192.168.1.50/24 gw4 192.168.1.1
sudo nmcli connection modify enp1s0-static ipv4.dns "192.168.1.10 192.168.1.11"
sudo nmcli connection up enp1s0-static

# Wi-Fi
nmcli device wifi list
sudo nmcli device wifi connect "SSID" password "motdepasse"
```

Paramètres à connaître : `ipv4.method auto` (DHCP) / `manual` (statique), `autoconnect yes/no` (activation au boot), `controller` (rattachement à un bond/bridge — remplace `master`, déprécié), DNS multiples dans **une seule chaîne** entre guillemets séparée par des espaces.

### Modifier = modify + up

```bash
sudo nmcli connection modify enp1s0-static ipv4.addresses 192.168.1.51/24
sudo nmcli connection up enp1s0-static     # OBLIGATOIRE
```

> [!warning] `modify` ne s'applique pas tout seul
> Après un `nmcli connection modify`, le profil affiche la nouvelle valeur mais `ip addr` montre toujours l'ancienne tant que la connexion n'a pas été **réactivée** avec `nmcli connection up`.

### Stockage et permissions

Les profils vivent dans `/etc/NetworkManager/system-connections/` au format keyfile (INI : sections `[connection]`, `[ipv4]`, `[ipv6]`).

> [!warning] Keyfiles en 0600 sinon ignorés
> Un fichier `.nmconnection` lisible par d'autres (`0644`) est **silencieusement ignoré** (« File permissions (100644) are insecure ») : la connexion disparaît au reboot. Ces fichiers contiennent mots de passe Wi-Fi et secrets VPN en clair — jamais dans un dépôt Git. Après édition manuelle : `sudo nmcli connection reload`.

### Check-list de persistance

1. `connection.autoconnect: yes` dans le profil ;
2. fichier `.nmconnection` présent dans `system-connections/` ;
3. permissions `0600` ;
4. test réel : `sudo reboot` puis `nmcli connection show --active`.

### Dépannage NetworkManager

| Symptôme | Cause | Correction |
|---|---|---|
| Interface `unmanaged` | Un autre gestionnaire la revendique | Choisir un seul gestionnaire |
| Profil OK mais `ip addr` ancien | Modif non réactivée | `nmcli connection up <nom>` |
| Config perdue au reboot | `autoconnect no` ou adresse posée en `ip addr add` | Passer par un profil persistant |
| Ping OK, DNS KO | `ipv4.dns` absent du profil | Ajouter puis réactiver |
| Rien ne sort | Passerelle manquante | `ip route` + `ipv4.gateway` |

Diagnostic : `journalctl -u NetworkManager -b`, `nmcli general status`, `resolvectl status`.

> [!warning] Ne jamais désactiver le gestionnaire actif à distance
> Sans accès console, couper NetworkManager en SSH = connectivité perdue définitivement. Notez aussi que ConnMan et Wicd sont des gestionnaires **concurrents**, pas des clients : les faire tourner ensemble crée des conflits D-Bus.

## Points clés

- **Netplan = Ubuntu uniquement** ; il génère la config d'un backend (networkd/NetworkManager), il ne configure rien lui-même.
- **`netplan try` est le seul geste sûr à distance** ; `apply` = console locale ; jamais de `generate` avant `try`.
- **Fusion alphabétique des YAML** : le dernier fichier gagne — nommer les siens `99-*`.
- **`gateway4` est déprécié** : bloc `routes: [{to: default, via: …}]`.
- **NetworkManager sépare device et connection** ; `nmcli connection modify` exige un `connection up` pour s'appliquer.
- **Permissions 600 partout** : Netplan les exige, NetworkManager ignore silencieusement les keyfiles trop ouverts.
- **La persistance se prouve par un reboot** — pas par `ip addr` juste après application.

## Liens

- [[Le réseau sous Linux (ip, ss, résolution DNS)]]
- [[Bond & bridge (agrégation de liens)]]
- [[Choisir sa distribution serveur (Debian, Ubuntu, AlmaLinux)]]
- [[Inspecter sa configuration (ip, ss)]]
- [[systemd & les services]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Netplan](https://blog.stephane-robert.info/docs/admin-serveurs/linux/reseau/netplan/), [NetworkManager](https://blog.stephane-robert.info/docs/admin-serveurs/linux/reseau/networkmanager/)
