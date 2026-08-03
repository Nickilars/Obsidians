---
created: 03.08.2026 | 11:18
tags:
  - linux
  - securite
  - durcissement
  - ldap
  - sssd
---

# Authentification centralisée (LDAP & SSSD)

Plutôt que de créer des [[Utilisateurs & groupes]] locaux sur chaque serveur, on branche les machines sur un annuaire LDAP via **SSSD** (System Security Services Daemon) : un seul compte dans l'annuaire ouvre l'accès à tous les serveurs configurés, avec cache local pour le mode hors ligne. Complète la gestion locale décrite dans [[Administrer les comptes (politique de mots de passe, comptes de service)]].

## Architecture : NSS, PAM, SSSD

| Couche | Question | Rôle |
|---|---|---|
| **NSS** (Name Service Switch) | « Qui est cette personne ? » | Résolution d'identité (`getent`, `id`) |
| **PAM** (Pluggable Authentication Modules) | « A-t-elle le bon mot de passe ? » | Validation de l'authentification |
| **SSSD** | — | Démon qui interroge LDAP et maintient un cache local |

Flux d'identité : `getent/id` → nsswitch → SSSD → LDAP.
Flux d'authentification : `login/SSH` → PAM → `pam_sss` → SSSD → LDAP.

**Prérequis** : annuaire LDAP joignable avec des comptes POSIX (attributs `uidNumber`, `gidNumber`), base DN connue, accès en lecture, droits sudo sur le serveur.

## Installation

```bash
# Debian/Ubuntu
sudo apt install sssd sssd-ldap libnss-sss libpam-sss oddjob-mkhomedir

# RHEL/AlmaLinux (greffons NSS/PAM branchés via authselect)
sudo dnf install sssd sssd-ldap oddjob-mkhomedir
```

## Configuration `/etc/sssd/sssd.conf`

```ini
[sssd]
config_file_version = 2
services = nss, pam
domains = LAB

[domain/LAB]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://localhost
ldap_search_base = dc=lab,dc=lan
override_homedir = /home/%u
default_shell = /bin/bash
cache_credentials = true
enumerate = true
```

| Directive | Rôle |
|---|---|
| `id_provider` / `auth_provider` | Fournisseurs d'identité et d'authentification (ici LDAP) |
| `ldap_uri` | Adresse du serveur (`ldap://` ou `ldaps://`) |
| `ldap_search_base` | Branche de l'annuaire où chercher les comptes |
| `override_homedir` | Home imposé (`%u` = login) même si l'annuaire ne le fournit pas |
| `default_shell` | Shell de repli si `loginShell` absent de l'annuaire |
| `cache_credentials` | Autorise la connexion hors ligne (cache local) |
| `enumerate` | Permet de lister tous les utilisateurs/groupes |

> [!warning] Permissions obligatoires
> `sudo chmod 600 /etc/sssd/sssd.conf` — SSSD **refuse de démarrer** si le fichier est lisible par d'autres.

## Brancher NSS et PAM

```bash
# /etc/nsswitch.conf : ajouter sss (files d'abord pour les comptes locaux)
# passwd:  files systemd sss
# group:   files systemd sss
# shadow:  files systemd sss

# Debian/Ubuntu : activer pam_sss + création auto du home au 1er login
sudo pam-auth-update --enable mkhomedir --enable sss

# RHEL/AlmaLinux : une seule commande
sudo authselect select sssd with-mkhomedir --force

# Démarrer
sudo systemctl enable --now sssd
```

## Le piège n°1 : TLS

Symptôme dans les logs : `pam_sss(sshd:auth): received for user alice: 6 (Permission denied)` — ce **n'est pas** un mauvais mot de passe. SSSD refuse par défaut d'envoyer un mot de passe en clair sur une connexion LDAP non chiffrée.

```ini
# Production (recommandé) : LDAPS avec certificat de confiance
ldap_uri = ldaps://annuaire.example.fr

# Ou StartTLS
ldap_uri = ldap://annuaire.example.fr
ldap_id_use_start_tls = true

# Lab isolé UNIQUEMENT (le nom est un avertissement en soi)
ldap_auth_disable_tls_never_use_in_production = true
```

