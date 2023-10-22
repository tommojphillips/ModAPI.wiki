[`< Back`](./)

---

# Trigger

Namespace: TommoJProductions.ModApi.Attachable

Represents a trigger for a part.

```csharp
public class Trigger : IHasBolts
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
Implements [IHasBolts](./tommojproductions.modapi.attachable.ihasbolts.md)

## Fields

### **loadedTriggers**

Represents all loaded/created triggers. in GAME

```csharp
public static List<Trigger> loadedTriggers;
```

### **triggerDictionary**

Represents All [Trigger](./tommojproductions.modapi.attachable.trigger.md)s that are in game. by trigger type ([TriggerData](./tommojproductions.modapi.attachable.triggerdata.md)) then by key ([Trigger.triggerID](./tommojproductions.modapi.attachable.trigger.md#triggerid))

```csharp
public static Dictionary<TriggerData, Dictionary<string, Trigger>> triggerDictionary;
```

## Properties

### **triggerID**

Represents the triggers name.

```csharp
public string triggerID { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **gameObject**

Represents the trigger game object.

```csharp
public GameObject gameObject { get; }
```

#### Property Value

GameObject<br>

### **callback**

Represents the trigger callback reference on the triggers gameobject.

```csharp
public TriggerCallback callback { get; }
```

#### Property Value

[TriggerCallback](./tommojproductions.modapi.attachable.triggercallback.md)<br>

### **installPoint**

Represents the install point gameobject. the trigger and part pivot are children of this gameobject.

```csharp
public GameObject installPoint { get; }
```

#### Property Value

GameObject<br>

### **partPivot**

Represents the parts pivot. parts that are installed to this trigger will be parented here when installed.

```csharp
public GameObject partPivot { get; }
```

#### Property Value

GameObject<br>

### **boltParent**

Represents the triggers bolt parent. all bolts on the part that are only relevant to this trigger are parented to this gameobject. Null if no bolts are assigned to this trigger.

```csharp
public GameObject boltParent { get; }
```

#### Property Value

GameObject<br>

### **bolts**

Represents all for the trigger.

```csharp
public Bolt[] bolts { get; }
```

#### Property Value

[Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>

### **hasBolts**

Represents if this trigger has any bolts!

```csharp
public bool hasBolts { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **triggerPosition**

Represents the triggers position.

```csharp
public Vector3 triggerPosition { get; }
```

#### Property Value

Vector3<br>

### **triggerEuler**

Represents the triggers rotation.

```csharp
public Vector3 triggerEuler { get; }
```

#### Property Value

Vector3<br>

### **triggerSize**

Represents the triggers scale.

```csharp
public Vector3 triggerSize { get; }
```

#### Property Value

Vector3<br>

### **pivotPosition**

Represents the pivot position.

```csharp
public Vector3 pivotPosition { get; }
```

#### Property Value

Vector3<br>

### **pivotEuler**

Represents the pivot rotation.

```csharp
public Vector3 pivotEuler { get; }
```

#### Property Value

Vector3<br>

### **collider**

Represents the triggers collider.

```csharp
public SphereCollider collider { get; }
```

#### Property Value

SphereCollider<br>

### **settings**

Represents settings for the trigger.

```csharp
public TriggerSettings settings { get; }
```

#### Property Value

[TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>

## Constructors

### **Trigger()**

Initializes a new instance of trigger. Note, Make sure to set up the trigger! [Trigger.initTrigger(GameObject, TriggerSettings)](./tommojproductions.modapi.attachable.trigger.md#inittriggergameobject-triggersettings)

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

`settings` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>

`boltRefs` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>

## Methods

### **initTrigger(GameObject, TriggerSettings)**

Initializes the trigger.

```csharp
public void initTrigger(GameObject parent, TriggerSettings settings)
```

#### Parameters

`parent` GameObject<br>
The parent transform of the install point (part pivot and trigger).

`settings` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>
Trigger settings.

### **getSaveInfo()**

Gets trigger save info

```csharp
public TriggerSaveInfo getSaveInfo()
```

#### Returns

[TriggerSaveInfo](./tommojproductions.modapi.attachable.triggersaveinfo.md)<br>

### **enableTriggerCollider(Boolean)**

Changes . ()

```csharp
public void enableTriggerCollider(bool enabled)
```

#### Parameters

`enabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Set enabled or not

### **enableDisassemblyLogic(Boolean)**

Enables / Disables disassembly logic.

```csharp
public void enableDisassemblyLogic(bool enabled)
```

#### Parameters

`enabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Set enabled or not

### **initBolts(Bolt[])**

initializes bolts.

```csharp
public void initBolts(Bolt[] bolts)
```

#### Parameters

`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>

### **invokeAssembledEvent(Part)**

Exposes [Trigger.onPartAssembledToTrigger](./tommojproductions.modapi.attachable.trigger.md#onpartassembledtotrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.

```csharp
internal void invokeAssembledEvent(Part assembledPart)
```

#### Parameters

`assembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **invokeDisassembledEvent(Part)**

Exposes [Trigger.onPartDisassembledFromTrigger](./tommojproductions.modapi.attachable.trigger.md#onpartdisassembledfromtrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.

```csharp
internal void invokeDisassembledEvent(Part disassembledPart)
```

#### Parameters

`disassembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **invokePreAssembledEvent(Part)**

Exposes [Trigger.onPartPreAssembledToTrigger](./tommojproductions.modapi.attachable.trigger.md#onpartpreassembledtotrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.

```csharp
internal void invokePreAssembledEvent(Part assembledPart)
```

#### Parameters

`assembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **invokePreDisassembledEvent(Part)**

Exposes [Trigger.onPartPreDisassembledFromTrigger](./tommojproductions.modapi.attachable.trigger.md#onpartpredisassembledfromtrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.

```csharp
internal void invokePreDisassembledEvent(Part disassembledPart)
```

#### Parameters

`disassembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **refreshCache()**

```csharp
internal static void refreshCache()
```

## Events

### **onPartAssembledToTrigger**

Represents the on part assembled event. occurs when a part is assembled to this trigger (instance). occurs after assembly logic executes

```csharp
public event Action<Trigger, Part> onPartAssembledToTrigger;
```

### **onPartDisassembledFromTrigger**

Represents the on part disassembled event. occurs when a part is disassembled from this trigger (instance). occurs after disassembly logic executes

```csharp
public event Action<Trigger, Part> onPartDisassembledFromTrigger;
```

### **onPartPreAssembledToTrigger**

Represents the on part pre assembled event. occurs when a part is assembled to this trigger (instance). occurs after index of trigger is evaluated but before any assembly logic executes.

```csharp
public event Action<Trigger, Part> onPartPreAssembledToTrigger;
```

### **onPartPreDisassembledFromTrigger**

Represents the on part pre disassembled event. occurs when a part is disassembled from this trigger (instance). occurs before any disassembly logic executes.

```csharp
public event Action<Trigger, Part> onPartPreDisassembledFromTrigger;
```

---

[`< Back`](./)
