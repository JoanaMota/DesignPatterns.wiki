# Design Patterns:

## Object Oriented Principles
- :white_circle: Encapsulate what varies.
- :white_circle: Favor Composition over Inheritance
- :white_circle: Program to interfaces, not implementations.
- :red_circle: Strive for loosely coupled designs between objects that interact.
- :large_blue_circle: **Open-Closed Principle:** Classes should be open for extension but closed for modification.
- :large_orange_diamond: **The Dependency Inversion Principle:** Depend upon abstractions. Do not depend upon concrete classes.
- :green_heart: **[Principle of Least Knowledge](https://en.wikipedia.org/wiki/Law_of_Demeter):** talk only to your immediate friends.


## Behavioral
|                                           Name                                            |                                                                                       Description                                                                                        |                       Object Oriented Principles                       |                                         |
| :---------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------: | :-------------------------------------: |
| [Strategy Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Strategy-Pattern) |            Defines a family of algorithms, encapsulates each one and makes them interchangeable.<br>Strategy lets the algorithm vary independently from clients that use it.             |                             :white_circle:                             |                                         |
| [Observer Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Observer-Pattern) |                    Defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.                    |                      :white_circle: :red_circle:                       |                                         |
|  [Command Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Command-Pattern)  | Decouples an object making a request from the one that knows how to perform it. It encapsulates a request as an object thereby letting you parameterize clients with different requests. | :white_circle: :red_circle: :large_blue_circle: :large_orange_diamond: | ![](images/AdapterPattern/adapter3.png) |

## Structural
|                                                                 Name                                                                 |                                                                                  Description                                                                                  |                              Object Oriented Principles                              |
| :----------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------: |
|                     [Decorator Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Decorator-Pattern)                      |              Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.               |                   :white_circle: :red_circle: :large_blue_circle:                    |
| [Adapter Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Adapter-Pattern) <br> ![](images/AdapterPattern/adapter3.png) |    Converts the interface of a class into another interface the clients expect. It lets classes work together that couldn’t otherwise because of incompatible interfaces.     |        :white_circle: :red_circle: :large_blue_circle: :large_orange_diamond:        |
|                        [Facade Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Facade-Pattern)                         | The Facade Pattern provides a simplified/unified interface to a set of interfaces in a subsystem. It defines a higher-level interface that makes the subsystem easier to use. | :white_circle: :red_circle: :large_blue_circle: :large_orange_diamond: :green_heart: |

## Creational
|                                                          Name                                                           |                                                                            Description                                                                             |                       Object Oriented Principles                       |
| :---------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------: |
|          [Factory Method Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Factory-Method-Pattern)          | Defines an interface for creating an object, but lets subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses. | :white_circle: :red_circle: :large_blue_circle: :large_orange_diamond: |
| [Abstract Factory Method Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Abstract-Factory-Method-Pattern) |                       Provides an interface for creating families of related or dependent objects without specifying their concrete classes.                       | :white_circle: :red_circle: :large_blue_circle: :large_orange_diamond: |
|               [Singleton Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Singleton-Pattern)               |                                        Ensures a class has only one instance, and provides a global point of access to it.                                         |                                                                        |



