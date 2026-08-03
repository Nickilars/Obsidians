---
created: 03.07.2024à| 11:34
status: wip
tags:
---
# Fonctions en C++


<mark style="background: #FFB86CA6;">Une fonction est un groupe d'instructions qui effectue une tâche spécifique, organisée comme une unité distincte dans un programme</mark>. Les fonctions aident à diviser le code en blocs plus petits, gérables et réutilisables.

Il existe principalement deux types de fonctions en C++ :

<mark style="background: #BBFABBA6;">Fonctions de bibliothèque standard</mark> : Fonctions prédéfinies disponibles dans la bibliothèque standard C++, telles que sort(), strlen(), sqrt(), et bien d'autres. Ces fonctions font partie de la bibliothèque standard, donc vous devez inclure le fichier d'en-tête approprié pour les utiliser.

<mark style="background: #BBFABBA6;">Fonctions définies par l'utilisateur</mark> : Fonctions créées par le programmeur pour effectuer une tâche spécifique. Pour créer une fonction définie par l'utilisateur, vous devez définir la fonction et l'appeler dans votre code.

### Définir une fonction
Le format général pour définir une fonction en C++ est :

```
return_type function_name(parameter list)
{
	// corps de la fonction
}
```

- <mark style="background: #ADCCFFA6;">return_type</mark> : Type de données de la valeur produite par la fonction. Il peut être void, indiquant que la fonction ne renvoie aucune valeur.
- <mark style="background: #FF5582A6;">function_name</mark> : Nom donné à la fonction, suivant les conventions de nommage C++.
- <mark style="background: #BBFABBA6;">parameter list</mark> : Liste des paramètres/arguments d'entrée nécessaires pour effectuer la tâche. C'est optionnel, vous pouvez la laisser vide lorsque aucun paramètre n'est nécessaire.

```
#include <iostream>

// Fonction pour additionner deux nombres
int addNumbers(int a, int b)
{
	int sum = a + b;
	return sum;
}
int main()
{
	int num1 = 5, num2 = 10;
	int result = addNumbers(num1, num2); // Appel de la fonction
	std::cout << "The sum is: " << result << std::endl;
	return 0;
}
```

Dans cet exemple, la fonction addNumbers prend deux paramètres entiers, a et b, et renvoie la somme des nombres. Nous appelons ensuite cette fonction depuis la fonction main() et affichons le résultat.

### Prototypes de fonctions
Dans certains cas, vous pourriez vouloir utiliser une fonction avant de l'avoir définie. Pour ce faire, vous devez déclarer un prototype de fonction au début de votre code.

Un prototype de fonction est une déclaration de la fonction sans son corps, et il informe le compilateur du nom de la fonction, du type de retour et des paramètres.

```
#include <iostream>

// Prototype de fonction
int multiplyNumbers(int x, int y);

int main() 
{
	int num1 = 3, num2 = 7;     
	int result = multiplyNumbers(num1, num2); // Appel de la fonction     
	std::cout << "The product is: " << result << std::endl;     
	return 0; 
}

// Définition de la fonction 
int multiplyNumbers(int x, int y) 
{     
	int product = x * y;     
	return product; 
}
```

Dans cet exemple, nous utilisons un prototype de fonction pour multiplyNumbers() avant de la définir. De cette façon, nous pouvons appeler la fonction depuis la fonction main() même si elle n'a pas encore été définie dans le code.