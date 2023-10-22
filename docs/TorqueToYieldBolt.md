# TorqueToYieldBolt

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class TorqueToYieldBolt : Bolt
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Bolt](./Bolt) → [TorqueToYieldBolt](./TorqueToYieldBolt)

## Fields

### **ignoreInput**

```csharp
public bool ignoreInput;
```

## Properties

### **settings**

```csharp
public BoltSettings settings { get; }
```

#### Property Value

[BoltSettings](./BoltSettings)<br>

### **torqueToYieldBolt**

```csharp
public TorqueToYieldBoltSettings torqueToYieldBolt { get; }
```

#### Property Value

[TorqueToYieldBoltSettings](./TorqueToYieldBoltSettings)<br>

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

### **TorqueToYieldBolt()**

```csharp
public TorqueToYieldBolt()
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
