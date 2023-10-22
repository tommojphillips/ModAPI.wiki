[`< Back`](./)

---

# PartSaveInfo

Namespace: TommoJProductions.ModApi.Attachable

Represents save info about a particluar part.

```csharp
public class PartSaveInfo
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)

## Properties

### **position**

Represents the parts world position.

```csharp
public Vector3 position { get; set; }
```

#### Property Value

Vector3<br>

### **rotation**

Represents the parts world rotation (euler angles)

```csharp
public Vector3 rotation { get; set; }
```

#### Property Value

Vector3<br>

### **installed**

Represents whether or not the part is installed.

```csharp
public bool installed { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **installPointId**

Represents the install point id

```csharp
public string installPointId { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **boltTightness**

Represents all bolt save infos.  if part has no bolts.

```csharp
public Int32[] boltTightness { get; set; }
```

#### Property Value

[Int32[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **PartSaveInfo()**

Initializes a new part save info with default values..

```csharp
public PartSaveInfo()
```

## Methods

### **copy()**

Copies fields of [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md) to a new instance and returns.

```csharp
public PartSaveInfo copy()
```

#### Returns

[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>

### **copy(PartSaveInfo)**

copies part save info and assigns fields.

```csharp
public static PartSaveInfo copy(PartSaveInfo save)
```

#### Parameters

`save` [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>
The save info to replicate

#### Returns

[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>

---

[`< Back`](./)
