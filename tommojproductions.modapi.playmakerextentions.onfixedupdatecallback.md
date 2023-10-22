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
# OnFixedUpdateCallback

Namespace: TommoJProductions.ModApi.PlaymakerExtentions

Represents the on fixed update state action callback

```csharp
public class OnFixedUpdateCallback : FsmStateActionCallback, HutongGames.PlayMaker.IFsmStateAction
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FsmStateAction → [FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md) → [OnFixedUpdateCallback](./tommojproductions.modapi.playmakerextentions.onfixedupdatecallback.md)<br>
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FsmStateAction → [FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback) → [OnFixedUpdateCallback](./tommojproductions.modapi.playmakerextentions.onfixedupdatecallback)<br>
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → FsmStateAction → [FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md) → [OnFixedUpdateCallback](./tommojproductions.modapi.playmakerextentions.onfixedupdatecallback.md)<br>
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

Represents the callback type. ON FIXED UPDATE

```csharp
public CallbackType callbackType { get; }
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

### **OnFixedUpdateCallback(Action, Boolean)**

Constructor

```csharp
public OnFixedUpdateCallback(Action onFixedUpdate, bool everyFrame)
```

#### Parameters

`onFixedUpdate` [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action)<br>
fixedupdate action

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
should this on fixed update call be invoked every frame?

### **OnFixedUpdateCallback(Func&lt;Boolean&gt;, Boolean)**

Constructor

```csharp
public OnFixedUpdateCallback(Func<bool> func, bool everyFrame)
```

#### Parameters

`func` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
the action to perfrom on fixed update. returns weather this state action is finished or not.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
should this on fixed update call be invoked every frame?

## Methods

### **OnFixedUpdate()**

Fixed Update Method

```csharp
public void OnFixedUpdate()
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
