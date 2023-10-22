# FsmStateActionCallback

Namespace: TommoJProductions.ModApi.PlaymakerExtentions



```csharp
public abstract class FsmStateActionCallback : HutongGames.PlayMaker.FsmStateAction, HutongGames.PlayMaker.IFsmStateAction
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → FsmStateAction → [FsmStateActionCallback](./FsmStateActionCallback)<br>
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

The callback type.

```csharp
public abstract virtual CallbackType callbackType { get; }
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

### **FsmStateActionCallback(Action, Boolean)**

inits new action callback

```csharp
public FsmStateActionCallback(Action action, bool everyFrame)
```

#### Parameters

`action` [Action](https://docs.microsoft.com/en-us/dotnet/api/Action)<br>
the action to callback on

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
call action every frame?

### **FsmStateActionCallback(Func&lt;Boolean&gt;, Boolean)**

inits new action callback

```csharp
public FsmStateActionCallback(Func<bool> func, bool everyFrame)
```

#### Parameters

`func` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/Func`1)<br>
the func to callback on. the func should return if fsmAction should finish.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
call action every frame?

## Methods

### **invokeAction()**

exposes the event [FsmStateActionCallback.onInvokeAction](./FsmStateActionCallback#oninvokeaction)

```csharp
protected void invokeAction()
```

### **ToString()**

Returns the name of the state action.

```csharp
public virtual string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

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
