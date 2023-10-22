# Part

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class Part : UnityEngine.MonoBehaviour, IHasBolts
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [Part](./Part)<br>
Implements [IHasBolts](./IHasBolts)

## Properties

### **defaultSaveInfo**

```csharp
public PartSaveInfo defaultSaveInfo { get; set; }
```

#### Property Value

[PartSaveInfo](./PartSaveInfo)<br>

### **partSettings**

```csharp
public PartSettings partSettings { get; }
```

#### Property Value

[PartSettings](./PartSettings)<br>

### **partID**

```csharp
public string partID { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **bolted**

```csharp
public bool bolted { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **installed**

```csharp
public bool installed { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **hasBolts**

```csharp
public bool hasBolts { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **hasAnyBolts**

```csharp
public bool hasAnyBolts { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **inherentlyPickedUp**

```csharp
public bool inherentlyPickedUp { get; internal set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **pickedUp**

```csharp
public bool pickedUp { get; internal set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **inTrigger**

```csharp
public bool inTrigger { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **tightnessStep**

```csharp
public float tightnessStep { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **maxTightnessTotal**

```csharp
public float maxTightnessTotal { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **tightnessTotal**

```csharp
public float tightnessTotal { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **cachedMass**

```csharp
public float cachedMass { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **bolts**

```csharp
public Bolt[] bolts { get; }
```

#### Property Value

[Bolt[]](./Bolt[])<br>

### **boltParent**

```csharp
public GameObject boltParent { get; }
```

#### Property Value

GameObject<br>

### **triggerData**

```csharp
public TriggerData triggerData { get; }
```

#### Property Value

[TriggerData](./TriggerData)<br>

### **joint**

```csharp
public FixedJoint joint { get; }
```

#### Property Value

FixedJoint<br>

### **cachedRigidBody**

```csharp
public Rigidbody cachedRigidBody { get; }
```

#### Property Value

Rigidbody<br>

### **installPoint**

```csharp
public Trigger installPoint { get; }
```

#### Property Value

[Trigger](./Trigger)<br>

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

### **useGUILayout**

```csharp
public bool useGUILayout { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **enabled**

```csharp
public bool enabled { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **isActiveAndEnabled**

```csharp
public bool isActiveAndEnabled { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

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

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **name**

```csharp
public string name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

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

`breakForce` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **partInTrigger(Trigger)**

Represents the part in a trigger logic.

```csharp
public IEnumerator partInTrigger(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./Trigger)<br>
The trigger callback that invoked this call.

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/IEnumerator)<br>

### **initPart(PartSaveInfo, TriggerData, PartSettings, Bolt[])**

Initializes this part. with save info reference

```csharp
public void initPart(PartSaveInfo saveInfo, TriggerData triggerData, PartSettings partSettingsRef, Bolt[] boltRefs)
```

#### Parameters

`saveInfo` [PartSaveInfo](./PartSaveInfo)<br>
The save info to load this part with.

`triggerData` [TriggerData](./TriggerData)<br>
The Trigger Data. This Part can be installed to triggers that have the same Trigger Data.

`partSettingsRef` [PartSettings](./PartSettings)<br>
The part settings to load this part with.

`boltRefs` [Bolt[]](./Bolt[])<br>
The bolts for this part

### **initPart(TriggerData, PartSettings, Bolt[])**

Initializes this part with bolts and without save info reference.

```csharp
public void initPart(TriggerData triggerData, PartSettings partSettingsRef, Bolt[] boltRefs)
```

#### Parameters

`triggerData` [TriggerData](./TriggerData)<br>
The Trigger Data. This Part can be installed to triggers that have the same Trigger Data.

`partSettingsRef` [PartSettings](./PartSettings)<br>
The part settings to load this part with.

`boltRefs` [Bolt[]](./Bolt[])<br>
The bolts for this part

### **initPart(PartInitData)**

Initializes this part.

```csharp
public void initPart(PartInitData data)
```

#### Parameters

`data` [PartInitData](./PartInitData)<br>
The data to load this part with.

### **assemble(Trigger, Boolean)**

installs this part to the install point.

```csharp
public void assemble(Trigger installPoint, bool playSound)
```

#### Parameters

`installPoint` [Trigger](./Trigger)<br>
The install point

`playSound` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
Play assemble sound?

### **disassemble(Boolean)**

Disassemble this part from the installed point

```csharp
public void disassemble(bool playSound)
```

#### Parameters

`playSound` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **getSaveInfo(Boolean)**

Gets save info for this part and its bolts (if the part has any). (pos, rot, installed, install index, tightness)

```csharp
public PartSaveInfo getSaveInfo(bool getBoltInfo)
```

#### Parameters

`getBoltInfo` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

#### Returns

[PartSaveInfo](./PartSaveInfo)<br>

### **enableDisassembleLogic(Boolean)**

Sets the triggers disasemble logic enable (install point).

```csharp
public void enableDisassembleLogic(bool active)
```

#### Parameters

`active` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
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

`pickable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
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

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **vaildiatePart(PartSettings)**

Vaildates the part and reports to mod console. called at: [Part.initPart(PartSaveInfo, TriggerData, PartSettings, Bolt[])](./Part#initpartpartsaveinfo-triggerdata-partsettings-bolt).

```csharp
protected void vaildiatePart(PartSettings partSettings)
```

#### Parameters

`partSettings` [PartSettings](./PartSettings)<br>

### **updateTotalBoltTightness()**

Updates  from current state of . see: [BoltSaveInfo.boltTightness](./BoltSaveInfo#bolttightness) and [BoltSaveInfo.addNutTightness](./BoltSaveInfo#addnuttightness)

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

checks all bolts for their [Bolt.tightness](./Bolt#tightness).
 invokes, [Part.enableDisassembleLogic(Boolean)](./Part#enabledisassemblelogicboolean) and
 invokes [Part.onPartBolted](./Part#onpartbolted), [Part.onPartUnBolted](./Part#onpartunbolted) events.

```csharp
protected void boltTightnessCheck()
```

### **vaildiateBolts(Bolt[])**

Vaildiates bolt refs. called prior to initialization of bolts on the part.

```csharp
protected bool vaildiateBolts(Bolt[] boltRefs)
```

#### Parameters

`boltRefs` [Bolt[]](./Bolt[])<br>
the bolt refs to vaildiate.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
True if no issues were detected with the bolt references.

### **colliderCheck(Trigger)**

Check for deciding if part is in trigger to be installed

```csharp
protected bool colliderCheck(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./Trigger)<br>
the trigger.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **holdingCheck(Trigger)**

Represents the holding check for a [Part](./Part). Used for starting and checking trigger routine. [Part.partInTrigger(Trigger)](./Part#partintriggertrigger)

```csharp
protected bool holdingCheck(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./Trigger)<br>
The trigger

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **initBolts(Bolt[])**

initializes the bolts.

```csharp
public void initBolts(Bolt[] bolts)
```

#### Parameters

`bolts` [Bolt[]](./Bolt[])<br>

### **onTriggerEnter(Trigger)**

invoked when this part enters one of its triggers.

```csharp
protected internal void onTriggerEnter(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./Trigger)<br>
the trigger callback that invoked this.

### **onTriggerExit(Trigger)**

invoked when this part exits one of its triggers.

```csharp
protected internal void onTriggerExit(Trigger trigger)
```

#### Parameters

`trigger` [Trigger](./Trigger)<br>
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

`b` [Bolt](./Bolt)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

## Events

### **onAssemble**

```csharp
public event Action onAssemble;
```

### **onDisassemble**

```csharp
public event Action onDisassemble;
```

### **onPreAssemble**

```csharp
public event Action onPreAssemble;
```

### **onPreDisassemble**

```csharp
public event Action onPreDisassemble;
```

### **onPreInitPart**

```csharp
public event Action onPreInitPart;
```

### **onPostInitPart**

```csharp
public event Action onPostInitPart;
```

### **onPartBolted**

```csharp
public event Action onPartBolted;
```

### **onPartUnBolted**

```csharp
public event Action onPartUnBolted;
```

### **onBoltScrew**

```csharp
public event Action onBoltScrew;
```

### **onPartPickUp**

```csharp
public event Action onPartPickUp;
```

### **onPartThrow**

```csharp
public event Action onPartThrow;
```

### **onPartDrop**

```csharp
public event Action onPartDrop;
```

### **onJointBreak**

```csharp
public event Action<float> onJointBreak;
```

## Example

```csharp

GameObject gameobject = UnityEngine.Object.Instantiate(prefab);
Part part = gameobject.AddComponent<Part>();
part.initPart(triggerData, settings);

```
- See [Creating a Part](Creating-a-Part)