> [!warning] La directive de désactivation TLS envoie les mots de passe en clair — jamais en production. Sur SSSD 2.12+ (AlmaLinux 10) elle n'est plus reconnue : vérifier avec `sudo sssctl config-check`.

## Vérifier

```bash
# Résolution d'identité (ne touche pas au mot de passe)
getent passwd alice        # alice:*:5001:5000:Alice Martin:/home/alice:/bin/bash
id alice                   # uid=5001(alice) gid=5000(equipe) groups=5000(equipe)
getent group equipe

# Authentification bout en bout (NSS -> PAM -> SSSD -> LDAP)
ssh alice@localhost
sudo journalctl -u sshd | grep alice     # Accepted password for alice...
ls -ld /home/alice                       # créé automatiquement par pam_mkhomedir
```

Le `*` dans `getent passwd` remplace le hash : le mot de passe est stocké dans l'annuaire, pas localement. Aucune entrée ne doit exister dans `/etc/passwd`.

## Durcir pour la production

1. **Chiffrement obligatoire** : `ldaps://` ou StartTLS avec certificat de confiance.
2. **Compte de service dédié en lecture seule** pour le bind SSSD (jamais l'admin de l'annuaire) :

```ini
ldap_default_bind_dn = cn=sssd,dc=lab,dc=lan
ldap_default_authtok = motdepasse_du_compte_de_service
```

3. **Limiter l'accès par serveur** : un compte LDAP ne doit pas ouvrir automatiquement toutes les machines :

```ini
access_provider = ldap
ldap_access_filter = (&(cn=*)(memberOf=cn=serveur1,ou=groups,dc=lab,dc=lan))
```

4. **Intégrer sudo** : dans `/etc/sudoers.d/`, un groupe LDAP résolvable (`getent group equipe`) se délègue comme un groupe local — voir [[Déléguer & durcir sudo (sudoers)]] :

```
%equipe ALL=(ALL) ALL
```

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `getent passwd alice` ne renvoie rien | `sss` absent de `nsswitch.conf` | Ajouter `sss` à passwd/group/shadow |
| SSSD ne démarre pas | Permissions de `sssd.conf` | `chmod 600 /etc/sssd/sssd.conf` |
| `id` OK mais login échoue (code 6) | Pas de TLS pour l'authentification | LDAPS/StartTLS |
| Login OK mais « No such file or directory » | `pam_mkhomedir` non activé | `pam-auth-update --enable mkhomedir` / `authselect ... with-mkhomedir` |
| Shell `nologin` | Annuaire sans `loginShell` | `default_shell = /bin/bash` |
| Changements ignorés | Cache SSSD obsolète | `sudo sss_cache -E && sudo systemctl restart sssd` |

```bash
# Boîte à outils diagnostic
sudo sssctl config-check                                   # valider la conf
sudo sss_cache -E                                          # purger le cache
ldapsearch -x -H ldap://localhost -b dc=lab,dc=lan uid=alice   # tester LDAP en direct
sudo journalctl -u sssd -f                                 # suivre les logs
```

## Points clés

- **NSS résout l'identité, PAM valide l'authentification** : SSSD sert les deux via la source `sss`.
- **Un compte dans l'annuaire = accès à tous les serveurs configurés**, sans création locale.
- **`chmod 600 /etc/sssd/sssd.conf` est obligatoire**, sinon le démon refuse de démarrer.
- **TLS est le piège n°1** : SSSD refuse l'authentification en clair par défaut — LDAPS ou StartTLS en production.
- **`override_homedir` + `default_shell`** garantissent un environnement valide même si l'annuaire est incomplet.
- **`pam_mkhomedir` crée le home au premier login** — plus de création manuelle.
- **Bind via un compte de service en lecture seule** et filtre `ldap_access_filter` par serveur.
- **En cas de comportement étrange : purger le cache** (`sss_cache -E`) avant de chercher plus loin.

## Liens

- [[Administrer les comptes (politique de mots de passe, comptes de service)]]
- [[Utilisateurs & groupes]]
- [[Déléguer & durcir sudo (sudoers)]]
- [[ACL (permissions fines)]]
- [[Durcir SSH]]
- [[Les journaux (journald & journalctl)]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Authentifier Linux sur un annuaire LDAP avec SSSD](https://blog.stephane-robert.info/docs/admin-serveurs/linux/securiser/authentifier-ldap-sssd/)
