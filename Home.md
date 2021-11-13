# Design Patterns
**My implementation of some common Design Patterns.**
# Language: C++

These examples were taken from the book [Head First Design Patterns: A Brain-Friendly Guide](https://www.amazon.com/Head-First-Design-Patterns-Brain-Friendly/dp/0596007124).

I also based my implementation on the examples provided in the [Refactoring GURU](https://refactoring.guru/design-patterns).

---

# Currently Implemented Design Patterns:


## Behavioral
|                                            Name                                            |                                                                            Description                                                                            |                                              Object Oriented Principles                                               |          Design          |
| :----------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------: | :----------------------: |
| [Strategy Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Strategy-Pattern)  | Defines a family of algorithms, encapsulates each one and makes them interchangeable.<br>Strategy lets the algorithm vary independently from clients that use it. | - Encapsulate what varies.<br> - Favor Composition over Inheritance<br> - Program to interfaces, not implementations. | ![](images/Strategy.png) |
| [Observer Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/TThe-Observer-Pattern) |        Defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.         |                          - Strive for loosely coupled designs between objects that interact.                          | ![](images/Observer.png) |
## Structural
|                                            Name                                             |                                                                    Description                                                                     |                                   Object Oriented Principles                                   |          Design           |
| :-----------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------: | :-----------------------: |
| [Decorator Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Decorator-Pattern) | Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality. | - **Open-Closed Principle:** Classes should be open for extension but closed for modification. | ![](images/Decorator.png) |
## Creational
|                                                          Name                                                           |                                                                            Description                                                                             |                                        Object Oriented Principles                                        |                 Design                  |
| :---------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------: | :-------------------------------------: |
|          [Factory Method Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Factory-Method-Pattern)          | Defines an interface for creating an object, but lets subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses. | - **The Dependency Inversion Principle:** Depend upon abstractions. Do not depend upon concrete classes. |     ![](images/Factory_Method.png)      |
| [Abstract Factory Method Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Abstract-Factory-Method-Pattern) |                       Provides an interface for creating families of related or dependent objects without specifying their concrete classes.                       | - **The Dependency Inversion Principle:** Depend upon abstractions. Do not depend upon concrete classes. | ![](images/Abstract_Factory_Method.png) |
|               [Singleton Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Singleton-Pattern)               |                                        Ensures a class has only one instance, and provides a global point of access to it.                                         |                                                                                                          |        ![](images/Singleton.png)        |

Note: This is only my implementation of these patterns so it can have some mistakes or things to be improved.

---

# Compilation
I used CMake for building the packages.

To build the Design Pattern just do the following:
1. Create a build folder inside the desired Pattern folder;
2. Inside the created build folder run `cmake ..` for generating the build files;
3. Also inside the created build folder run `make` for building and linking;
4. Execute the program.

# Setup new Packages
The script `setup_package.py` can be used to setup a new clean package.
It will:
- Create a folder for the desired Pattern;
- Create src and include folders inside;
- Create the source file inside the src folder; 
- Create the `CMakeLists.txt` already dully completed to build the generated source file.

Execute the script as follows:
```console
$ setup_package.py Observer
```


