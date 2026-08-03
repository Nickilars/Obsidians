---
created: 23.06.2026 | 15:30
tags:
  - conteneurs
  - securite
  - menaces
---
# Sécurité des conteneurs (menaces & principes)

## Pourquoi c'est spécifique

Rappel clé de [[Conteneurs vs machines virtuelles|conteneurs vs VM]] : les conteneurs **partagent le noyau** de l'hôte. L'isolation est plus **légère** qu'une VM → une faille peut avoir des conséquences plus larges. La sécurité des conteneurs combine donc : sécurité de l'**image**, de l'**exécution**, et de la **chaîne d'approvisionnement**.

## Les surfaces d'attaque

| Surface | Risque |
|---|---|
| **Image** | dépendances vulnérables, secrets en dur, image de base compromise |
| **Build** | Dockerfile non sûr (root, `ADD` d'URL, secrets dans une couche) |
| **Registre** | image malveillante tirée, absence de scan/signature |
| **Exécution (runtime)** | conteneur privilégié, évasion vers l'hôte, trop de capabilities |
| **Hôte / noyau** | une faille noyau touche **tous** les conteneurs |
| **Réseau** | conteneurs trop exposés, communications non filtrées |

## Les grands principes

### 1. Moindre privilège

C'est le principe central. Donner à chaque conteneur **le minimum** : pas de root, pas de privilèges superflus, pas d'accès qu'il n'utilise pas.

> [!danger] Jamais `--privileged` (sauf raison impérative)
> `docker run --privileged` donne au conteneur un **accès quasi total à l'hôte** (devices, noyau) → une évasion devient triviale. À proscrire en prod. De même, éviter de monter le socket Docker (`/var/run/docker.sock`) dans un conteneur = donner les clés de la maison.

### 2. Réduire la surface

Moins il y a dans l'image, moins il y a à attaquer : [[Bonnes pratiques & images multi-stage|image minimale]] (slim/distroless), pas d'outils inutiles, un seul service par conteneur.

### 3. Ne jamais faire confiance aveuglément

- **Vérifier la provenance** des images (registres de confiance, signature).
- **Scanner** les vulnérabilités → [[Scanner les images (Trivy) & supply chain]].
- Traiter une image tierce comme une **dépendance** (à auditer).

### 4. Défense en profondeur

Empiler les protections : non-root + capabilities réduites + filesystem en lecture seule + réseau filtré + scan + (en prod) conteneurs **dans des VM**.

## Les secrets : l'erreur n°1

> [!danger] Jamais de secrets dans une image ou un `ENV`
> Un secret (`mot de passe`, clé API) mis dans le [[Écrire un Dockerfile|Dockerfile]] ou via `ENV` reste **dans une couche de l'image** — visible par quiconque la tire (`docker history`). Les secrets s'injectent **au runtime** (variables d'env au lancement, fichiers montés, gestionnaire de secrets, [[ConfigMaps & Secrets|Secrets Kubernetes]]), jamais à la construction.

## Le modèle « 4C » (vue d'ensemble)

La sécurité se pense en couches concentriques :

```
Code  →  Container  →  Cluster  →  Cloud/Infra
(ton app) (l'image)   (Kubernetes) (l'hôte/cloud)
```

Chaque couche a ses contrôles ; une faille à un niveau doit être contenue par les autres.

## Points clés

- Noyau **partagé** → isolation plus légère qu'une VM → sécurité critique.
- Surfaces : image, build, registre, runtime, hôte, réseau.
- Principes : **moindre privilège** (jamais `--privileged`), **surface minimale**, **ne pas faire confiance** (scan/provenance), **défense en profondeur**.
- **Jamais de secrets dans l'image** → les injecter au **runtime**.
- Penser en couches **4C** : Code → Container → Cluster → Cloud.

## Liens

- [[Durcir images & exécution]] · [[Scanner les images (Trivy) & supply chain]]
- [[Conteneurs vs machines virtuelles]] · [[Bonnes pratiques & images multi-stage]]
- [[🐳 Conteneurisation (MOC)]]
