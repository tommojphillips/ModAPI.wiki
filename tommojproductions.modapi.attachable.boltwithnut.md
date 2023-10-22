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
# BoltWithNut

Namespace: TommoJProductions.ModApi.Attachable



```csharp
public class BoltWithNut : Bolt
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Bolt](./tommojproductions.modapi.attachable.bolt.md) → [BoltWithNut](./tommojproductions.modapi.attachable.boltwithnut.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Bolt](./tommojproductions.modapi.attachable.bolt) → [BoltWithNut](./tommojproductions.modapi.attachable.boltwithnut)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Bolt](./tommojproductions.modapi.attachable.bolt.md) → [BoltWithNut](./tommojproductions.modapi.attachable.boltwithnut.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

<<<<<<< HEAD
[Bolt](./tommojproductions.modapi.attachable.bolt.md)<br>
=======
<<<<<<< HEAD
[Bolt](./tommojproductions.modapi.attachable.bolt)<br>
=======
[Bolt](./tommojproductions.modapi.attachable.bolt.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **settings**

The base bolt settings for this bolt

```csharp
public BoltSettings settings { get; }
```

#### Property Value

<<<<<<< HEAD
=======
<<<<<<< HEAD
[BoltSettings](./tommojproductions.modapi.attachable.boltsettings)<br>

### **boltWithNutSettings**

Bolt with Nut specific settings. derived from [BoltSettings](./tommojproductions.modapi.attachable.boltsettings).
=======
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
[BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)<br>

### **boltWithNutSettings**

Bolt with Nut specific settings. derived from [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md).
<<<<<<< HEAD
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public BoltWithNutSettings boltWithNutSettings { get; }
```

#### Property Value

<<<<<<< HEAD
[BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
=======
<<<<<<< HEAD
[BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)<br>
=======
[BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **tightness**

The total tightness of the bolt and nut.

```csharp
public int tightness { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **maxTightness**

The max tightness of the bolt and nut.

```csharp
public int maxTightness { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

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

<<<<<<< HEAD
[BoltCallback](./tommojproductions.modapi.attachable.boltcallback.md)<br>
=======
<<<<<<< HEAD
[BoltCallback](./tommojproductions.modapi.attachable.boltcallback)<br>
=======
[BoltCallback](./tommojproductions.modapi.attachable.boltcallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
=======
<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)<br>
=======
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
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

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The the tightness of the bolt.

<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
=======
<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)<br>
=======
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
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

<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
=======
<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)<br>
=======
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

`nutOffsetOverride` [Nullable&lt;Single&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
the nut offset overload

### **BoltWithNut(Int32, BoltWithNutSettings, Vector3, Vector3, Nullable&lt;Single&gt;)**

Initialies this bolt with a tightness value and a nut offset overload. only use if you intend on this bolt having an 'add nut'

```csharp
public BoltWithNut(int tightness, BoltWithNutSettings settings, Vector3 position, Vector3 eulerAngles, Nullable<float> nutOffsetOverride)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The the tightness of the bolt.

<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
=======
<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)<br>
=======
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

`nutOffsetOverride` [Nullable&lt;Single&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
the nut offset overload

## Methods

### **init(BoltWithNutSettings, Vector3, Vector3, Int32, Nullable&lt;Single&gt;)**

Initializes this bolt. assigns field values with an option of setting a overload for nut offset. Called in Constructors.
 Use only if this bolt is using add nut, otherwise this does nothing extra.

```csharp
 void init(BoltWithNutSettings settings, Vector3 position, Vector3 eulerAngles, int tightness, Nullable<float> nutOffsetOverride)
```

#### Parameters

<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
=======
<<<<<<< HEAD
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)<br>
=======
`settings` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The settings for the bolt.

`position` Vector3<br>
the position of the bolt

`eulerAngles` Vector3<br>
the rotation of the bolt.

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The the tightness of the bolt.

`nutOffsetOverride` [Nullable&lt;Single&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
the nut offset overload

### **createBolt(Int32, Transform)**

inits bolt and add nut.

```csharp
public void createBolt(int tightness, Transform parent)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
bolt tightness

`parent` Transform<br>
the parent for the bolt.

### **activateBolt(Boolean)**

De/Activates the bolt.

```csharp
public void activateBolt(bool active)
```

#### Parameters

`active` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Activate the bolt or not.

### **updateModelPosition()**

Updates the model position and rotation based on start and tightness values.

```csharp
public void updateModelPosition()
```

## Events

### **onScrew**

<<<<<<< HEAD
Represents the post onscrew event. occurs when this bolt is screwed in or out. called after all other bolt events are called. [Bolt.onLoose](./tommojproductions.modapi.attachable.bolt.md#onloose), [Bolt.onTight](./tommojproductions.modapi.attachable.bolt.md#ontight).
=======
<<<<<<< HEAD
Represents the post onscrew event. occurs when this bolt is screwed in or out. called after all other bolt events are called. [Bolt.onLoose](./tommojproductions.modapi.attachable.bolt#onloose), [Bolt.onTight](./tommojproductions.modapi.attachable.bolt#ontight).
=======
Represents the post onscrew event. occurs when this bolt is screwed in or out. called after all other bolt events are called. [Bolt.onLoose](./tommojproductions.modapi.attachable.bolt.md#onloose), [Bolt.onTight](./tommojproductions.modapi.attachable.bolt.md#ontight).
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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
