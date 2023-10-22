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
# Trigger

Namespace: TommoJProductions.ModApi.Attachable

Represents a trigger for a part.

```csharp
public class Trigger : IHasBolts
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
Implements [IHasBolts](./tommojproductions.modapi.attachable.ihasbolts.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Trigger](./tommojproductions.modapi.attachable.trigger)<br>
Implements [IHasBolts](./tommojproductions.modapi.attachable.ihasbolts)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
Implements [IHasBolts](./tommojproductions.modapi.attachable.ihasbolts.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **loadedTriggers**

Represents all loaded/created triggers. in GAME

```csharp
public static List<Trigger> loadedTriggers;
```

### **triggerDictionary**

<<<<<<< HEAD
Represents All [Trigger](./tommojproductions.modapi.attachable.trigger.md)s that are in game. by trigger type ([TriggerData](./tommojproductions.modapi.attachable.triggerdata.md)) then by key ([Trigger.triggerID](./tommojproductions.modapi.attachable.trigger.md#triggerid))
=======
<<<<<<< HEAD
Represents All [Trigger](./tommojproductions.modapi.attachable.trigger)s that are in game. by trigger type ([TriggerData](./tommojproductions.modapi.attachable.triggerdata)) then by key ([Trigger.triggerID](./tommojproductions.modapi.attachable.trigger#triggerid))
=======
Represents All [Trigger](./tommojproductions.modapi.attachable.trigger.md)s that are in game. by trigger type ([TriggerData](./tommojproductions.modapi.attachable.triggerdata.md)) then by key ([Trigger.triggerID](./tommojproductions.modapi.attachable.trigger.md#triggerid))
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

<<<<<<< HEAD
[TriggerCallback](./tommojproductions.modapi.attachable.triggercallback.md)<br>
=======
<<<<<<< HEAD
[TriggerCallback](./tommojproductions.modapi.attachable.triggercallback)<br>
=======
[TriggerCallback](./tommojproductions.modapi.attachable.triggercallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

<<<<<<< HEAD
[Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
=======
<<<<<<< HEAD
[Bolt[]](./tommojproductions.modapi.attachable.bolt)<br>
=======
[Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

<<<<<<< HEAD
[TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>
=======
<<<<<<< HEAD
[TriggerSettings](./tommojproductions.modapi.attachable.triggersettings)<br>
=======
[TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Constructors

### **Trigger()**

<<<<<<< HEAD
Initializes a new instance of trigger. Note, Make sure to set up the trigger! [Trigger.initTrigger(GameObject, TriggerSettings)](./tommojproductions.modapi.attachable.trigger.md#inittriggergameobject-triggersettings)
=======
<<<<<<< HEAD
Initializes a new instance of trigger. Note, Make sure to set up the trigger! [Trigger.initTrigger(GameObject, TriggerSettings)](./tommojproductions.modapi.attachable.trigger#inittriggergameobject-triggersettings)
=======
Initializes a new instance of trigger. Note, Make sure to set up the trigger! [Trigger.initTrigger(GameObject, TriggerSettings)](./tommojproductions.modapi.attachable.trigger.md#inittriggergameobject-triggersettings)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

<<<<<<< HEAD
`settings` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>

`boltRefs` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
=======
<<<<<<< HEAD
`settings` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings)<br>

`boltRefs` [Bolt[]](./tommojproductions.modapi.attachable.bolt)<br>
=======
`settings` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>

`boltRefs` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Methods

### **initTrigger(GameObject, TriggerSettings)**

Initializes the trigger.

```csharp
public void initTrigger(GameObject parent, TriggerSettings settings)
```

#### Parameters

`parent` GameObject<br>
The parent transform of the install point (part pivot and trigger).

<<<<<<< HEAD
`settings` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>
=======
<<<<<<< HEAD
`settings` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings)<br>
=======
`settings` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Trigger settings.

### **getSaveInfo()**

Gets trigger save info

```csharp
public TriggerSaveInfo getSaveInfo()
```

#### Returns

<<<<<<< HEAD
[TriggerSaveInfo](./tommojproductions.modapi.attachable.triggersaveinfo.md)<br>
=======
<<<<<<< HEAD
[TriggerSaveInfo](./tommojproductions.modapi.attachable.triggersaveinfo)<br>
=======
[TriggerSaveInfo](./tommojproductions.modapi.attachable.triggersaveinfo.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

<<<<<<< HEAD
=======
<<<<<<< HEAD
`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt)<br>

### **invokeAssembledEvent(Part)**

Exposes [Trigger.onPartAssembledToTrigger](./tommojproductions.modapi.attachable.trigger#onpartassembledtotrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.
=======
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>

### **invokeAssembledEvent(Part)**

Exposes [Trigger.onPartAssembledToTrigger](./tommojproductions.modapi.attachable.trigger.md#onpartassembledtotrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.
<<<<<<< HEAD
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
internal void invokeAssembledEvent(Part assembledPart)
```

#### Parameters

<<<<<<< HEAD
=======
<<<<<<< HEAD
`assembledPart` [Part](./tommojproductions.modapi.attachable.part)<br>

### **invokeDisassembledEvent(Part)**

Exposes [Trigger.onPartDisassembledFromTrigger](./tommojproductions.modapi.attachable.trigger#onpartdisassembledfromtrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.
=======
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
`assembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **invokeDisassembledEvent(Part)**

Exposes [Trigger.onPartDisassembledFromTrigger](./tommojproductions.modapi.attachable.trigger.md#onpartdisassembledfromtrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.
<<<<<<< HEAD
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
internal void invokeDisassembledEvent(Part disassembledPart)
```

#### Parameters

<<<<<<< HEAD
=======
<<<<<<< HEAD
`disassembledPart` [Part](./tommojproductions.modapi.attachable.part)<br>

### **invokePreAssembledEvent(Part)**

Exposes [Trigger.onPartPreAssembledToTrigger](./tommojproductions.modapi.attachable.trigger#onpartpreassembledtotrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.
=======
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
`disassembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **invokePreAssembledEvent(Part)**

Exposes [Trigger.onPartPreAssembledToTrigger](./tommojproductions.modapi.attachable.trigger.md#onpartpreassembledtotrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.
<<<<<<< HEAD
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
internal void invokePreAssembledEvent(Part assembledPart)
```

#### Parameters

<<<<<<< HEAD
=======
<<<<<<< HEAD
`assembledPart` [Part](./tommojproductions.modapi.attachable.part)<br>

### **invokePreDisassembledEvent(Part)**

Exposes [Trigger.onPartPreDisassembledFromTrigger](./tommojproductions.modapi.attachable.trigger#onpartpredisassembledfromtrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.
=======
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
`assembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **invokePreDisassembledEvent(Part)**

Exposes [Trigger.onPartPreDisassembledFromTrigger](./tommojproductions.modapi.attachable.trigger.md#onpartpredisassembledfromtrigger)'s [Action.Invoke()](https://docs.microsoft.com/en-us/dotnet/api/system.action.invoke) method.
<<<<<<< HEAD
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
internal void invokePreDisassembledEvent(Part disassembledPart)
```

#### Parameters

<<<<<<< HEAD
`disassembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`disassembledPart` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`disassembledPart` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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
