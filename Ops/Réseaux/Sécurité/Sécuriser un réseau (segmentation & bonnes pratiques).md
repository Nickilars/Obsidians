---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - securite
  - segmentation
  - bonnes-pratiques
---
# Sécuriser un réseau (segmentation & bonnes pratiques)

Vue d'ensemble de la sécurité réseau : les **menaces** récurrentes et les **parades**. C'est le pont vers le domaine `Security/` du vault.

## Les menaces réseau classiques (récapitulatif)

Plusieurs ont été vues au fil de la section ; on les regroupe ici :

| Menace | Principe | Couche |
|---|---|---|
| **ARP spoofing** | se faire passer pour une autre IP→MAC pour intercepter ([[IP, ARP & ICMP (couche réseau)|ARP]]) | 2 |
| **Rogue DHCP** | faux serveur [[DHCP (attribution d'adresses)|DHCP]] distribuant une mauvaise passerelle/DNS | 2-3 |
| **DNS spoofing** | falsifier une réponse [[DNS (résolution de noms)|DNS]] pour rediriger | 7 |
| **MITM** (*man-in-the-middle*) | s'intercaler dans une communication | toutes |
| **Sniffing** | capturer le trafic ([[Capture & scan (tcpdump, Wireshark, nmap)|tcpdump]]) si non chiffré | 1-2 |
| **DoS / DDoS** | saturer un service pour le rendre indisponible | 3-7 |
| **Scan / intrusion** | repérer ports/services vulnérables ([[Capture & scan (tcpdump, Wireshark, nmap)|nmap]]) | 3-4 |

## Les principes de défense

### 1. Réduire la surface exposée

Le principe le plus rentable (cohérent avec le [[Pare-feu (firewall & UFW)|default deny]]) : **n'exposer que le strict nécessaire**. Fermer les ports inutiles, ne pas exposer les services internes (base de données en `127.0.0.1`), désactiver les protocoles obsolètes (Telnet, FTP).

### 2. Segmenter le réseau

Cloisonner avec des [[La commutation (switch, niveau 2)|VLAN]]/sous-réseaux : si une zone est compromise, l'attaquant n'atteint pas le reste. Exemples : isoler l'IoT et les caméras, séparer DMZ (services publics) / réseau interne / postes.

```
[ DMZ : serveurs web exposés ] —firewall— [ Réseau interne ] —firewall— [ Bases de données ]
        (zone tampon)                          (postes)                    (zone la + protégée)
```

### 3. Chiffrer

Le chiffrement neutralise le **sniffing** et le **MITM** : [[HTTP & HTTPS (le web)|HTTPS/TLS]] partout, **VPN** pour les accès distants (tunnel chiffré), [[DNS (résolution de noms)|DNS over HTTPS/TLS]], SSH (jamais Telnet).

### 4. Authentifier & contrôler les accès

Mots de passe forts, **MFA**, principe du **moindre privilège**, journalisation des accès. Côté Wi-Fi : WPA3, réseau invité séparé.

### 5. Surveiller (défense en profondeur)

Empiler les protections : pare-feu **+** segmentation **+** chiffrement **+** détection. Outils de détection d'intrusion (**IDS/IPS**), analyse de logs et de trafic — c'est le cœur du **SOC** (cf. `Security/TryHackMe/Defensive Security`).

## Le VPN en bref

Un **VPN** (*Virtual Private Network*) crée un **tunnel chiffré** à travers un réseau non sûr (Internet) : on accède à un réseau distant comme si on y était, en sécurité. Usages : télétravail, relier deux sites, masquer son trafic local.

## Lien avec le reste du vault

- **Sécurité des conteneurs** : mêmes réflexes (moindre privilège, surface minimale) → [[Sécurité des conteneurs (menaces & principes)]].
- **Domaine Security** : ces attaques/défenses sont approfondies dans `Security/TryHackMe` (Network Security & Traffic Analysis, etc.).
- La future section **Sécuriser** du site viendra enrichir `Security/`.

## Points clés

- Menaces : **ARP/DHCP/DNS spoofing**, **MITM**, **sniffing**, **DoS**, **scan/intrusion**.
- Parades : **réduire la surface** (default deny), **segmenter** (VLAN/DMZ), **chiffrer** (TLS/VPN/SSH), **authentifier** (MFA, moindre privilège), **surveiller** (IDS/IPS, SOC).
- **Défense en profondeur** : empiler les couches de protection.
- **VPN** = tunnel chiffré vers un réseau distant.

## Liens

- [[Pare-feu (firewall & UFW)]] · [[IP, ARP & ICMP (couche réseau)]] · [[DHCP (attribution d'adresses)]] · [[DNS (résolution de noms)]]
- [[Sécurité des conteneurs (menaces & principes)]] · [[🌐 Réseaux (MOC)]]
