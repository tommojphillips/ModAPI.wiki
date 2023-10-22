# OnEnterCallback

Namespace: TommoJProductions.ModApi.PlaymakerExtentions

Represents the on enter state action callback

```csharp
public class OnEnterCallback : FsmStateActionCallback, HutongGames.PlayMaker.IFsmStateAction
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → FsmStateAction → [FsmStateActionCallback](./FsmStateActionCallback) → [OnEnterCallback](./OnEnterCallback)<br>
Implements IFsmStateAction

## Fields

### **action**

The current delegate.

```csharp
public Delegate action;
```

### **everyFrame**

Represents if should loop this untill state is inactive.

```csharp
public bool everyFrame;
```

### **debugActionName**

caches the action method name that is subbed to this action callback.

```csharp
public string debugActionName;
```

## Properties

### **callbackType**

Represents the callback type. ON ENTER

```csharp
public virtual CallbackType callbackType { get; }
```

#### Property Value

[CallbackType](./CallbackType)<br>

### **Name**

```csharp
public string Name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **Fsm**

```csharp
public Fsm Fsm { get; set; }
```

#### Property Value

Fsm<br>

### **Owner**

```csharp
public GameObject Owner { get; set; }
```

#### Property Value

GameObject<br>

### **State**

```csharp
public FsmState State { get; set; }
```

#### Property Value

FsmState<br>

### **Enabled**

```csharp
public virtual bool Enabled { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **IsOpen**

```csharp
public bool IsOpen { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **Entered**

```csharp
public bool Entered { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **Finished**

```csharp
public bool Finished { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **Active**

```csharp
public bool Active { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

## Constructors

### **OnEnterCallback(Action, Boolean)**

Constructor

```csharp
public OnEnterCallback(Action action, bool everyFrame)
```

#### Parameters

`action` [Action](https://docs.microsoft.com/en-us/dotnet/api/Action)<br>
the action to perfrom on enter.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
should this on fixed enter call be invoked every frame?

### **OnEnterCallback(Func&lt;Boolean&gt;, Boolean)**

Constructor

```csharp
public OnEnterCallback(Func<bool> func, bool everyFrame)
```

#### Parameters

`func` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/Func`1)<br>
the action to perfrom on enter. returns weather this state action is finished or not.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
should this on fixed enter call be invoked every frame?

## Methods

### **OnEnter()**

On Enter Method.

```csharp
public virtual void OnEnter()
```

## Events

### **onInvokeAction**

The action to invoke.

```csharp
public event Action onInvokeAction;
```

### **inInvokeAction**

The func to invoke.

```csharp
public event Func<bool> inInvokeAction;
```
