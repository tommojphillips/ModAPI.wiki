<<<<<<< HEAD
=======
<<<<<<< HEAD
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
[`< Back`](./)

---

<<<<<<< HEAD
=======
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
# Transition

Namespace: TommoJProductions.ModApi.StateMachine

Represents the ModAPI Transition. Transitions the state machine from one state to another.

```csharp
public class Transition
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Transition](./tommojproductions.modapi.statemachine.transition.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Transition](./tommojproductions.modapi.statemachine.transition)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Transition](./tommojproductions.modapi.statemachine.transition.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **condition**

<<<<<<< HEAD
The condition that needs to be met before transitioning to [Transition.toState](./tommojproductions.modapi.statemachine.transition.md#tostate)
=======
<<<<<<< HEAD
The condition that needs to be met before transitioning to [Transition.toState](./tommojproductions.modapi.statemachine.transition#tostate)
=======
The condition that needs to be met before transitioning to [Transition.toState](./tommojproductions.modapi.statemachine.transition.md#tostate)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public Func<bool> condition;
```

### **toState**

<<<<<<< HEAD
The [IState](./tommojproductions.modapi.statemachine.istate.md) to transition to.
=======
<<<<<<< HEAD
The [IState](./tommojproductions.modapi.statemachine.istate) to transition to.
=======
The [IState](./tommojproductions.modapi.statemachine.istate.md) to transition to.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public IState toState;
```

## Constructors

### **Transition(IState, Func&lt;Boolean&gt;)**

Creates a new Transition.

```csharp
public Transition(IState toState, Func<bool> condition)
```

#### Parameters

<<<<<<< HEAD
`toState` [IState](./tommojproductions.modapi.statemachine.istate.md)<br>
=======
<<<<<<< HEAD
`toState` [IState](./tommojproductions.modapi.statemachine.istate)<br>
=======
`toState` [IState](./tommojproductions.modapi.statemachine.istate.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The state to transition to.

`condition` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
The condition.
<<<<<<< HEAD
=======
<<<<<<< HEAD
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
