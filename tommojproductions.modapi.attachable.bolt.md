[`< Back`](./)

---

# Bolt

Namespace: TommoJProductions.ModApi.Attachable

The Base Bolt. All basic bolt function of a bolt. Overridable.

```csharp
public class Bolt
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Bolt](./tommojproductions.modapi.attachable.bolt.md)

## Fields

### **ignoreInput**

if , scrolling on this bolt will do nothing.

```csharp
public bool ignoreInput;
```

### **spannerWaitTime**

The spanner wait time.

```csharp
public static float spannerWaitTime;
```

### **rachetWaitTime**

The rachet wait time.

```csharp
public static float rachetWaitTime;
```

## Properties

### **settings**

The bolts settings.

```csharp
public BoltSettings settings { get; protected set; }
```

#### Property Value

[BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)<br>

### **wait**

The bolt waiting value. when true, the bolt has been tightened/loosened and is waiting for x amount of time base on the tool used before continuing to 
 update the model transform, play the bolt audio, invoke events bolt tighten/loosen events.

```csharp
public bool wait { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **scrollInput**

The last scroll input.

```csharp
public int scrollInput { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **tightness**

The bolts tightness (0 - 8)

```csharp
public int tightness { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **isTight**

Returns true if this bolt is tight.

```csharp
public bool isTight { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isLoose**

Returns true if this bolt is loose.

```csharp
public bool isLoose { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **startPosition**

The start position of the bolt.

```csharp
public Vector3 startPosition { get; set; }
```

#### Property Value

Vector3<br>

### **startEulerAngles**

The start rotation of the bolt.

```csharp
public Vector3 startEulerAngles { get; set; }
```

#### Property Value

Vector3<br>

### **positionVectorStep**

The position vector step (direction * step). How much and in what direction does the bolt move per tightness step.

```csharp
public Vector3 positionVectorStep { get; }
```

#### Property Value

Vector3<br>

### **rotationVectorStep**

The rotation vector (direction * step). How much and in what direction does the bolt rotate per tightness step.

```csharp
public Vector3 rotationVectorStep { get; }
```

#### Property Value

Vector3<br>

### **maxTightness**

The max tightness of the bolt.

```csharp
public int maxTightness { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **boltID**

The Bolts ID

```csharp
public string boltID { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **model**

The bolt model

```csharp
public GameObject model { get; }
```

#### Property Value

GameObject<br>

### **callback**

The callback

```csharp
public BoltCallback callback { get; }
```

#### Property Value

[BoltCallback](./tommojproductions.modapi.attachable.boltcallback.md)<br>

### **routine**

the bolt func routine.

```csharp
public Coroutine routine { get; }
```

#### Property Value

Coroutine<br>

## Constructors

### **Bolt()**

```csharp
public Bolt()
```

### **Bolt(BoltSettings, Vector3, Vector3)**

Assigns bolt values.

```csharp
public Bolt(BoltSettings settings, Vector3 position, Vector3 eulerAngles)
```

#### Parameters

`settings` [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)<br>
the settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

### **Bolt(Int32, BoltSettings, Vector3, Vector3)**

Assigns bolt values.

```csharp
public Bolt(int tightness, BoltSettings settings, Vector3 position, Vector3 eulerAngles)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The the tightness of the bolt.

`settings` [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)<br>
the settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

## Methods

### **updateTightness(Single, Int32)**

Waits specified time then updates model transform, invokes events, plays bolt sound.

```csharp
 IEnumerator updateTightness(float waitTime, int tightness)
```

#### Parameters

`waitTime` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the wait time.

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the tightness.

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>
USAGE:

### **boltFunction(BoltCallback)**

The bolt logic. runs continuously while looking at the bolt. Stops every bolt from having a UnityEngine Update call.

```csharp
 IEnumerator boltFunction(BoltCallback bcb)
```

#### Parameters

`bcb` [BoltCallback](./tommojproductions.modapi.attachable.boltcallback.md)<br>
The callback that invoked this.

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>
USAGE:

### **stepTightness(Int32)**

Steps the current step by 1 in either direction and returns the value. clamped between 0 - 8.

```csharp
public int stepTightness(int direction)
```

#### Parameters

`direction` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Increase or decrease the tightness.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **init(Int32, BoltSettings, Vector3, Vector3)**

Assigns bolt values. (tightness, settings, start (initial) transform.

```csharp
public void init(int tightness, BoltSettings baseSettings, Vector3 position, Vector3 eulerAngles)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The tightness of the bolt.

`baseSettings` [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)<br>
the bolt settings.

`position` Vector3<br>
the position of the bolt.

`eulerAngles` Vector3<br>
the rotation of the bolt.

### **setupBoltModel()**

Sets up the bolt model base on the settings. (model type, transform)

```csharp
protected void setupBoltModel()
```

### **setTightnessAndUpdateModel(Int32)**

Sets tightness and updates the model postion.

```csharp
public void setTightnessAndUpdateModel(int tightnessValue)
```

#### Parameters

`tightnessValue` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
bolt tightness

### **updateModelPosition()**

Updates the model position and rotation based on start and tightness values.

```csharp
public void updateModelPosition()
```

### **createBolt(Int32, Transform)**

Initializes this bolt. setups model and sets the parent to param, .

```csharp
public void createBolt(int tightness, Transform parent)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
bolt tightness

`parent` Transform<br>
The parent of the bolt.

### **destoryBolt()**

Destorys the bolt.

```csharp
public void destoryBolt()
```

### **activateBolt(Boolean)**

De/Activates the model.

```csharp
public void activateBolt(bool active)
```

#### Parameters

`active` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
activate or not.

### **enableBoltLogic(Boolean)**

Enables / Disables bolt logic.

```csharp
public void enableBoltLogic(bool enabled)
```

#### Parameters

`enabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Set enabled or not

### **bcb_mouseEnter(BoltCallback)**

On mouse enter. Starts the bolt coroutine and sets [Bolt.routine](./tommojproductions.modapi.attachable.bolt.md#routine) to that coroutine.

```csharp
public void bcb_mouseEnter(BoltCallback bcb)
```

#### Parameters

`bcb` [BoltCallback](./tommojproductions.modapi.attachable.boltcallback.md)<br>
The callback that invoked the bolt mouse enter event.

### **bcb_mouseExit(BoltCallback)**

On mouse exit. Stops the bolt coroutine and sets [Bolt.routine](./tommojproductions.modapi.attachable.bolt.md#routine) to .

```csharp
public void bcb_mouseExit(BoltCallback bcb)
```

#### Parameters

`bcb` [BoltCallback](./tommojproductions.modapi.attachable.boltcallback.md)<br>
The callback that invoked the mouse exit event.

### **invokeOnScrew()**

Invokes the [Bolt.onScrew](./tommojproductions.modapi.attachable.bolt.md#onscrew) event.

```csharp
public void invokeOnScrew()
```

### **invokeOnTight()**

Invokes the [Bolt.onTight](./tommojproductions.modapi.attachable.bolt.md#ontight) event.

```csharp
public void invokeOnTight()
```

### **invokeOnLoose()**

Invokes the [Bolt.onLoose](./tommojproductions.modapi.attachable.bolt.md#onloose) event.

```csharp
public void invokeOnLoose()
```

### **invokeOutTight()**

Invokes the [Bolt.outTight](./tommojproductions.modapi.attachable.bolt.md#outtight) event.

```csharp
public void invokeOutTight()
```

### **invokeOutLoose()**

Invokes the [Bolt.outLoose](./tommojproductions.modapi.attachable.bolt.md#outloose) event.

```csharp
public void invokeOutLoose()
```

### **validateBolts(Bolt[])**

Vaildiates bolts after bolts have been initialized.

```csharp
public static bool validateBolts(Bolt[] bolts)
```

#### Parameters

`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
returns true if no errors were detected with the bolts.

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
Throws an exception is any issues were detected. to prevent part from initializing.

### **getBoltSaveInfo(Bolt[], Boolean)**

Gets bolt save info in an array.

```csharp
public static Int32[] getBoltSaveInfo(Bolt[] bolts, bool hasBolts)
```

#### Parameters

`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>

`hasBolts` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

[Int32[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
All tightness values in an int array.

## Events

### **onScrew**

Represents the post onscrew event. occurs when this bolt is screwed in or out. called after all other bolt events are called. [Bolt.onLoose](./tommojproductions.modapi.attachable.bolt.md#onloose), [Bolt.onTight](./tommojproductions.modapi.attachable.bolt.md#ontight).

```csharp
public event Action onScrew;
```

### **onTight**

Represents the on tight event. occurs when this bolt becomes tight (screwed to tight state)

```csharp
public event Action onTight;
```

### **onLoose**

Represents the on loose event. occurs when this bolt becomes loose (screwed to loose state)

```csharp
public event Action onLoose;
```

### **outTight**

Represents the out tight event. occurs when this bolt was tight but was screw out. (screwed from tight state)

```csharp
public event Action outTight;
```

### **outLoose**

Represents the out loose event. occurs when this bolt was loose but was screw in (screwed from loose state)

```csharp
public event Action outLoose;
```

---

[`< Back`](./)
