---
created: 23.06.2026 | 09:30
tags:
  - python
  - logging
  - pratique
---
# Logging : tracer son application

## Pourquoi pas juste `print()` ?

Pour déboguer, on est tenté de semer des `print()`. Problème : ils sont impossibles à filtrer, à désactiver, ou à rediriger vers un fichier, et ils n'indiquent ni la gravité ni l'horodatage.

Le module <mark style="background: #ADCCFFA6;">logging</mark> (intégré) résout tout ça : des messages **classés par niveau de gravité**, qu'on peut filtrer, formater (date, niveau, source) et envoyer vers la console **et/ou** un fichier. C'est l'outil professionnel pour suivre ce que fait une application en production.

| | `print()` | `logging` |
|---|---|---|
| Niveaux de gravité | ❌ | ✅ |
| Activer/désactiver globalement | ❌ | ✅ |
| Horodatage, source | manuel | automatique |
| Vers fichier + console | bricolage | natif |

## Les 5 niveaux de gravité

Du moins au plus grave :

| Niveau | Pour |
|---|---|
| `DEBUG` | détails techniques (mise au point) |
| `INFO` | déroulement normal (« serveur démarré ») |
| `WARNING` | anomalie non bloquante (niveau **par défaut**) |
| `ERROR` | une opération a échoué |
| `CRITICAL` | erreur grave, l'app peut s'arrêter |

> Le logger n'affiche que les messages **≥** au niveau configuré. Réglé sur `WARNING` (défaut), les `DEBUG` et `INFO` sont **ignorés**.

## Démarrage rapide : `basicConfig`

```python
import logging

logging.basicConfig(
    level=logging.INFO,                                  # seuil d'affichage
    format="%(asctime)s [%(levelname)s] %(message)s",    # mise en forme
)

logging.debug("Détail technique")     # ignoré (DEBUG < INFO)
logging.info("Traitement démarré")    # affiché
logging.warning("Fichier manquant")   # affiché
logging.error("Échec de connexion")   # affiché
```

Sortie :

```
2026-06-23 09:30:01,123 [INFO] Traitement démarré
2026-06-23 09:30:01,124 [WARNING] Fichier manquant
2026-06-23 09:30:01,125 [ERROR] Échec de connexion
```

## La bonne pratique : un logger par module

Plutôt que les fonctions globales `logging.info(...)`, on crée un logger nommé d'après le module. On sait alors **d'où** vient chaque message.

```python
import logging

logger = logging.getLogger(__name__)   # __name__ = nom du module

def traiter():
    logger.info("Début du traitement")
    logger.error("Quelque chose a échoué")
```

## Écrire dans un fichier (et la console)

Pour aller au-delà de `basicConfig`, on attache des **handlers** (destinations) :

```python
import logging

logger = logging.getLogger("mon_app")
logger.setLevel(logging.DEBUG)

format = logging.Formatter("%(asctime)s [%(levelname)s] %(name)s : %(message)s")

# Destination 1 : un fichier
fichier = logging.FileHandler("app.log", encoding="utf-8")
fichier.setFormatter(format)
logger.addHandler(fichier)

# Destination 2 : la console
console = logging.StreamHandler()
console.setFormatter(format)
logger.addHandler(console)

logger.info("Ce message va dans le fichier ET la console")
```

> Vocabulaire : un **handler** = une destination (fichier, console…) ; un **formatter** = la mise en forme du message.

## Journaliser une exception

Dans un `except`, `logger.exception()` enregistre le message **et** la stack trace complète :

```python
try:
    1 / 0
except ZeroDivisionError:
    logger.exception("Erreur pendant le calcul")   # inclut la traceback
```

## Points clés

- `logging` remplace `print()` : niveaux, filtrage, horodatage, sortie fichier+console.
- 5 niveaux : `DEBUG < INFO < WARNING < ERROR < CRITICAL` (défaut = WARNING).
- Démarrage : `logging.basicConfig(level=..., format=...)`.
- Bonne pratique : `logger = logging.getLogger(__name__)` par module.
- **handler** = destination, **formatter** = mise en forme.
- `logger.exception(...)` dans un `except` pour capturer la traceback.

## Liens

- [[Exceptions]] · [[Fichiers]] · [[Modules]]
- [[🐍 Python (MOC)]]
