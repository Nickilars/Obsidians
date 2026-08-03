---
created: 23.06.2026 | 15:00
tags:
  - conteneurs
  - docker
  - installation
---
# Installer Docker

## Docker Engine vs Docker Desktop

Deux façons d'avoir Docker, à ne pas confondre :

| | Docker Engine | Docker Desktop |
|---|---|---|
| Quoi | le **moteur** seul (CLI + démon) | une **application** (moteur + interface graphique + extras) |
| OS | **Linux** (natif) | Windows, macOS, Linux |
| Sous le capot | tourne directement | lance une **VM Linux** (cf. [[Conteneurs vs machines virtuelles]]) |
| Usage typique | **serveurs** | postes de **développement** |

> Sur un **serveur Linux** : Docker Engine. Sur ton **poste Windows/macOS** : Docker Desktop (qui gère la VM Linux nécessaire).

## Installer sur Linux (Debian/Ubuntu)

La méthode recommandée : le dépôt officiel Docker (le paquet `docker.io` des distros est souvent ancien).

```bash
# script d'installation officiel (le plus simple)
curl -fsSL https://get.docker.com | sh

# vérifier
docker --version
sudo docker run hello-world      # conteneur de test
```

### Étape post-installation indispensable

Par défaut, Docker exige `sudo`. Pour l'utiliser sans, ajoute ton utilisateur au groupe `docker` :

```bash
sudo usermod -aG docker $USER
# puis se déconnecter/reconnecter (ou : newgrp docker)
docker run hello-world           # sans sudo maintenant
```

> [!warning] Le groupe `docker` = quasi-root
> Appartenir au groupe `docker` donne un contrôle équivalent à **root** sur la machine (on peut monter `/` dans un conteneur). À n'accorder qu'à des utilisateurs de confiance. Alternative plus sûre : le **mode rootless** (voir le sous-thème Sécurité), ou [[🐳 Conteneurisation (MOC)|Podman]] (rootless par défaut).

## Installer sur Windows / macOS

1. Télécharger **Docker Desktop** sur docker.com.
2. Sur **Windows** : activer **WSL2** (Docker Desktop l'utilise comme backend Linux).
3. Lancer Docker Desktop ; la CLI `docker` devient disponible dans le terminal.

```powershell
docker --version
docker run hello-world
```

## Vérifier que tout marche

```bash
docker info        # état du démon, ressources, version
docker version     # versions client ET serveur (démon)
docker run hello-world   # télécharge une image et lance un conteneur de test
```

> `hello-world` télécharge une petite [[Qu'est-ce qu'un conteneur|image]] depuis Docker Hub et l'exécute : si le message de bienvenue s'affiche, l'installation (téléchargement + exécution) fonctionne de bout en bout.

## L'architecture client / démon

Bon à savoir pour comprendre les erreurs :

```
docker (CLI client)  ──API──►  dockerd (démon, en arrière-plan)  ──►  containerd → runc
```

- Le **client** `docker` envoie tes commandes au **démon** `dockerd`.
- Le démon fait le vrai travail (images, conteneurs, réseaux) via [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|containerd/runc]].
- Erreur fréquente *« Cannot connect to the Docker daemon »* = le démon n'est **pas démarré** (`sudo systemctl start docker`) ou droits manquants (groupe `docker`).

## Points clés

- **Docker Engine** (serveurs Linux) vs **Docker Desktop** (postes, avec VM Linux).
- Linux : `curl -fsSL https://get.docker.com | sh`, puis **ajouter au groupe `docker`** (= quasi-root, prudence).
- Windows : Docker Desktop **+ WSL2**.
- Vérifier avec `docker run hello-world`, `docker info`, `docker version`.
- Architecture **client `docker` → démon `dockerd`** ; « cannot connect to daemon » = démon arrêté / droits.

## Liens

- [[Lancer & gérer des conteneurs (CLI)]] · [[L'écosystème des conteneurs (OCI, moteurs, runtimes)]]
- [[🐳 Conteneurisation (MOC)]]
