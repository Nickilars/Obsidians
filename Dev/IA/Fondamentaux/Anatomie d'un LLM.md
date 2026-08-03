---
created: 23.06.2026 | 11:00
tags:
  - ia
  - llm
  - tokens
  - fondamentaux
---
# Anatomie d'un LLM

Comprendre **de quoi est fait** un LLM et **comment il génère** du texte. C'est la note socle de toute la section.

## Les tokens : l'unité de base

Un LLM ne « voit » pas des lettres ni des mots, mais des <mark style="background: #FF5582A6;">tokens</mark> : des **morceaux de mots**. Le texte est d'abord découpé (*tokenisation*) en tokens, chacun converti en un nombre que le modèle manipule.

```
"Bonjour le monde"  ->  ["Bon", "jour", " le", " monde"]  ->  [15496, 3279, 369, 1917]
```

Ordres de grandeur (anglais) : **1 token ≈ 4 caractères ≈ ¾ d'un mot**. Le français consomme un peu plus de tokens. À retenir surtout parce que **tout se compte et se facture en tokens**.

> [!tip] Pourquoi ça t'importe concrètement
> - La **longueur** d'un prompt et d'une réponse se mesure en tokens.
> - Le **coût** (API) et la **vitesse** dépendent du nombre de tokens.
> - La **fenêtre de contexte** (ci-dessous) est une limite **en tokens**.

## La fenêtre de contexte

La <mark style="background: #ADCCFFA6;">fenêtre de contexte</mark> est la quantité **maximale de tokens** que le modèle peut prendre en compte d'un coup : ton prompt **+** l'historique de l'échange **+** la réponse en cours.

> Image : une mémoire de travail de taille fixe. Au-delà, le modèle ne « voit » plus le début — il faut résumer ou tronquer. Ce n'est **pas** une mémoire permanente : par défaut, rien n'est retenu d'une conversation à l'autre.

```
[ ---------- fenêtre de contexte (ex. plusieurs milliers à millions de tokens) ---------- ]
[ instructions système | documents | historique | ta question | réponse générée ... ]
```

## Comment il génère : un token à la fois

Le cœur du fonctionnement : la **prédiction du token suivant**, en boucle.

1. Le modèle lit tout le contexte.
2. Il calcule, pour **chaque** token possible, une **probabilité** d'être le suivant.
3. Il en choisit un (selon les [[Paramètres de génération (température, top-p)|paramètres]]).
4. Ce token est **ajouté** au contexte, et on recommence — jusqu'à un token spécial de fin (ou la limite `max_tokens`).

```
"Le ciel est"  -> [bleu: 0.78, gris: 0.11, vaste: 0.04, ...]  -> choisit "bleu"
"Le ciel est bleu" -> recommence...
```

> C'est **autorégressif** : chaque mot généré influence le suivant. D'où le fait que la sortie « se déroule » mot à mot (effet machine à écrire).

## L'architecture Transformer (en une phrase)

Les LLM modernes reposent sur l'architecture <mark style="background: #ADCCFFA6;">Transformer</mark> (2017) et son mécanisme d'**attention** : pour prédire le token suivant, le modèle « pèse » l'importance de **tous les autres tokens** du contexte. C'est ce qui lui permet de tenir compte de mots lointains et de saisir le sens global. (Le détail mathématique n'est pas nécessaire pour utiliser un LLM.)

## Les paramètres (poids) du modèle

Quand on parle d'un modèle « 7B » ou « 70B », le **B** = **milliards de paramètres** : les valeurs apprises pendant l'entraînement.

| Taille | Implication |
|---|---|
| Plus de paramètres | en général **plus capable**, mais **plus lourd** (RAM/VRAM) et **plus lent** |
| Moins de paramètres | rapide, tourne sur du matériel modeste, moins « savant » |

> La taille en mémoire dépend aussi de la précision des poids → voir [[La quantification]], qui permet de faire tenir un gros modèle sur une machine modeste.

## Embeddings vs LLM (ne pas confondre)

Un **embedding** transforme un texte en **vecteur de nombres** qui capture son *sens* (utile pour la recherche, le [[🤖 IA (MOC)|RAG]]). Un **LLM** *génère* du texte. Ce sont deux modèles différents, souvent utilisés ensemble. (Les embeddings seront détaillés dans la section RAG.)

## Points clés

- Un LLM manipule des **tokens** (morceaux de mots) ; tout se compte/facture en tokens.
- La **fenêtre de contexte** = limite en tokens de ce que le modèle voit d'un coup (mémoire de travail, non permanente).
- Génération **autorégressive** : prédire le token suivant, en boucle, jusqu'à la fin.
- Architecture **Transformer** + **attention** : pèse tous les tokens du contexte.
- Taille en « B » = milliards de **paramètres** (plus = plus capable mais plus lourd).
- **Embedding** (sens → vecteur) ≠ **LLM** (génère du texte).

## Liens

- [[Découvrir l'IA générative]] · [[Paramètres de génération (température, top-p)]]
- [[L'inférence d'un LLM]] · [[La quantification]]
- [[🤖 IA (MOC)]]
