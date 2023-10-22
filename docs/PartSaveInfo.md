# PartSaveInfo

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class PartSaveInfo
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [PartSaveInfo](./PartSaveInfo)

## Properties

### **position**

```csharp
public Vector3 position { get; set; }
```

#### Property Value

Vector3<br>

### **rotation**

```csharp
public Vector3 rotation { get; set; }
```

#### Property Value

Vector3<br>

### **installed**

```csharp
public bool installed { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **installPointId**

```csharp
public string installPointId { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **boltTightness**

```csharp
public Int32[] boltTightness { get; set; }
```

#### Property Value

[Int32[]](https://docs.microsoft.com/en-us/dotnet/api/Int32[])<br>

## Constructors

### **PartSaveInfo()**

Initializes a new part save info with default values..

```csharp
public PartSaveInfo()
```

## Methods

### **copy()**

Copies fields of [PartSaveInfo](./PartSaveInfo) to a new instance and returns.

```csharp
public PartSaveInfo copy()
```

#### Returns

[PartSaveInfo](./PartSaveInfo)<br>

### **copy(PartSaveInfo)**

copies part save info and assigns fields.

```csharp
public static PartSaveInfo copy(PartSaveInfo save)
```

#### Parameters

`save` [PartSaveInfo](./PartSaveInfo)<br>
The save info to replicate

#### Returns

[PartSaveInfo](./PartSaveInfo)<br>
