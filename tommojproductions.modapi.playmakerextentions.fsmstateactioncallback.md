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
# FsmStateActionCallback

Namespace: TommoJProductions.ModApi.PlaymakerExtentions



```csharp
public abstract class FsmStateActionCallback : HutongGames.PlayMaker.FsmStateAction, HutongGames.PlayMaker.IFsmStateAction
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FsmStateAction → [FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FsmStateAction → [FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FsmStateAction → [FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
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
public abstract CallbackType callbackType { get; }
```

#### Property Value

<<<<<<< HEAD
[CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
[CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
[CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **Name**

```csharp
public string Name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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
public bool Enabled { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsOpen**

```csharp
public bool IsOpen { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Entered**

```csharp
public bool Entered { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Finished**

```csharp
public bool Finished { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Active**

```csharp
public bool Active { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **FsmStateActionCallback(Action, Boolean)**

inits new action callback

```csharp
public FsmStateActionCallback(Action action, bool everyFrame)
```

#### Parameters

`action` [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action)<br>
the action to callback on

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
call action every frame?

### **FsmStateActionCallback(Func&lt;Boolean&gt;, Boolean)**

inits new action callback

```csharp
public FsmStateActionCallback(Func<bool> func, bool everyFrame)
```

#### Parameters

`func` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
the func to callback on. the func should return if fsmAction should finish.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
call action every frame?

## Methods

### **invokeAction()**

<<<<<<< HEAD
exposes the event [FsmStateActionCallback.onInvokeAction](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md#oninvokeaction)
=======
<<<<<<< HEAD
exposes the event [FsmStateActionCallback.onInvokeAction](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback#oninvokeaction)
=======
exposes the event [FsmStateActionCallback.onInvokeAction](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md#oninvokeaction)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
protected void invokeAction()
```

### **ToString()**

Returns the name of the state action.

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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
