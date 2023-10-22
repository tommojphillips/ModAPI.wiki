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
# TorqueToYieldBolt

Namespace: TommoJProductions.ModApi.Attachable

Represents a Torque to yield bolt. When this bolt becomes completely tight, it can be tightened slightly more, - The bolt just rotates after being completly tight.
 It can break and need repairing if torqued too much.
 It can become loose over time if not torqued correctly.

```csharp
public class TorqueToYieldBolt : Bolt
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Bolt](./tommojproductions.modapi.attachable.bolt.md) → [TorqueToYieldBolt](./tommojproductions.modapi.attachable.torquetoyieldbolt.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Bolt](./tommojproductions.modapi.attachable.bolt) → [TorqueToYieldBolt](./tommojproductions.modapi.attachable.torquetoyieldbolt)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Bolt](./tommojproductions.modapi.attachable.bolt.md) → [TorqueToYieldBolt](./tommojproductions.modapi.attachable.torquetoyieldbolt.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **ignoreInput**

if , scrolling on this bolt will do nothing.

```csharp
public bool ignoreInput;
```

## Properties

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

### **torqueToYieldBolt**

Bolt specific settings. derived from [BoltSettings](./tommojproductions.modapi.attachable.boltsettings).
=======
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
[BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)<br>

### **torqueToYieldBolt**

Bolt specific settings. derived from [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md).
<<<<<<< HEAD
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public TorqueToYieldBoltSettings torqueToYieldBolt { get; }
```

#### Property Value

<<<<<<< HEAD
[TorqueToYieldBoltSettings](./tommojproductions.modapi.attachable.torquetoyieldboltsettings.md)<br>
=======
<<<<<<< HEAD
[TorqueToYieldBoltSettings](./tommojproductions.modapi.attachable.torquetoyieldboltsettings)<br>
=======
[TorqueToYieldBoltSettings](./tommojproductions.modapi.attachable.torquetoyieldboltsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

### **TorqueToYieldBolt()**

```csharp
public TorqueToYieldBolt()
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
