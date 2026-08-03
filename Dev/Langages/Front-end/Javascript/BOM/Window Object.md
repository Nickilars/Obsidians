---
created: 08-août-2024 - 09:29
tags:
  - BOM
  - Javascript
  - API
  - Window
  - OOP
---

# Propriétés, méthodes et fonctionnement de l’objet Window
***
L’objet <mark style="background: #ADCCFFA6;">Window</mark> représente la fenêtre du navigateur actuellement ouverte. Pour les navigateurs qui supportent les onglets, chaque onglet va posséder son propre objet <mark style="background: #ADCCFFA6;">Window</mark>`.

Certaines propriétés et méthodes de l’objet <mark style="background: #ADCCFFA6;">Window</mark> vont tout de même ne pouvoir s’appliquer qu’à la fenêtre globale et pas à l’onglet en particulier, et notamment celles liées à la taille de la fenêtre.

## Les propriétés de l’objet Window

L’objet <mark style="background: #ADCCFFA6;">Window</mark> possède de nombreuses propriétés dont notamment des propriétés <mark style="background: #FFB8EBA6;">document</mark>, <mark style="background: #FF5582A6;">navigator</mark>, <mark style="background: #FFB86CA6;">location</mark> qui retournent des références aux objets du même nom.

Pour le moment, nous allons simplement nous intéresser aux propriétés <mark style="background: #FFB8EBA6;">innerHeight</mark>, <mark style="background: #FF5582A6;">innerWidth</mark>, <mark style="background: #FFB86CA6;">outerHeight</mark> et <mark style="background: #FFF3A3A6;">outerWidth</mark>.

Les propriétés <mark style="background: #FFB86CA6;">outerHeight</mark> et <mark style="background: #FFF3A3A6;">outerWidth</mark> vont retourner la hauteur et la largeur de la fenêtre du navigateur en comptant les options du navigateur.

Les propriétés <mark style="background: #FFB8EBA6;">innerHeight</mark> et <mark style="background: #FF5582A6;">innerWidth</mark> vont retourner la hauteur et la largeur de la partie visible de la fenêtre de navigation (la partie dans laquelle le code est rendu).

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Document</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="test.js" async></script>
</head>
<body>
    <h1>Titre principal</h1>
    <p>Un paragraphe</p>
    <p id="p1"></p>
    <p id="p2"></p>
    <p id="p3"></p>
</body>
</html>
```
***
```javascript
document.getElementById("p1").innerHTML =
"Taille de la fenêtre (ext) : " + window.outerHeight + "*" + window.outerWidth;

document.getElementById("p2").innerHTML =
"Taille de la fenêtre (int) : " + window.innerHeight + "*" + window.innerWidth;
```
***
## Les méthodes de Window
### Ouvrir une fenêtre
- Open(): Permet l'ouverture d'une fenêtre / window.open() / 3 arguments:
	1. Une string qui correspond à l'URL de la ressource à charger (optionnel)
	2. Une string pour nommer la nouvelle fenêtre (optionnel)
	3. Une string pour les fonctionnalités de la nouvelle fenêtre , notamment sa position (left & top), sa taille (width, height, outerWidth, outerHeight), etc...
	...et renverra un référence pointant vers la fenêtre créée que l'on pourra ensuite utilisé avec d'autres méthodes.
***
### Redimenssionner une fenêtre
- ResizeBy(): Permet d'ajouter ou d'enlever un certain nombre de pixels / à utiliser sur la référence / 2 arguments:
	1. Un nombre positif ou négatif, correspond à la largeur
	2. Idem->1, correspond à la hauteur
- ResizeTo(): Redimenssionne la fenêtre en lui passant une nouvelle taille / à utiliser sur la référence / 2 arguments:
	1. Un nombre positif ou négatif, correspond à la largeur
	2. Idem->1, correspond à la hauteur
***
### Modifier la position d'une fenêtre
- MoveBy(): Permet de modifier la position de la fenêtre relativement par rapport à sa position de départ / à utiliser sur la référence / 2 arguments:
	1. Un nombre positif ou négatif, correspond au mouvement horizontal
	2. Idem->1, correspond au mouvement vertical
- MoveTo(): Permet de modifier la position de la fenêtre de manière absolue par rapport à l'angle supérieur gauche de l'angle de l'espace de travail / à utiliser sur la référence / 2 arguments:
	1. Un nombre positif ou négatif, correspond au mouvement horizontal
	2. Idem->1, correspond au mouvement vertical
***
### Modifier la position d'un document
- ScrollTo(): Permet de modifier la position du document relativement par rapport à sa position de départ / à utiliser sur la référence / 2 arguments:
	1. Un nombre positif ou négatif, correspond au mouvement horizontal
	2. Idem->1, correspond au mouvement vertical
- ScrollTo(): Permet de modifier la position du document de manière absolue par rapport à l'angle supérieur gauche de l'angle de l'espace de travail / à utiliser sur la référence / 2 arguments:
	1. Un nombre positif ou négatif, correspond au mouvement horizontal
	2. Idem->1, correspond au mouvement vertical
***
### Fermer une fenêtre
- Close(): Permet de fermer la fenêtre / à utiliser sur la référence
***
### Alerte
- Alert(): Permet l'affichage d'une fenêtre pop-up d'alerte / 1 arguments:
	1. Une string pour le message (optionnel)
***
### Prompt
- prompt(): Permet l'affichage d'une boite de dialogue / 2 arguments:
	1. Une string pour le message à afficher dans la boite de dialogue (optionnel)
	2. Une string pour l'input par défaut (optionnel)
	...et retourne le message envoyé.
***
### Confirmation
- Confirm(): Permet l'affichage d'une boite avec un message et deux bouton (OK / Cancel) / Retourne "True" si le bouton "Ok" est cliqué sinon retourne "False".