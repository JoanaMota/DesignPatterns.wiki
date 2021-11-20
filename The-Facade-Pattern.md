# [The Facade Pattern](https://refactoring.guru/design-patterns/facade) : Structural Design Pattern

The Facade Pattern provides a **simplified/unified interface** to a set of interfaces in a subsystem.
It defines a higher-level interface that makes the subsystem easier to use.

![](images/FacadePattern/facade.png)

## [The Decorator](https://github.com/JoanaMota/DesignPatterns/wiki/The-Decorator-Pattern) VS [The Adapter](https://github.com/JoanaMota/DesignPatterns/wiki/The-Adapter-Pattern) VS The Facade Pattern

**Decorator:** Doesn't alter the interface, but adds responsibility. 

**Adapter:** Converts one interface to another.

**Facade:** Makes an interface simpler.

---

## OO Principle

**[Principle of Least Knowledge](https://en.wikipedia.org/wiki/Law_of_Demeter):** talk only to your immediate friends.

### :x: 

```cpp
float getTemp()
{
    Thermometer thermometer = station.getThermometer();
    return thermometer.getTemperature();
}
```

### :heavy_check_mark:

```cpp
float getTemp()
{
    return station.getTemperature();
}
```

### [Checkout an example implementation here.](https://github.com/JoanaMota/DesignPatterns/tree/main/Facade_Pattern)

---

# Expected Output:
```
Get ready to watch a movie ...
Turning on TV
Turning on DVD Player
Playing DVD
Turning on Amplifier
Setting Volume to: 8
Setting Surround Sound
Turning off movie ...
Turning off Amplifier
Stoping DVD
Ejecting DVD on DVD Player
Turning off DVD Player
Turning off TV
```