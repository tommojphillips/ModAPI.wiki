[`< Back`](./)

---

# StateMachine

Namespace: TommoJProductions.ModApi.StateMachine

Represents the ModAPI State Machine.

```csharp
public class StateMachine
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [StateMachine](./tommojproductions.modapi.statemachine.statemachine.md)

## Constructors

### **StateMachine()**

```csharp
public StateMachine()
```

## Methods

### **update()**

Represents the update method.

```csharp
public void update()
```

### **setState(IState)**

Sets the current state.

```csharp
public void setState(IState state)
```

#### Parameters

`state` [IState](./tommojproductions.modapi.statemachine.istate.md)<br>
The state to set.

### **exitCurrentState()**

Exits the current state.

```csharp
public void exitCurrentState()
```

### **addTransition(IState, IState, Func&lt;Boolean&gt;)**

Adds a Transition to transfer from state to another.

```csharp
public void addTransition(IState from, IState to, Func<bool> predicate)
```

#### Parameters

`from` [IState](./tommojproductions.modapi.statemachine.istate.md)<br>
The state to transition from

`to` [IState](./tommojproductions.modapi.statemachine.istate.md)<br>
The state to transition to

`predicate` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
Predicate. The function that predicates whether to transition.

### **addGlobalTransition(IState, Func&lt;Boolean&gt;)**

Adds a Global Transition to transfer to another state.

```csharp
public void addGlobalTransition(IState state, Func<bool> predicate)
```

#### Parameters

`state` [IState](./tommojproductions.modapi.statemachine.istate.md)<br>
The state to transition to

`predicate` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
Predicate. The function that predicates whether to transition.

---

[`< Back`](./)
