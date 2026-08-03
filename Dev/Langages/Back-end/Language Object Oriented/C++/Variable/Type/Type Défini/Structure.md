---
created: 10-juillet-2024 - 15:09
tags:
  - variable
  - "#structure"
---

# Structure

Une structure est utilisée pour stocker différent types de données sous une seule variable et l'accessibilité des variables et méthodes membre est public

Exemple:

```C++
struct Person {
    std::string name;
    int age;
    float height;
};

Person p1 = {"John Doe", 30, 5.9};
```