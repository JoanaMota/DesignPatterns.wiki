# [The Factory Method Pattern](https://refactoring.guru/design-patterns/factory-method) : Creational Design Pattern

[Checkout the implementation here]()

The **Singleton Pattern** ensures a class has only one instance, and provides a global
point of access to it.

You need to use the class name to reference a static method `static Singleton *m_uniqueInstance`.

```cpp
class Singleton
{
private:
    Singleton() {}
    ~Singleton() {}
    static Singleton *m_uniqueInstance;

public:
    Singleton(Singleton &other) = delete;
    void operator=(const Singleton &) = delete;

    static Singleton *getInstance()
    {
        if (m_uniqueInstance == nullptr)
        {
            m_uniqueInstance = new Singleton();
        }
        return m_uniqueInstance;
    }
};
```

### :warning: Dealing with multithreading

We can use `std::mutex` for making the Singleton Pattern thread safe.

```cpp
class Singleton
{
private:
    Singleton() {}
    ~Singleton() {}
    static Singleton *m_uniqueInstance;
    static std::mutex m_mutex;

public:
    Singleton(Singleton &other) = delete;
    void operator=(const Singleton &) = delete;

    static Singleton *getInstance()
    {
        std::lock_guard<std::mutex> lock(m_mutex);
        if (m_uniqueInstance == nullptr)
        {
            m_uniqueInstance = new Singleton();
        }
        return m_uniqueInstance;
    }
};
```

[Checkout the code of a general Singleton here](https://github.com/JoanaMota/DesignPatterns/blob/main/Singleton_Pattern/include/singleton.hpp)


```plantuml
@startuml
Bob -[#red]> Alice : hello
Alice -[#0000FF]->Bob : ok
@enduml
```

[Checkout an example of usage here](https://github.com/JoanaMota/DesignPatterns/blob/main/Singleton_Pattern/src/singleton_pattern_node.cpp)

# Expected Output:
```
Starting Thread Foo
Starting Thread Bar
Result:
BAR
BAR
Creating Chocolate Boiler
filling
boiling
draining
```