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
# PartSaveInfo

Namespace: TommoJProductions.ModApi.Attachable

Represents save info about a particluar part.

```csharp
public class PartSaveInfo
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

<<<<<<< HEAD
Copies fields of [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md) to a new instance and returns.
=======
<<<<<<< HEAD
Copies fields of [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo) to a new instance and returns.
=======
Copies fields of [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md) to a new instance and returns.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public PartSaveInfo copy()
```

#### Returns

<<<<<<< HEAD
[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>
=======
<<<<<<< HEAD
[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo)<br>
=======
[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **copy(PartSaveInfo)**

copies part save info and assigns fields.

```csharp
public static PartSaveInfo copy(PartSaveInfo save)
```

#### Parameters

<<<<<<< HEAD
`save` [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>
=======
<<<<<<< HEAD
`save` [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo)<br>
=======
`save` [PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The save info to replicate

#### Returns

<<<<<<< HEAD
[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>
=======
<<<<<<< HEAD
[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo)<br>
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
[PartSaveInfo](./tommojproductions.modapi.attachable.partsaveinfo.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
