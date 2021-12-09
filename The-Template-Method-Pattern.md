# [The Template Method Pattern](https://refactoring.guru/design-patterns/template-method) : Behavioral Design Pattern
[Checkout the implementation here](https://github.com/JoanaMota/DesignPatterns/tree/main/Template_Method_Pattern)

The Template Method defines the skeleton of an algorithm in an operation, deferring some steps to subclasses. It lets subclasses redefine certain steps of an algorithm without changing the algorithms's structure.

![](images/TemplateMethod.png)

A **Hook** is a method that is declared in the abstract class, but only given an empty or default implementation. This gives subclasses the ability to “hook into” the algorithm at various points, if they wish; a subclass is also free to ignore the hook.

Use:
- **abstract methods**: when your subclass MUST provide an implementation of the method or step in the
algorithm.
- **hooks**: when that part of the algorithm is optional.

:warning: Keep your abstract methods small in number, otherwise, it will be a big job to implement them in the subclass. It's a trade off: the less granularity, the less flexibility.

---
# OO Principles:
**The Hollywood Principle**: 
> Don’t call us, we’ll call you.

It gives a way to prevent “dependency rot.” **Dependency rot** happens when you have high-level components depending on low-level components depending on high-level components depending on sideways components depending on low-level components, and so on.

The Hollywood Principle guides us to put decision making in high-level modules that can decide how and when to call low-level modules.

---
# Template Method VS [Strategy](https://github.com/JoanaMota/DesignPatterns/wiki/The-Strategy-Pattern):
- **Strategy** and **Template Method** both encapsulate algorithms. **TM** uses inheritance while **Strategy** offers a choice of algorithm implementation through [object composition](https://www.learncpp.com/cpp-tutorial/composition/).
- **TM** defines the outline of an algorithm, but let my subclasses do some of the work.

---


# Expected Output:
```
Making Tea
CaffeineBeverage: Boiling Water
Tea: Steeping the teabag in the water
CaffeineBeverage: Pouring in Cup
Tea: Adding lemon
Making Coffee
CaffeineBeverage: Boiling Water
Coffee: Brewing the coffee grinds
CaffeineBeverage: Pouring in Cup
Would you like milk and sugar with your coffee? (y/n)
y
Coffee: Adding sugar and milk
```