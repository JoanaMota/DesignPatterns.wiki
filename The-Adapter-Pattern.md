# [The Adapter Pattern](https://refactoring.guru/design-patterns/adapter) : Structural Design Pattern

The Adapter Pattern converts the interface of a class into another interface the clients expect. It lets classes work together that couldn’t otherwise because of incompatible interfaces.

| ![](images/AdapterPattern/adapter1.png) | ![](images/AdapterPattern/adapter2.png) | ![](images/AdapterPattern/adapter3.png) |
| :-------------------------------------: | :-------------------------------------: | :-------------------------------------: |


## Object Adapter

Uses the [**object composition principle**](https://en.wikipedia.org/wiki/Composition_over_inheritance): the adapter implements the interface of one object and wraps the other one. The pattern binds the client to an interface, not an implementation; we could use several adapters, each converting a different backend set of classes. Or, we could add new implementations after the fact, as long as they adhere to the Target interface.

![](images/AdapterPattern/object_adapter.png)

## Class Adapter

Uses **multiple inheritance**: the adapter inherits interfaces from both objects at the same time.

![](images/AdapterPattern/class_adapter.png)

**Real World Examples of Adapters:** Iterators, with which you can create iterators for vectors, maps, ... with the same interface.

## [The Decorator Pattern](https://github.com/JoanaMota/DesignPatterns/wiki/The-Decorator-Pattern) VS The Adapter Pattern

|                     Decorator                     |                  Adapter                   |
| :-----------------------------------------------: | :----------------------------------------: |
| Enhances an object without changing its interface | Changes the interface of an existing objec |
|          Supports recursive composition           |   Does not support recursive composition   |


### [Checkout an example implementation here.](https://github.com/JoanaMota/DesignPatterns/tree/main/Adapter_Pattern)

Where we want to adapt a Turkey to a Duck object:
- Client : main
- Target : `IDuck`
- Adapter : `CTurkeyAdapter`
- Adaptee : `CWildTurkey` (in this case we use an interface `ITurkey`)
  
The [`CTurkeyAdapter`](https://github.com/JoanaMota/DesignPatterns/blob/main/Adapter_Pattern/include/turkey_adapter.hpp) has two implementations, one for each type of adapter (object and class adapter).

---

# Expected Output:
```
The Turkey says...
Gobble Gobble
I am flying a short distance
The Duck says...
Quack
I am flying
The Turkey Adapted with a Object Adapter says...
Gobble Gobble
Gobble Gobble
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
The Turkey Adapted with a Class Adapter says...
Gobble Gobble
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
I am flying a short distance
```