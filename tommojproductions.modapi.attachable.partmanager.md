[`< Back`](./)

---

# PartManager

Namespace: TommoJProductions.ModApi.Attachable

Represents the Parts Manager. Handles Part AutoSave, Drop, Throw and Pick up Logic.

```csharp
public class PartManager
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartManager](./tommojproductions.modapi.attachable.partmanager.md)

## Properties

### **inherentlyPickedParts**

All parts that were set in . Reps all [Part](./tommojproductions.modapi.attachable.part.md) children in root [PartManager.pickedPart](./tommojproductions.modapi.attachable.partmanager.md#pickedpart).

```csharp
public Part[] inherentlyPickedParts { get; }
```

#### Property Value

[Part[]](./tommojproductions.modapi.attachable.part.md)<br>

### **pickedPart**

The root picked part. the part that the player is currently holding.

```csharp
public Part pickedPart { get; }
```

#### Property Value

[Part](./tommojproductions.modapi.attachable.part.md)<br>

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

---

[`< Back`](./)
