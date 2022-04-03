Gothic API is a big Engine interfaces for the 4 versions (~95% of all classes).
For convenience, engine names are defined by the next tags:
|engine|tag|
|---|---|
|Gothic I|G1|
|Gothic Sequel|G1A|
|Gothic II classic|G2|
|Gothic II NoTR|G2A|

All files have a specific structure:
```
• includes
• variables
• enums
• classes
    • declarators
    • enums
    • variables
    • functions
    • static functions
    • virtual functions
    • static variables
    • includes User API
```

The API can be separated into several large groups of classes.

0. zCObject - is the main class. All game objects are inherited from it.
1. [Models and visuals](https://github.com/Gratt-5r2/UnionProject/wiki/Models-and-visuals)
2. [Static and interactive objects](https://github.com/Gratt-5r2/UnionProject/wiki/Static-and-interactive-objects)
3. Animations
4. [Interface](https://github.com/Gratt-5r2/UnionProject/wiki/Interface)
5. Scripts
6. Worlds
7. Renderer
8. Other