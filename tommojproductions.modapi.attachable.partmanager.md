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
# PartManager

Namespace: TommoJProductions.ModApi.Attachable

Represents the Parts Manager. Handles Part AutoSave, Drop, Throw and Pick up Logic.

```csharp
public class PartManager
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartManager](./tommojproductions.modapi.attachable.partmanager.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartManager](./tommojproductions.modapi.attachable.partmanager)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartManager](./tommojproductions.modapi.attachable.partmanager.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Properties

### **inherentlyPickedParts**

<<<<<<< HEAD
All parts that were set in . Reps all [Part](./tommojproductions.modapi.attachable.part.md) children in root [PartManager.pickedPart](./tommojproductions.modapi.attachable.partmanager.md#pickedpart).
=======
<<<<<<< HEAD
All parts that were set in . Reps all [Part](./tommojproductions.modapi.attachable.part) children in root [PartManager.pickedPart](./tommojproductions.modapi.attachable.partmanager#pickedpart).
=======
All parts that were set in . Reps all [Part](./tommojproductions.modapi.attachable.part.md) children in root [PartManager.pickedPart](./tommojproductions.modapi.attachable.partmanager.md#pickedpart).
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public Part[] inherentlyPickedParts { get; }
```

#### Property Value

<<<<<<< HEAD
[Part[]](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
[Part[]](./tommojproductions.modapi.attachable.part)<br>
=======
[Part[]](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **pickedPart**

The root picked part. the part that the player is currently holding.

```csharp
public Part pickedPart { get; }
```

#### Property Value

<<<<<<< HEAD
[Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
[Part](./tommojproductions.modapi.attachable.part)<br>
=======
[Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **pickedObject**

The picked object. the object that the player is currently holding.

```csharp
public GameObject pickedObject { get; }
```

#### Property Value

GameObject<br>

### **cardboardBoxPrefab**

The Cardboard Box prefab.

```csharp
public GameObject cardboardBoxPrefab { get; }
```

#### Property Value

GameObject<br>

### **foldingBoxPrefab**

The Folding Cardboard Box prefab.

```csharp
public GameObject foldingBoxPrefab { get; }
```

#### Property Value

GameObject<br>

### **cratePrefab**

The Wooden Crate prefab.

```csharp
public GameObject cratePrefab { get; }
```

#### Property Value

GameObject<br>

### **matrixUIPrefab**

The Matrix UI prefab.

```csharp
public GameObject matrixUIPrefab { get; }
```

#### Property Value

GameObject<br>

### **assetsLoaded**

Represents if part assets have been loaded.

```csharp
public bool assetsLoaded { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **PartManager()**

```csharp
public PartManager()
```

## Methods

### **load(AssetBundle)**

```csharp
internal void load(AssetBundle assetBundle)
```

#### Parameters

`assetBundle` AssetBundle<br>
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
