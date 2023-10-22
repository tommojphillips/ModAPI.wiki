# Trigger

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class Trigger : IHasBolts
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Trigger](./Trigger)<br>
Implements [IHasBolts](./IHasBolts)

## Fields

### **loadedTriggers**

```csharp
public static List<Trigger> loadedTriggers;
```

### **triggerDictionary**

```csharp
public static Dictionary<TriggerData, Dictionary<string, Trigger>> triggerDictionary;
```

## Properties

### **gameObject**

```csharp
public GameObject gameObject { get; }
```

#### Property Value

GameObject<br>

### **callback**

```csharp
public TriggerCallback callback { get; }
```

#### Property Value

[TriggerCallback](./TriggerCallback)<br>

### **installPoint**

```csharp
public GameObject installPoint { get; }
```

#### Property Value

GameObject<br>

### **partPivot**

```csharp
public GameObject partPivot { get; }
```

#### Property Value

GameObject<br>

### **boltParent**

```csharp
public GameObject boltParent { get; }
```

#### Property Value

GameObject<br>

### **bolts**

```csharp
public Bolt[] bolts { get; }
```

#### Property Value

[Bolt[]](./Bolt[])<br>

### **hasBolts**

```csharp
public bool hasBolts { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **triggerPosition**

```csharp
public Vector3 triggerPosition { get; }
```

#### Property Value

Vector3<br>

### **triggerEuler**

```csharp
public Vector3 triggerEuler { get; }
```

#### Property Value

Vector3<br>

### **triggerSize**

```csharp
public Vector3 triggerSize { get; }
```

#### Property Value

Vector3<br>

### **pivotPosition**

```csharp
public Vector3 pivotPosition { get; }
```

#### Property Value

Vector3<br>

### **pivotEuler**

```csharp
public Vector3 pivotEuler { get; }
```

#### Property Value

Vector3<br>

### **triggerID**

```csharp
public string triggerID { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **collider**

```csharp
public SphereCollider collider { get; }
```

#### Property Value

SphereCollider<br>

### **settings**

```csharp
public TriggerSettings settings { get; }
```

#### Property Value

[TriggerSettings](./TriggerSettings)<br>

## Constructors

### **Trigger()**

Initializes a new instance of trigger. Note, Make sure to set up the trigger! [Trigger.initTrigger(GameObject, TriggerSettings)](./Trigger#inittriggergameobject-triggersettings)

```csharp
public Trigger()
```

### **Trigger(GameObject, TriggerSettings, Bolt[])**

Initializes a new instance and creates a trigger at the provided position, rotation and scale.

```csharp
public Trigger(GameObject parent, TriggerSettings settings, Bolt[] boltRefs)
```

#### Parameters

`parent` GameObject<br>
The parent transform of the install point (part pivot and trigger).

`settings` [TriggerSettings](./TriggerSettings)<br>

`boltRefs` [Bolt[]](./Bolt[])<br>

## Methods

### **initTrigger(GameObject, TriggerSettings)**

Initializes the trigger.

```csharp
public void initTrigger(GameObject parent, TriggerSettings settings)
```

#### Parameters

`parent` GameObject<br>
The parent transform of the install point (part pivot and trigger).

`settings` [TriggerSettings](./TriggerSettings)<br>
Trigger settings.

### **getSaveInfo()**

Gets trigger save info

```csharp
public TriggerSaveInfo getSaveInfo()
```

#### Returns

[TriggerSaveInfo](./TriggerSaveInfo)<br>

### **enableTriggerCollider(Boolean)**

Changes . ()

```csharp
public void enableTriggerCollider(bool enabled)
```

#### Parameters

`enabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
Set enabled or not

### **enableDisassemblyLogic(Boolean)**

Enables / Disables disassembly logic.

```csharp
public void enableDisassemblyLogic(bool enabled)
```

#### Parameters

`enabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
Set enabled or not

### **initBolts(Bolt[])**

initializes bolts.

```csharp
public void initBolts(Bolt[] bolts)
```

#### Parameters

`bolts` [Bolt[]](./Bolt[])<br>

### **invokeAssembledEvent(Part)**

Exposes [Trigger.onPartAssembledToTrigger](./Trigger#onpartassembledtotrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/Action.invoke) method.

```csharp
internal void invokeAssembledEvent(Part assembledPart)
```

#### Parameters

`assembledPart` [Part](./Part)<br>

### **invokeDisassembledEvent(Part)**

Exposes [Trigger.onPartDisassembledFromTrigger](./Trigger#onpartdisassembledfromtrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/Action.invoke) method.

```csharp
internal void invokeDisassembledEvent(Part disassembledPart)
```

#### Parameters

`disassembledPart` [Part](./Part)<br>

### **invokePreAssembledEvent(Part)**

Exposes [Trigger.onPartPreAssembledToTrigger](./Trigger#onpartpreassembledtotrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/Action.invoke) method.

```csharp
internal void invokePreAssembledEvent(Part assembledPart)
```

#### Parameters

`assembledPart` [Part](./Part)<br>

### **invokePreDisassembledEvent(Part)**

Exposes [Trigger.onPartPreDisassembledFromTrigger](./Trigger#onpartpredisassembledfromtrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/Action.invoke) method.

```csharp
internal void invokePreDisassembledEvent(Part disassembledPart)
```

#### Parameters

`disassembledPart` [Part](./Part)<br>

### **refreshCache()**

```csharp
internal static void refreshCache()
```

## Events

### **onPartAssembledToTrigger**

```csharp
public event Action<Trigger, Part> onPartAssembledToTrigger;
```

### **onPartDisassembledFromTrigger**

```csharp
public event Action<Trigger, Part> onPartDisassembledFromTrigger;
```

### **onPartPreAssembledToTrigger**

```csharp
public event Action<Trigger, Part> onPartPreAssembledToTrigger;
```

### **onPartPreDisassembledFromTrigger**

```csharp
public event Action<Trigger, Part> onPartPreDisassembledFromTrigger;
```
