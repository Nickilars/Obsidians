---
created: 25.06.2026 | 10:30
tags:
  - homelab
  - vpn
  - acces-distant
  - securite
---
# Accès distant sécurisé (VPN, tunnels)

## Le besoin (et le danger)

Tu veux accéder à ton [[Qu'est-ce qu'un homelab|homelab]] depuis l'extérieur (travail, déplacement). La **mauvaise** façon : ouvrir des ports sur la box et exposer les services directement à Internet.

> [!danger] N'expose pas tes services directement sur Internet
> Ouvrir un [[Adressage privé & NAT|port forwarding]] vers un service maison, c'est l'exposer aux **scans et attaques permanents** d'Internet ([[Capture & scan (tcpdump, Wireshark, nmap)|nmap]] balaie le monde en continu). Une faille non corrigée = intrusion. La bonne approche : **ne rien exposer directement**, et passer par un **tunnel chiffré** (VPN/tunnel).

## Option 1 : le VPN (le standard)

Un [[Sécuriser un réseau (segmentation & bonnes pratiques)|VPN]] crée un **tunnel chiffré** vers ton réseau : une fois connecté, c'est **comme si tu étais chez toi** (tu accèdes à tes services par leurs IP/noms internes), sans rien exposer publiquement.

| Solution | Profil |
|---|---|
| **WireGuard** | VPN moderne, **simple et rapide** (le défaut aujourd'hui) |
| **Tailscale / Netbird** | VPN « mesh » basé sur WireGuard, **ultra simple** (pas de config réseau/port) ⭐ |
| **OpenVPN** | historique, robuste, plus lourd à configurer |

> [!tip] Tailscale : l'accès distant sans prise de tête
> **Tailscale** (ou Netbird, open source) crée un réseau privé **mesh** entre tes appareils via WireGuard, **sans ouvrir de port** ni configurer la box (il traverse le NAT tout seul). Tu installes l'agent sur ton homelab et ton portable → ils se voient directement, chiffré. C'est devenu l'option préférée des homelabbers pour sa simplicité.

## Option 2 : le tunnel inversé (exposer UN service publiquement)

Si tu veux qu'un service soit accessible **publiquement** (ex. partager un lien) **sans** ouvrir de port, un **tunnel inversé** : ton homelab établit une connexion **sortante** vers un service qui relaie le trafic.

| Solution | Idée |
|---|---|
| **Cloudflare Tunnel** | un agent local se connecte à Cloudflare → expose `app.mondomaine.fr` sans ouvrir de port |
| **ngrok** | tunnel rapide (dev/démo) |

> Avantage : aucun port ouvert sur ta box (la connexion part **de** chez toi), et le relais filtre/protège. Idéal pour exposer **un** service précis au public.

## Si tu exposes vraiment un port (en dernier recours)

Si tu dois faire du [[Adressage privé & NAT|port forwarding]], **minimise le risque** :
- exposer **uniquement** le [[Reverse proxy & load balancer|reverse proxy]] (443), pas chaque service ;
- **[[HTTP & HTTPS (le web)|HTTPS]]** obligatoire + [[Le contrôle d'accès (IAM)|authentification forte (MFA)]] devant ;
- [[Durcir un système Linux|durcir]] + [[Pare-feu (firewall & UFW)|pare-feu]] + [[Durcir un système Linux|fail2ban]] + mises à jour ;
- idéalement une couche d'auth (Authentik/Authelia) devant les services.

## Comment choisir

```
Accès perso depuis l'extérieur (toi)        → VPN (Tailscale/WireGuard) — le plus sûr
Exposer UN service au public sans port      → tunnel inversé (Cloudflare Tunnel)
Exposer publiquement (vraiment nécessaire)  → reverse proxy + HTTPS + MFA + durcissement
```

> [!tip] La règle d'or de l'accès distant homelab
> **VPN par défaut.** On n'expose à Internet que ce qui **doit** l'être, via un tunnel, avec authentification et durcissement. La plupart des homelabs n'ont **besoin d'aucun port ouvert** grâce au VPN.

## Points clés

- **Ne jamais exposer** ses services directement (port forwarding) → scans/attaques permanents.
- **VPN** (tunnel chiffré) = standard : accéder « comme si on était chez soi », rien d'exposé. **WireGuard**, ou **Tailscale** (mesh, sans config/port — le plus simple).
- **Tunnel inversé** (Cloudflare Tunnel) pour exposer **un** service public **sans** ouvrir de port.
- Si exposition réelle : **uniquement le reverse proxy** + HTTPS + **MFA** + durcissement + fail2ban.
- Règle d'or : **VPN par défaut**, exposer le strict minimum.

## Liens

- [[Réseau du homelab (VLAN, DNS, reverse proxy)]] · [[Sécuriser un réseau (segmentation & bonnes pratiques)]] · [[Adressage privé & NAT]]
- [[Pare-feu (firewall & UFW)]] · [[Le contrôle d'accès (IAM)]] · [[Reverse proxy & load balancer]]
- [[🏠 HomeLab (MOC)]]
