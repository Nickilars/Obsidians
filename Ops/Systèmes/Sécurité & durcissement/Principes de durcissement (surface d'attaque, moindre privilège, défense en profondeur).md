---
created: 03.08.2026 | 09:12
tags:
  - linux
  - securite
  - durcissement
  - concepts
---

# Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)

Trois principes structurent toute démarche de sécurisation d'un serveur : réduire la **surface d'attaque**, appliquer le **moindre privilège** et empiler des barrières indépendantes en **défense en profondeur**. Ils guident les référentiels comme les [[Référentiels de durcissement (CIS, ANSSI BP-028)]] et se déclinent concrètement dans [[sudo & élévation de privilèges]], [[Durcir SSH]] ou [[Durcir les points de montage (noexec, nosuid, nodev)]].

## Surface d'attaque

La surface d'attaque désigne l'ensemble des points par lesquels un attaquant peut tenter d'entrer : ports réseau à l'écoute, services joignables, API et endpoints, formulaires, comptes utilisateurs, dépendances tierces. Deux dimensions comptent : le **nombre** de points exposés (chacun exige d'être défendu) et leur **état** (un service à jour ne présente pas le même risque qu'un service oublié).

| Point d'entrée | Exemple | Risque typique |
|---|---|---|
| Ports ouverts | 22 (SSH), 443 (HTTPS) | Port inutile découvert par un scanner en quelques minutes |
| Services exposés | Serveur web, base de données | Base de données joignable depuis Internet avec identifiants par défaut |
| API / endpoints | Endpoint de debug en prod | Fuite d'informations internes |
| Formulaires | Page de connexion, recherche | Injections si entrées mal filtrées |
| Comptes | Compte d'un ancien salarié | Vecteur d'accès classique |
| Dépendances | Bibliothèques tierces | Failles héritées (chaîne d'approvisionnement) |

### Réduire la surface : deny by default

Le principe directeur : tout fermer par défaut, n'ouvrir que ce qui est nécessaire et justifié.

```bash
# Inventorier les ports en écoute sur la machine
ss -tlnp

# Lister les services actifs (candidats à la désinstallation)
systemctl list-units --type=service --state=running
```

Gestes concrets : fermer les ports inutiles derrière un pare-feu qui refuse tout par défaut, **désinstaller** (mieux que désactiver) les services non utilisés, supprimer les endpoints de test en production, limiter et maintenir à jour les dépendances, décommissionner les ressources abandonnées.

> [!tip] Question de vérification
> Avant d'ouvrir un port ou d'ajouter une dépendance : « en ai-je vraiment besoin maintenant, en production ? ». Si la réponse est « au cas où » ou « pour le debug », c'est une porte à ne pas ouvrir.

> [!warning] Pièges classiques
> - **Inventaire incomplet** : on recense les services officiels mais on oublie les environnements de test, les vieilles machines et les ressources cloud créées à la volée.
> - **Surface figée** : un audit est une photo instantanée ; la surface change à chaque déploiement — la réduction est un processus continu.
> - **Shadow IT** : les services déployés hors procédure agrandissent la surface à l'insu de tous.
> - **Obsession du périmètre externe** : blinder la façade Internet en négligeant l'intérieur laisse un attaquant libre après la première porte.
> - **L'obscurité ne protège pas** : les scanners automatiques trouvent un port ouvert en quelques minutes.

## Moindre privilège

Chaque personne, programme ou service ne doit recevoir que les droits strictement nécessaires à sa tâche — pas un de plus. Analogie : on ne distribue pas un passe universel à tout l'immeuble, mais uniquement les clés utiles à chacun.

Le concept associé est le **rayon d'explosion** : l'étendue des dégâts qu'un compte compromis peut infliger. Un même point d'entrée piraté a des conséquences radicalement différentes selon que le compte est administrateur (rayon maximal) ou restreint (rayon minimal). L'enjeu réel n'est pas seulement d'empêcher l'intrusion (elle finira par arriver), mais de **limiter ce que l'attaquant peut faire une fois entré** — et au passage de limiter les dégâts d'une erreur humaine.

### Méthodes d'application

- **Comptes dédiés** : un compte nominatif par personne (jamais partagé), un compte de service par programme avec droits ciblés (ex. un site web qui ne lit que ses propres tables) — voir [[Administrer les comptes (politique de mots de passe, comptes de service)]].
- **Droits temporaires (juste-à-temps)** : un accès qui expire automatiquement après quelques heures plutôt qu'un droit permanent pour un besoin ponctuel.
- **Revue régulière** : audit trimestriel de qui accède à quoi, révocation immédiate au départ d'une personne.
- **RBAC** : définir des rôles (développeur, comptable, admin) portant chacun un jeu de droits, et attribuer les rôles aux personnes — gestion centralisée et audit simplifié.

> [!warning] Pièges du moindre privilège
> - **Accumulation de droits** : on gagne des accès au fil des projets sans jamais en perdre ; après trois ans le compte est redevenu un passe universel.
> - **Compte admin partagé** : droits énormes + traçabilité nulle (qui a fait quoi ?).
> - **Droit permanent pour besoin ponctuel** : porte grande ouverte en cas de compromission.
> - **Comptes de service oubliés** : souvent tout-puissants et jamais surveillés — parfois plus dangereux que les comptes humains.

> [!tip] Démarrage pragmatique
> Cartographier l'existant, puis retirer en priorité les droits les plus dangereux et manifestement inutiles (compte de service omnipotent, admin partagé). Un premier tri ciblé vaut mieux qu'un grand chantier jamais lancé.

## Défense en profondeur

Empiler plusieurs barrières de sécurité **indépendantes**, du bord du réseau jusqu'aux données, pour qu'aucune faille unique ne suffise à tout compromettre. Si une couche cède, la suivante ralentit l'attaquant et donne le temps de réagir — comme un château fort (douves → murailles → cour → donjon).

| Couche | Mécanismes | Rôle |
|---|---|---|
| Périmètre | Pare-feu, WAF | Filtrer le trafic (adresse, port, protocole) ; arrête surtout l'automatisé |
| Réseau interne | Segmentation, micro-segmentation | Limiter le déplacement latéral entre zones (prod, dev, admin) |
| Système | Durcissement (hardening) | Services inutiles désactivés, ports fermés, mises à jour appliquées |
| Application | Validation des entrées, authentification (MFA), autorisation | L'application se protège même si le réseau l'expose |
| Données | Chiffrement au repos et en transit (TLS) | Les fichiers volés restent inexploitables sans la clé |

Pourquoi une barrière unique échoue : pare-feu mal configuré, mot de passe volé par hameçonnage, clés de chiffrement compromises, bogues et failles inconnues. Multiplier les couches transforme une défaillance totale en simple retard — et multiplie les occasions de **détection**, aussi cruciale que la prévention.

**Scénario** : une application web souffre d'une faille d'exécution de code à distance. Le code s'exécute dans un conteneur sans accès à l'hôte (couche système), sous un compte de service au moindre privilège (couche applicative), les données sensibles sont chiffrées et les requêtes anormales déclenchent une alerte (couche données). Résultat : accès limité et détecté, au lieu d'une fuite totale.

> [!warning] Pièges de la défense en profondeur
> - **Redondance confuse** : trois outils identiques au même niveau ≠ profondeur — fausse sécurité et coût élevé.
> - **Forteresse vide** : tout investir au périmètre et négliger l'intérieur.
> - **Dépendance mutuelle** : si toutes les couches reposent sur un même mécanisme, une compromission entraîne une cascade.
> - **Absence de détection** : des barrières préventives sans alertes laissent l'attaquant progresser en silence.

## Comment les trois principes s'articulent

| Principe | Question posée | Exemple Linux |
|---|---|---|
| Surface d'attaque | Qu'est-ce qui est exposé ? | Fermer les ports, désinstaller les services ([[Durcir les points de montage (noexec, nosuid, nodev)]]) |
| Moindre privilège | Qui peut faire quoi ? | Comptes de service sans shell, [[Déléguer & durcir sudo (sudoers)]] |
| Défense en profondeur | Que se passe-t-il si une barrière cède ? | Pare-feu + durcissement + [[auditd (journalisation d'audit)]] |

Concepts connexes : **minimisation** (n'installer que le strict nécessaire), **Zero Trust** (vérifier chaque accès, ne jamais faire confiance par défaut), **séparation des privilèges** (aucun compte ne cumule tous les pouvoirs).

## Points clés

- **La surface d'attaque se mesure en nombre ET en état des points exposés** : ports, services, API, comptes, dépendances.
- **Deny by default** : tout fermer, n'ouvrir que le justifié — et décommissionner ce qui ne sert plus.
- **La réduction de surface est un processus continu**, pas un audit ponctuel ; gare au shadow IT et à la surface interne.
- **Moindre privilège = limiter le rayon d'explosion** d'un compte compromis ou d'une erreur humaine.
- **Comptes dédiés, droits temporaires, revues régulières, RBAC** sont les quatre leviers du moindre privilège.
- **La défense en profondeur empile des couches indépendantes** : périmètre, réseau, système, application, données.
- **La détection est aussi importante que la prévention** : une barrière sans alerte laisse l'attaquant invisible.
- **Profondeur ≠ redondance** : des niveaux distincts, pas trois fois le même outil.

## Liens

- [[Référentiels de durcissement (CIS, ANSSI BP-028)]]
- [[Auditer un serveur (OpenSCAP, Lynis)]]
- [[Administrer les comptes (politique de mots de passe, comptes de service)]]
- [[Déléguer & durcir sudo (sudoers)]]
- [[Durcir les points de montage (noexec, nosuid, nodev)]]
- [[auditd (journalisation d'audit)]]
- [[Durcir SSH]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Surface d'attaque](https://blog.stephane-robert.info/docs/securiser/concepts/surface-attaques/), [Moindre privilège](https://blog.stephane-robert.info/docs/securiser/concepts/moindre-privilege/), [Défense en profondeur](https://blog.stephane-robert.info/docs/securiser/concepts/defense-profondeur/)
