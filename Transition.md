# Transition

Namespace: TommoJProductions.ModApi.StateMachine

Represents the ModAPI Transition. Transitions the state machine from one state to another.

```csharp
public class Transition
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Transition](./Transition)

## Fields

### **condition**

The condition that needs to be met before transitioning to [Transition.toState](./Transition#tostate)

```csharp
public Func<bool> condition;
```

### **toState**

The [IState](./IState) to transition to.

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

`toState` [IState](./IState)<br>
The state to transition to.

`condition` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/Func`1)<br>
The condition.
