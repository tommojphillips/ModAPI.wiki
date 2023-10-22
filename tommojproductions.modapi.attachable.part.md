[`< Back`](./)

---

# Part

Namespace: TommoJProductions.ModApi.Attachable

Represents an installable and boltable part.

```csharp
public class Part : UnityEngine.MonoBehaviour, IHasBolts
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [Part](./tommojproductions.modapi.attachable.part.md)<br>
Implements [IHasBolts](./tommojproductions.modapi.attachable.ihasbolts.md)

## Properties

### **defaultSaveInfo**

Represents the default save info for this part.

```csharp
public PartSaveInfo defaultSaveInfo { get; set; }
```

#### Property Value

[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>

### **partSettings**

Represents the parts settings.

```csharp
public PartSettings partSettings { get; }
```

#### Property Value

[PartSettings](./tommojproductions.modapi.attachable.partsettings.md)<br>

### **partID**

Represents the runtime id of this part.

```csharp
public string partID { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **bolted**

Represents if the part is completely bolted or not.

```csharp
public bool bolted { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **installed**

Represents if the part is installed or not.

```csharp
public bool installed { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **hasBolts**

Represents if this part has any bolts!

```csharp
public bool hasBolts { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **hasAnyBolts**

if this part or the install point its installed to has bolts.

```csharp
public bool hasAnyBolts { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **inherentlyPickedUp**

Represents if this part is inherently picked up. (is a child of a part that is currently picked up)

```csharp
public bool inherentlyPickedUp { get; internal set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **pickedUp**

Represents if this part is currently picked up.

```csharp
public bool pickedUp { get; internal set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **inTrigger**

Represents if the part is in a trigger.

```csharp
public bool inTrigger { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **tightnessStep**

Represents the tightness step. calculated in . how much the breakforce of the install point joint increases per bolt screw.

```csharp
public float tightnessStep { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **maxTightnessTotal**

Represents max tightness of all bolts.(8 * [Part.bolts](./tommojproductions.modapi.attachable.part.md#bolts).Length). if any present on part. ([Part.hasBolts](./tommojproductions.modapi.attachable.part.md#hasbolts))

```csharp
public float maxTightnessTotal { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **tightnessTotal**

Represents tightness of all bolts ([BoltSaveInfo.boltTightness](./tommojproductions.modapi.attachable.boltsaveinfo.md#bolttightness) * [Part.bolts](./tommojproductions.modapi.attachable.part.md#bolts).Length). if any present on part. ([Part.hasBolts](./tommojproductions.modapi.attachable.part.md#hasbolts))

```csharp
public float tightnessTotal { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **cachedMass**

Represents the cachedMass. Cached on initPart, assemble and disassemble.

```csharp
public float cachedMass { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **bolts**

Represents all bolts for the part.

```csharp
public Bolt[] bolts { get; }
```

#### Property Value

[Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>

### **boltParent**

Represents the bolt parent. all bolts will be a child of this game object. NOTE null if no bolts are on this part or the part has bolts but none of them are relevant to the part alone. bolts could be assigned to a trigger.

```csharp
public GameObject boltParent { get; }
```

#### Property Value

GameObject<br>

### **triggerData**

Represents the Parts Trigger type. The part will be installable to any Trigger with the same trigger type. ([TriggerData](./tommojproductions.modapi.attachable.triggerdata.md))

```csharp
public TriggerData triggerData { get; }
```

#### Property Value

[TriggerData](./tommojproductions.modapi.attachable.triggerdata.md)<br>

### **joint**

Represents the fixed joint when using [AssembleType.joint](./tommojproductions.modapi.attachable.assembletype.md#joint) and installed.

```csharp
public FixedJoint joint { get; }
```

#### Property Value

FixedJoint<br>

### **cachedRigidBody**

Represents the cached rigidbody.

```csharp
public Rigidbody cachedRigidBody { get; }
```

#### Property Value

Rigidbody<br>

### **installPoint**

Represents the install point that the part is installed to. (Trigger).

```csharp
public Trigger installPoint { get; }
```

#### Property Value

[Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>

### **transform**

Cached part transform

```csharp
public Transform transform { get; }
```

#### Property Value

Transform<br>

### **gameObject**

Cached part gameobject

```csharp
public GameObject gameObject { get; }
```

#### Property Value

GameObject<br>

### **useGUILayout**

```csharp
public bool useGUILayout { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **enabled**

```csharp
public bool enabled { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isActiveAndEnabled**

```csharp
public bool isActiveAndEnabled { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **transform**

```csharp
public Transform transform { get; }
```

#### Property Value

Transform<br>

### **gameObject**

```csharp
public GameObject gameObject { get; }
```

#### Property Value

GameObject<br>

### **tag**

```csharp
public string tag { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **name**

```csharp
public string name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **hideFlags**

```csharp
public HideFlags hideFlags { get; set; }
```

#### Property Value

HideFlags<br>

## Constructors

### **Part()**

```csharp
public Part()
```

## Methods

### **OnJointBreak(Single)**

Represents the joint break runtime call

```csharp
protected void OnJointBreak(float breakForce)
```

#### Parameters

`breakForce` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **partInTrigger(Trigger)**

Represents the part in a trigger logic.

```csharp
public IEnumerator partInTrigger(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
The trigger callback that invoked this call.

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>

### **initPart(PartSaveInfo, TriggerData, PartSettings, Bolt[])**

Initializes this part. with save info reference

```csharp
public void initPart(PartSaveInfo saveInfo, TriggerData triggerData, PartSettings partSettingsRef, Bolt[] boltRefs)
```

#### Parameters

`saveInfo` [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>
The save info to load this part with.

`triggerData` [TriggerData](./tommojproductions.modapi.attachable.triggerdata.md)<br>
The Trigger Data. This Part can be installed to triggers that have the same Trigger Data.

`partSettingsRef` [PartSettings](./tommojproductions.modapi.attachable.partsettings.md)<br>
The part settings to load this part with.

`boltRefs` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
The bolts for this part

### **initPart(TriggerData, PartSettings, Bolt[])**

Initializes this part with bolts and without save info reference.

```csharp
public void initPart(TriggerData triggerData, PartSettings partSettingsRef, Bolt[] boltRefs)
```

#### Parameters

`triggerData` [TriggerData](./tommojproductions.modapi.attachable.triggerdata.md)<br>
The Trigger Data. This Part can be installed to triggers that have the same Trigger Data.

`partSettingsRef` [PartSettings](./tommojproductions.modapi.attachable.partsettings.md)<br>
The part settings to load this part with.

`boltRefs` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
The bolts for this part

### **initPart(PartInitData)**

Initializes this part.

```csharp
public void initPart(PartInitData data)
```

#### Parameters

`data` [PartInitData](./tommojproductions.modapi.attachable.partinitdata.md)<br>
The data to load this part with.

### **assemble(Trigger, Boolean)**

installs this part to the install point.

```csharp
public void assemble(Trigger installPoint, bool playSound)
```

#### Parameters

`installPoint` [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
The install point

`playSound` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Play assemble sound?

### **disassemble(Boolean)**

Disassemble this part from the installed point

```csharp
public void disassemble(bool playSound)
```

#### Parameters

`playSound` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **getSaveInfo(Boolean)**

Gets save info for this part and its bolts (if the part has any). (pos, rot, installed, install index, tightness)

```csharp
public PartSaveInfo getSaveInfo(bool getBoltInfo)
```

#### Parameters

`getBoltInfo` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>

### **enableDisassembleLogic(Boolean)**

Sets the triggers disasemble logic enable (install point).

```csharp
public void enableDisassembleLogic(bool active)
```

#### Parameters

`active` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
active or not [part]

### **cacheRigidbody()**

caches and stores a reference to the parts rigidbody.

```csharp
public void cacheRigidbody()
```

### **makePartPickable(Boolean)**

Makes the part a pickable item depending on the provided values.

```csharp
public void makePartPickable(bool pickable)
```

#### Parameters

`pickable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Make part pickable?

### **resetBoltTightness()**

resets all bolts tightness on this part

```csharp
public void resetBoltTightness()
```

### **setMaxBoltTightness()**

sets all bolt tightness to the max tightness.

```csharp
public void setMaxBoltTightness()
```

### **doesSaveDataExist()**

if part autosave data exists.

```csharp
public bool doesSaveDataExist()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **vaildiatePart(PartSettings)**

Vaildates the part and reports to mod console. called at: [Part.initPart(PartSaveInfo, TriggerData, PartSettings, Bolt[])](./tommojproductions.modapi.attachable.part.md#initpartpartsaveinfo-triggerdata-partsettings-bolt).

```csharp
protected void vaildiatePart(PartSettings partSettings)
```

#### Parameters

`partSettings` [PartSettings](./tommojproductions.modapi.attachable.partsettings.md)<br>

### **updateTotalBoltTightness()**

Updates  from current state of . see: [BoltSaveInfo.boltTightness](./tommojproductions.modapi.attachable.boltsaveinfo.md#bolttightness) and [BoltSaveInfo.addNutTightness](./tommojproductions.modapi.attachable.boltsaveinfo.md#addnuttightness)

```csharp
protected internal void updateTotalBoltTightness()
```

### **updateMaxTotalBoltTightness()**

updates the max tightness of the bolts.

```csharp
protected void updateMaxTotalBoltTightness()
```

### **updateJointBreakForce()**

Updates joint breakforce. (bolts)

```csharp
protected internal void updateJointBreakForce()
```

### **boltTightnessCheck()**

checks all bolts for their [Bolt.tightness](./tommojproductions.modapi.attachable.bolt.md#tightness).
 invokes, [Part.enableDisassembleLogic(Boolean)](./tommojproductions.modapi.attachable.part.md#enabledisassemblelogicboolean) and
 invokes [Part.onPartBolted](./tommojproductions.modapi.attachable.part.md#onpartbolted), [Part.onPartUnBolted](./tommojproductions.modapi.attachable.part.md#onpartunbolted) events.

```csharp
protected void boltTightnessCheck()
```

### **vaildiateBolts(Bolt[])**

Vaildiates bolt refs. called prior to initialization of bolts on the part.

```csharp
protected bool vaildiateBolts(Bolt[] boltRefs)
```

#### Parameters

`boltRefs` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
the bolt refs to vaildiate.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if no issues were detected with the bolt references.

### **colliderCheck(Trigger)**

Check for deciding if part is in trigger to be installed

```csharp
protected bool colliderCheck(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
the trigger.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **holdingCheck(Trigger)**

Represents the holding check for a [Part](./tommojproductions.modapi.attachable.part.md). Used for starting and checking trigger routine. [Part.partInTrigger(Trigger)](./tommojproductions.modapi.attachable.part.md#partintriggertrigger)

```csharp
protected bool holdingCheck(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
The trigger

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **initBolts(Bolt[])**

initializes the bolts.

```csharp
public void initBolts(Bolt[] bolts)
```

#### Parameters

`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>

### **onTriggerEnter(Trigger)**

invoked when this part enters one of its triggers.

```csharp
protected internal void onTriggerEnter(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
the trigger callback that invoked this.

### **onTriggerExit(Trigger)**

invoked when this part exits one of its triggers.

```csharp
protected internal void onTriggerExit(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
the trigger callback that invoked this.

### **boltOnScrew()**

invoked when any bolt on this part is screwed in or out.

```csharp
protected internal void boltOnScrew()
```

### **invokePickedUpEvent()**

invokes the picked up event

```csharp
internal void invokePickedUpEvent()
```

### **invokeThrownEvent()**

invokes the thrown event.

```csharp
internal void invokeThrownEvent()
```

### **invokeDroppedEvent()**

invokes the dropped event.

```csharp
internal void invokeDroppedEvent()
```

### **&lt;disassemble&gt;g__func|117_1(Bolt)**

```csharp
internal static bool <disassemble>g__func|117_1(Bolt b)
```

#### Parameters

`b` [Bolt](./tommojproductions.modapi.attachable.bolt.md)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Events

### **onAssemble**

Represents the on assemble event.invoked after assembly logic executes

```csharp
public event Action onAssemble;
```

### **onDisassemble**

Represents the on disassemble event. invoked after disassembly logic executes

```csharp
public event Action onDisassemble;
```

### **onPreAssemble**

Represents the on pre assemble event. invoked before assembly logic executes

```csharp
public event Action onPreAssemble;
```

### **onPreDisassemble**

Represents the on pre disassemble event. invoked before disassembly logic executes

```csharp
public event Action onPreDisassemble;
```

### **onPreInitPart**

Represents the on pre init part event. invoked after fields are assigned but before init part logic has run.

```csharp
public event Action onPreInitPart;
```

### **onPostInitPart**

Represents the on post init part event. invoked after init part logic has run.

```csharp
public event Action onPostInitPart;
```

### **onPartBolted**

Represents the on part bolted. invoked when the part has been completely bolted..

```csharp
public event Action onPartBolted;
```

### **onPartUnBolted**

Represents the on part unbolted. invoked when the part has been completely unbolted.

```csharp
public event Action onPartUnBolted;
```

### **onBoltScrew**

Represents the on bolt screwed. occurs when any of the bolts have been screwed (up or down).

```csharp
public event Action onBoltScrew;
```

### **onPartPickUp**

Represents the on part picked up event. occurs when this part has been picked up.

```csharp
public event Action onPartPickUp;
```

### **onPartThrow**

Represents the on part thrown event. occurs when this part has been thrown.

```csharp
public event Action onPartThrow;
```

### **onPartDrop**

Represents the on part dropped event. occurs when this part has been dropped.

```csharp
public event Action onPartDrop;
```

### **onJointBreak**

Represents the on joint break event. occurs when this parts Joint breaks. invoked after disassembly logic executes.

```csharp
public event Action<float> onJointBreak;
```

---

[`< Back`](./)
