# BoltWithNut

Namespace: TommoJProductions.ModApi.Attachable



```csharp
public class BoltWithNut : Bolt
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Bolt](./Bolt) → [BoltWithNut](./BoltWithNut)

## Fields

### **ignoreInput**

if , scrolling on this bolt will do nothing.

```csharp
public bool ignoreInput;
```

## Properties

### **nut**

The add nut.

```csharp
public Bolt nut { get; }
```

#### Property Value

[Bolt](./Bolt)<br>

### **settings**

The base bolt settings for this bolt

```csharp
public virtual BoltSettings settings { get; }
```

#### Property Value

[BoltSettings](./BoltSettings)<br>

### **boltWithNutSettings**

Bolt with Nut specific settings. derived from [BoltSettings](./BoltSettings).

```csharp
public BoltWithNutSettings boltWithNutSettings { get; }
```

#### Property Value

[BoltWithNutSettings](./BoltWithNutSettings)<br>

### **tightness**

The total tightness of the bolt and nut.

```csharp
public virtual int tightness { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **maxTightness**

The max tightness of the bolt and nut.

```csharp
public virtual int maxTightness { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **wait**

The bolt waiting value. when true, the bolt has been tightened/loosened and is waiting for x amount of time base on the tool used before continuing to 
 update the model transform, play the bolt audio, invoke events bolt tighten/loosen events.

```csharp
public virtual bool wait { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **scrollInput**

The last scroll input.

```csharp
public virtual int scrollInput { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **isTight**

Returns true if this bolt is tight.

```csharp
public virtual bool isTight { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **isLoose**

Returns true if this bolt is loose.

```csharp
public virtual bool isLoose { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **startPosition**

The start position of the bolt.

```csharp
public virtual Vector3 startPosition { get; set; }
```

#### Property Value

Vector3<br>

### **startEulerAngles**

The start rotation of the bolt.

```csharp
public virtual Vector3 startEulerAngles { get; set; }
```

#### Property Value

Vector3<br>

### **positionVectorStep**

The position vector step (direction * step). How much and in what direction does the bolt move per tightness step.

```csharp
public virtual Vector3 positionVectorStep { get; }
```

#### Property Value

Vector3<br>

### **rotationVectorStep**

The rotation vector (direction * step). How much and in what direction does the bolt rotate per tightness step.

```csharp
public virtual Vector3 rotationVectorStep { get; }
```

#### Property Value

Vector3<br>

### **boltID**

The Bolts ID

```csharp
public string boltID { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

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

[BoltCallback](./BoltCallback)<br>

### **routine**

the bolt func routine.

```csharp
public Coroutine routine { get; }
```

#### Property Value

Coroutine<br>

## Constructors

### **BoltWithNut(BoltWithNutSettings, Vector3, Vector3)**

Initialies this bolt.

```csharp
public BoltWithNut(BoltWithNutSettings settings, Vector3 position, Vector3 eulerAngles)
```

#### Parameters

`settings` [BoltWithNutSettings](./BoltWithNutSettings)<br>
the settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

### **BoltWithNut(Int32, BoltWithNutSettings, Vector3, Vector3)**

Initialies this bolt with a tightness value.

```csharp
public BoltWithNut(int tightness, BoltWithNutSettings settings, Vector3 position, Vector3 eulerAngles)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
The the tightness of the bolt.

`settings` [BoltWithNutSettings](./BoltWithNutSettings)<br>
the settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

### **BoltWithNut(BoltWithNutSettings, Vector3, Vector3, Nullable&lt;Single&gt;)**

Initialies this bolt with a nut offset overload. only use if you intend on this bolt having an 'add nut'

```csharp
public BoltWithNut(BoltWithNutSettings settings, Vector3 position, Vector3 eulerAngles, Nullable<float> nutOffsetOverride)
```

#### Parameters

`settings` [BoltWithNutSettings](./BoltWithNutSettings)<br>
the settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

`nutOffsetOverride` [Nullable&lt;Single&gt;](https://docs.microsoft.com/en-us/dotnet/api/Nullable`1)<br>
the nut offset overload

### **BoltWithNut(Int32, BoltWithNutSettings, Vector3, Vector3, Nullable&lt;Single&gt;)**

Initialies this bolt with a tightness value and a nut offset overload. only use if you intend on this bolt having an 'add nut'

```csharp
public BoltWithNut(int tightness, BoltWithNutSettings settings, Vector3 position, Vector3 eulerAngles, Nullable<float> nutOffsetOverride)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
The the tightness of the bolt.

`settings` [BoltWithNutSettings](./BoltWithNutSettings)<br>
the settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

`nutOffsetOverride` [Nullable&lt;Single&gt;](https://docs.microsoft.com/en-us/dotnet/api/Nullable`1)<br>
the nut offset overload

## Methods

### **init(BoltWithNutSettings, Vector3, Vector3, Int32, Nullable&lt;Single&gt;)**

Initializes this bolt. assigns field values with an option of setting a overload for nut offset. Called in Constructors.
 Use only if this bolt is using add nut, otherwise this does nothing extra.

```csharp
 void init(BoltWithNutSettings settings, Vector3 position, Vector3 eulerAngles, int tightness, Nullable<float> nutOffsetOverride)
```

#### Parameters

`settings` [BoltWithNutSettings](./BoltWithNutSettings)<br>
The settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
The the tightness of the bolt.

`nutOffsetOverride` [Nullable&lt;Single&gt;](https://docs.microsoft.com/en-us/dotnet/api/Nullable`1)<br>
the nut offset overload

### **createBolt(Int32, Transform)**

inits bolt and add nut.

```csharp
public virtual void createBolt(int tightness, Transform parent)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
bolt tightness

`parent` Transform<br>
the parent for the bolt.

### **activateBolt(Boolean)**

De/Activates the bolt.

```csharp
public virtual void activateBolt(bool active)
```

#### Parameters

`active` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
Activate the bolt or not.

### **updateModelPosition()**

Updates the model position and rotation based on start and tightness values.

```csharp
public virtual void updateModelPosition()
```

## Events

### **onScrew**

Represents the post onscrew event. occurs when this bolt is screwed in or out. called after all other bolt events are called. [Bolt.onLoose](./Bolt#onloose), [Bolt.onTight](./Bolt#ontight).

```csharp
public event Action onScrew;
```

### **onLoose**

Represents the on loose event. occurs when this bolt becomes loose (screwed to loose state)

```csharp
public event Action onLoose;
```

### **onTight**

Represents the on tight event. occurs when this bolt becomes tight (screwed to tight state)

```csharp
public event Action onTight;
```

### **outLoose**

Represents the out loose event. occurs when this bolt was loose but was screw in (screwed from loose state)

```csharp
public event Action outLoose;
```

### **outTight**

Represents the out tight event. occurs when this bolt was tight but was screw out. (screwed from tight state)

```csharp
public event Action outTight;
```
