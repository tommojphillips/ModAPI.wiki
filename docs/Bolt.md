# Bolt

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class Bolt
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Bolt](./Bolt)

## Fields

### **ignoreInput**

```csharp
public bool ignoreInput;
```

### **spannerWaitTime**

```csharp
public static float spannerWaitTime;
```

### **rachetWaitTime**

```csharp
public static float rachetWaitTime;
```

## Properties

### **settings**

```csharp
public BoltSettings settings { get; protected set; }
```

#### Property Value

[BoltSettings](./BoltSettings)<br>

### **wait**

```csharp
public bool wait { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **scrollInput**

```csharp
public int scrollInput { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **tightness**

```csharp
public int tightness { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **isTight**

```csharp
public bool isTight { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **isLoose**

```csharp
public bool isLoose { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **startPosition**

```csharp
public Vector3 startPosition { get; set; }
```

#### Property Value

Vector3<br>

### **startEulerAngles**

```csharp
public Vector3 startEulerAngles { get; set; }
```

#### Property Value

Vector3<br>

### **positionVectorStep**

```csharp
public Vector3 positionVectorStep { get; }
```

#### Property Value

Vector3<br>

### **rotationVectorStep**

```csharp
public Vector3 rotationVectorStep { get; }
```

#### Property Value

Vector3<br>

### **maxTightness**

```csharp
public int maxTightness { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **boltID**

```csharp
public string boltID { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **model**

```csharp
public GameObject model { get; }
```

#### Property Value

GameObject<br>

### **callback**

```csharp
public BoltCallback callback { get; }
```

#### Property Value

[BoltCallback](./BoltCallback)<br>

### **routine**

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

`settings` [BoltSettings](./BoltSettings)<br>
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

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
The the tightness of the bolt.

`settings` [BoltSettings](./BoltSettings)<br>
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

`waitTime` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the wait time.

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
the tightness.

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/IEnumerator)<br>
USAGE:

### **boltFunction(BoltCallback)**

The bolt logic. runs continuously while looking at the bolt. Stops every bolt from having a UnityEngine Update call.

```csharp
 IEnumerator boltFunction(BoltCallback bcb)
```

#### Parameters

`bcb` [BoltCallback](./BoltCallback)<br>
The callback that invoked this.

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/IEnumerator)<br>
USAGE:

### **stepTightness(Int32)**

Steps the current step by 1 in either direction and returns the value. clamped between 0 - 8.

```csharp
public int stepTightness(int direction)
```

#### Parameters

`direction` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
Increase or decrease the tightness.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **init(Int32, BoltSettings, Vector3, Vector3)**

Assigns bolt values. (tightness, settings, start (initial) transform.

```csharp
public void init(int tightness, BoltSettings baseSettings, Vector3 position, Vector3 eulerAngles)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
The tightness of the bolt.

`baseSettings` [BoltSettings](./BoltSettings)<br>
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

`tightnessValue` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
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

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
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

`active` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
activate or not.

### **enableBoltLogic(Boolean)**

Enables / Disables bolt logic.

```csharp
public void enableBoltLogic(bool enabled)
```

#### Parameters

`enabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
Set enabled or not

### **bcb_mouseEnter(BoltCallback)**

On mouse enter. Starts the bolt coroutine and sets [Bolt.routine](./Bolt#routine) to that coroutine.

```csharp
public void bcb_mouseEnter(BoltCallback bcb)
```

#### Parameters

`bcb` [BoltCallback](./BoltCallback)<br>
The callback that invoked the bolt mouse enter event.

### **bcb_mouseExit(BoltCallback)**

On mouse exit. Stops the bolt coroutine and sets [Bolt.routine](./Bolt#routine) to .

```csharp
public void bcb_mouseExit(BoltCallback bcb)
```

#### Parameters

`bcb` [BoltCallback](./BoltCallback)<br>
The callback that invoked the mouse exit event.

### **invokeOnScrew()**

Invokes the [Bolt.onScrew](./Bolt#onscrew) event.

```csharp
public void invokeOnScrew()
```

### **invokeOnTight()**

Invokes the [Bolt.onTight](./Bolt#ontight) event.

```csharp
public void invokeOnTight()
```

### **invokeOnLoose()**

Invokes the [Bolt.onLoose](./Bolt#onloose) event.

```csharp
public void invokeOnLoose()
```

### **invokeOutTight()**

Invokes the [Bolt.outTight](./Bolt#outtight) event.

```csharp
public void invokeOutTight()
```

### **invokeOutLoose()**

Invokes the [Bolt.outLoose](./Bolt#outloose) event.

```csharp
public void invokeOutLoose()
```

### **validateBolts(Bolt[])**

Vaildiates bolts after bolts have been initialized.

```csharp
public static bool validateBolts(Bolt[] bolts)
```

#### Parameters

`bolts` [Bolt[]](./Bolt[])<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
returns true if no errors were detected with the bolts.

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/Exception)<br>
Throws an exception is any issues were detected. to prevent part from initializing.

### **getBoltSaveInfo(Bolt[], Boolean)**

Gets bolt save info in an array.

```csharp
public static Int32[] getBoltSaveInfo(Bolt[] bolts, bool hasBolts)
```

#### Parameters

`bolts` [Bolt[]](./Bolt[])<br>

`hasBolts` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

#### Returns

[Int32[]](https://docs.microsoft.com/en-us/dotnet/api/Int32[])<br>
All tightness values in an int array.

## Events

### **onScrew**

```csharp
public event Action onScrew;
```

### **onTight**

```csharp
public event Action onTight;
```

### **onLoose**

```csharp
public event Action onLoose;
```

### **outTight**

```csharp
public event Action outTight;
```

### **outLoose**

```csharp
public event Action outLoose;
```
