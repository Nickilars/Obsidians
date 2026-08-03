---
created: 10-juillet-2024 - 15:07
tags:
  - pointeur
  - classe
---

# Unique_pointer

`std::unique_ptr` est un pointeur intelligent fourni par la bibliothèque standard de C++. C'est une classe template utilisée pour gérer des objets uniques ou des tableaux.

`unique_ptr` fonctionne sur le concept de propriété exclusive - ce qui signifie qu'un seul `unique_ptr` est autorisé à posséder un objet à la fois. Cette propriété peut être transférée ou déplacée, mais elle ne peut pas être partagée ou copiée.

Ce concept aide à prévenir des problèmes comme les pointeurs pendants, à réduire les fuites de mémoire et élimine la nécessité de gérer manuellement la mémoire. Lorsque le `unique_ptr` sort de la portée, il supprime automatiquement l'objet qu'il possède.

Voici quelques exemples basiques d'utilisation de `unique_ptr` :

Création d'un `unique_ptr`

```C++
#include <iostream>
#include <memory>

int main()
{
	std::unique_ptr<int> p1(new int(5)); // Initialiser avec un pointeur vers un nouvel entier
	std::unique_ptr<int> p2 = std::make_unique<int>(10); // Méthode préférée (à partir de C++14)
	std::cout << *p1 << ", " << *p2 << std::endl;
	return 0;
}
```

Transfert de propriété

```C++
#include <iostream>
#include <memory>

int main()
{
	std::unique_ptr<int> p1(new int(5));
	std::unique_ptr<int> p2 = std::move(p1); // La propriété est transférée de p1 à p2
	if (p1)
	{
		std::cout << "p1 possède l'objet" << std::endl;
	}
	else if (p2)
	{
		std::cout << "p2 possède l'objet" << std::endl;
	}
	return 0;
}
```


Utilisation de `unique_ptr` avec des destructeurs personnalisés

```C++
#include <iostream>
#include <memory>

struct MyDeleter
{
	void operator()(int* ptr)
	{
		std::cout << "Destructeur personnalisé : Suppression du pointeur" << std::endl;
		delete ptr;
	}
};  

int main()
{
	std::unique_ptr<int, MyDeleter> p1(new int(5), MyDeleter());
	return 0; // Le destructeur personnalisé sera appelé lorsque p1 sortira de la portée
}
```

Rappelez-vous que puisque `unique_ptr` a une propriété exclusive, vous ne pouvez pas l'utiliser lorsque vous avez besoin d'un accès partagé à un objet. Pour de tels cas, vous pouvez utiliser [[Shared_pointer]].