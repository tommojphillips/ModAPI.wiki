# BoltWithNut

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class BoltWithNut : Bolt
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Bolt](./Bolt) → [BoltWithNut](./BoltWithNut)

## Fields

### **ignoreInput**

```csharp
public bool ignoreInput;
```

## Properties

### **nut**

```csharp
public Bolt nut { get; }
```

#### Property Value

[Bolt](./Bolt)<br>

### **settings**

```csharp
public BoltSettings settings { get; }
```

#### Property Value

[BoltSettings](./BoltSettings)<br>

### **boltWithNutSettings**

```csharp
public BoltWithNutSettings boltWithNutSettings { get; }
```

#### Property Value

[BoltWithNutSettings](./BoltWithNutSettings)<br>

### **tightness**

```csharp
public int tightness { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **maxTightness**

```csharp
public int maxTightness { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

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
public void createBolt(int tightness, Transform parent)
```

#### Parameters

`tightness` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
bolt tightness

`parent` Transform<br>
the parent for the bolt.

### **activateBolt(Boolean)**

De/Activates the bolt.

```csharp
public void activateBolt(bool active)
```

#### Parameters

`active` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
Activate the bolt or not.

### **updateModelPosition()**

Updates the model position and rotation based on start and tightness values.

```csharp
public void updateModelPosition()
```

## Events

### **onScrew**

```csharp
public event Action onScrew;
```

### **onLoose**

```csharp
public event Action onLoose;
```

### **onTight**

```csharp
public event Action onTight;
```

### **outLoose**

```csharp
public event Action outLoose;
```

### **outTight**

```csharp
public event Action outTight;
```
