---
created: 10-juillet-2024 - 15:10
tags:
  - variable
  - "#classe"
---

# Classe

Les classes sont similaire aux [[Structure]]s , mais l'accessibilité aux attributs et méthodes membres sont très spécifiques.
Par défault, l'accès aux membre est privé, donc innaccessible depuis un objet instencié depuis cette classe.

Exemple:

```C++
class Person {
public:
    std::string name; //Attribut
    int age; // Attribut

    void printInfo() {
        std::cout << "Name: " << name << ", Age: " << age << std::endl;
    }; // Méthode
};

Person p1;
p1.name = "John Doe";
p1.age = 30;
```