---
created: 10-juillet-2024 - 15:49
tags:
  - pointeur
  - classe
---

# Shared_pointer

Un `shared_ptr` est un type de pointeur intelligent en C++ qui permet à plusieurs pointeurs de partager la propriété d'un objet alloué dynamiquement. L'objet sera automatiquement désalloué uniquement lorsque le dernier `shared_ptr` qui pointe vers lui sera détruit.

Lors de l'utilisation d'un `shared_ptr`, le compteur de références est automatiquement incrémenté chaque fois qu'un nouveau pointeur est créé et décrémenté lorsque chaque pointeur sort de la portée. Une fois que le compteur de références atteint zéro, le système libérera la mémoire.

Exemple de code Voici un exemple de la manière d'utiliser `shared_ptr`

```C++
#include <iostream>
#include <memory>

class MyClass {
public:
    MyClass() { std::cout << "Constructeur appelé." << std::endl; }
    ~MyClass() { std::cout << "Destructeur appelé." << std::endl; }
};

int main() {
    // créer un shared pointer pour gérer l'objet MyClass
    std::shared_ptr<MyClass> ptr1(new MyClass());
    
    {
        // créer un autre shared pointer et l'initialiser avec le pointeur précédemment créé
        std::shared_ptr<MyClass> ptr2 = ptr1;

        std::cout << "À l'intérieur de la portée interne." << std::endl;
        // les deux pointeurs partagent le même objet, et le compteur de références a été augmenté à 2
    }

    std::cout << "À l'extérieur de la portée interne." << std::endl;
    // sortir de la portée interne détruira ptr2, et le compteur de références sera décrémenté à 1
    
    // la fonction main retourne, ptr1 sort de la portée, et le compteur de références devient 0
    // cela provoque la suppression de l'objet MyClass et l'appel du destructeur
}
```

Sortie :

```
Constructeur appelé.
À l'intérieur de la portée interne.
À l'extérieur de la portée interne.
Destructeur appelé.

```

Dans cet exemple, `ptr1` et `ptr2` partagent la propriété du même objet. L'objet n'est détruit que lorsque les deux pointeurs sortent de la portée et que le compteur de références devient zéro.