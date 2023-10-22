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
# SaveManager

Namespace: TommoJProductions.ModApi

Represents save and load logic.

```csharp
public static class SaveManager
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SaveManager](./tommojproductions.modapi.savemanager.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SaveManager](./tommojproductions.modapi.savemanager)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SaveManager](./tommojproductions.modapi.savemanager.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **positionTag**

The position Identifier (Tag)

```csharp
public static string positionTag;
```

### **rotationTag**

The rotation Identiifer (Tag)

```csharp
public static string rotationTag;
```

### **installedTag**

The installed Identiifer (Tag)

```csharp
public static string installedTag;
```

### **installPointIDTag**

The install point id Identiifer (Tag)

```csharp
public static string installPointIDTag;
```

### **boltTag**

The bolts Identiifer (Tag)

```csharp
public static string boltTag;
```

### **noneTag**

The none (null) Identiifer (Tag)

```csharp
public static string noneTag;
```

### **saveFile**

The save file name including the file extention.

```csharp
public static string saveFile;
```

## Properties

### **identifier**

Represents the pre identifier.

```csharp
public static string identifier { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **loadValue&lt;T&gt;(Part, String)**

Loads a value using the s PartID combined with the . Creates an ES2Reader

```csharp
public static T loadValue<T>(Part part, string id)
```

#### Type Parameters

`T`<br>
The save type to load.

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The part to use its PartID.

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The id of the value to load

#### Returns

T<br>
If value id is found returns the loaded value otherwise returns null.

### **loadValue&lt;T&gt;(Part, String, ES2Reader)**

```csharp
public static T loadValue<T>(Part part, string id, ES2Reader reader)
```

#### Type Parameters

`T`<br>

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`reader` ES2Reader<br>

#### Returns

T<br>

### **saveValue&lt;T&gt;(Part, String, T)**

Saves a value using the s PartID combined with the . creates a writer.

```csharp
public static void saveValue<T>(Part part, string id, T value)
```

#### Type Parameters

`T`<br>
The save type to Save.

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The part to use its PartID.

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The id of the value to save

`value` T<br>
The value to save.

### **saveValue&lt;T&gt;(Part, String, T, ES2Writer)**

```csharp
public static void saveValue<T>(Part part, string id, T value, ES2Writer writer)
```

#### Type Parameters

`T`<br>

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` T<br>

`writer` ES2Writer<br>

### **saveValue&lt;T&gt;(String, T, ES2Writer)**

```csharp
public static void saveValue<T>(string id, T value, ES2Writer writer)
```

#### Type Parameters

`T`<br>

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` T<br>

`writer` ES2Writer<br>

### **saveValue&lt;T&gt;(String, T)**

Saves a value. Creates an ES2Writer

```csharp
public static void saveValue<T>(string id, T value)
```

#### Type Parameters

`T`<br>

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Identifier to save as

`value` T<br>
the value to save.

### **loadValue&lt;T&gt;(String)**

loads a value. Creates an ES2Reader

```csharp
public static T loadValue<T>(string id)
```

#### Type Parameters

`T`<br>

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Identifier to save as

#### Returns

T<br>

### **loadValue&lt;T&gt;(String, ES2Reader)**

```csharp
public static T loadValue<T>(string id, ES2Reader reader)
```

#### Type Parameters

`T`<br>

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`reader` ES2Reader<br>

#### Returns

T<br>

### **loadValue&lt;T&gt;(String, T&, ES2Reader)**

```csharp
public static bool loadValue<T>(string id, T& value, ES2Reader reader)
```

#### Type Parameters

`T`<br>

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`value` T&<br>

`reader` ES2Reader<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **exists(String)**

if the identifier exists in the es2 modapi save file.

```csharp
public static bool exists(string id)
```

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **loadPart(String)**

Loads Part save info. if does not exist. returns .

```csharp
public static PartSaveInfo loadPart(string id)
```

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The identifier of the part save info to get.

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
found part save info or .

### **readOrDefault&lt;T&gt;(String, ES2Reader)**

```csharp
public static T readOrDefault<T>(string id, ES2Reader reader)
```

#### Type Parameters

`T`<br>

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`reader` ES2Reader<br>

#### Returns

T<br>

### **savePart(Part, ES2Writer)**

```csharp
internal static void savePart(Part part, ES2Writer writer)
```

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

`writer` ES2Writer<br>

### **saveTrigger(Trigger, ES2Writer)**

```csharp
internal static void saveTrigger(Trigger trigger, ES2Writer writer)
```

#### Parameters

<<<<<<< HEAD
`trigger` [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
=======
<<<<<<< HEAD
`trigger` [Trigger](./tommojproductions.modapi.attachable.trigger)<br>
=======
`trigger` [Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

`writer` ES2Writer<br>

### **loadBolts(String)**

Loads bolts from es2 using the Tag . Creates an ES2Reader.

```csharp
internal static Int32[] loadBolts(string id)
```

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The id of the bolts to load.

#### Returns

[Int32[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
If found returns loaded bolts, Otherwise returns .

### **loadBolts(String, ES2Reader)**

```csharp
internal static Int32[] loadBolts(string id, ES2Reader reader)
```

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`reader` ES2Reader<br>

#### Returns

[Int32[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **saveBolts(String, Int32[])**

```csharp
internal static void saveBolts(string id, Int32[] boltTightness)
```

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`boltTightness` [Int32[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **saveBolts(String, Int32[], ES2Writer)**

```csharp
internal static void saveBolts(string id, Int32[] boltTightness, ES2Writer writer)
```

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`boltTightness` [Int32[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`writer` ES2Writer<br>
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
