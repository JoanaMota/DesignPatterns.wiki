# [The Command Pattern](https://refactoring.guru/design-patterns/command) : Behavioral Design Pattern
[Checkout the implementation here](https://github.com/JoanaMota/DesignPatterns/tree/main/Command_Pattern)

The Command Pattern decouples an object making a request from the one that knows how to perform it. It encapsulates a request as an object thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.

![](images/Command.png)

A command object encapsulates a request by binding together a set of actions on a specific receiver. To achieve this, it packages the actions and the receiver up into an object that exposes just one method, `execute()`. When called, `execute()` causes the actions to be invoked on the receiver. From the outside, no other objects really know what actions get performed on what receiver; they just know that if they call the `execute()` method, their request will be serviced.

**The Meta Command Pattern** allows you to create macros of commands so that you can execute multiple commands at once.

**More uses of the Command Pattern:**
- queueing requests: you add commands to the queue on one end, and on the other end sits a group of threads. Threads remove a command from the queue, call its `execute()` method, wait for the call to finish, then discard the command object and retrieve a new one.
- logging requests: The Command Pattern can support these semantics with the addition of two methods: `store()` and `load()`. As we execute commands, we store a history of them on disk. When a crash occurs, we reload the command objects and invoke their `execute()` methods in batch and in order.

![](images/CommandPattern/logging_requests.png)

---
# OO Principles:

---
# The Remote control example:
- **Invoker:** Remote Control `CSimpleRemoteControl`
- **Command:** Command interface `ICommand`
- **Command1:** Command to turn on Light `CLightOnCommand`
- **Command2:** Command to open garage door `CGarageDoorOpenCommand`
- **Receiver1:** Light `CLight`
- **Receiver2:** Garage door `CGarageDoor`
- **Client:** main

![](images/CommandPattern/RemoteControl.png)

# Expected Output:
```
Constructing Remote Control with: 5 slots
---Remote Control---
[slot 0] LightOnCommand  LightOffCommand
[slot 1] GarageDoorOpenCommand  GarageDoorCloseCommand
[slot 2] StereoOnCommand  StereoOffCommand
[slot 3] LightOnCommandStereoOnCommand  LightOnCommandStereoOffCommand
[slot 4] NoCommand  NoCommand
Garage opening
Stereo On
Stereo Set CD
Stereo Set Volume to 11
Light On
Light Off
Stereo Off
Does nothing
Light Off
Executing a Macro Command:
Light On
Stereo On
Stereo Set CD
Stereo Set Volume to 11
End of Macro Command
Executing a Macro Command:
Light On
Stereo Off
End of Macro Command
Stereo On
Stereo Set CD
Stereo Set Volume to 11
Light Off
```