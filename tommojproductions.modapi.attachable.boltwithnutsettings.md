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
# BoltWithNutSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents all settings for a bolt.

```csharp
public class BoltWithNutSettings : BoltSettings
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [BaseBoltSettings](./tommojproductions.modapi.attachable.baseboltsettings.md) → [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md) → [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [BaseBoltSettings](./tommojproductions.modapi.attachable.baseboltsettings) → [BoltSettings](./tommojproductions.modapi.attachable.boltsettings) → [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [BaseBoltSettings](./tommojproductions.modapi.attachable.baseboltsettings.md) → [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md) → [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **offset**

Represents the add nut offset. an offset applied to the model.

```csharp
public float offset;
```

### **nutSettings**

Settings for the nut.

```csharp
public BaseBoltSettings nutSettings;
```

### **name**

for initializing a new instance of bolt with custom name.

```csharp
public string name;
```

### **type**

Represents the bolts type.

```csharp
public BoltType type;
```

### **canUseRachet**

If , the rachet can be used to tighten and loosen the fastener.

```csharp
public bool canUseRachet;
```

### **posStep**

<<<<<<< HEAD
Represents the position step. (how quick the position of the bolt moves in [BoltSettings.posDirection](./tommojproductions.modapi.attachable.boltsettings.md#posdirection). when un/tightening)
=======
<<<<<<< HEAD
Represents the position step. (how quick the position of the bolt moves in [BoltSettings.posDirection](./tommojproductions.modapi.attachable.boltsettings#posdirection). when un/tightening)
=======
Represents the position step. (how quick the position of the bolt moves in [BoltSettings.posDirection](./tommojproductions.modapi.attachable.boltsettings.md#posdirection). when un/tightening)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public float posStep;
```

### **rotStep**

Represents the rot step. (how quick the bolt rotates when un/tightening.

```csharp
public float rotStep;
```

### **posDirection**

Represents positional direction of bolt.

```csharp
public Vector3 posDirection;
```

### **rotDirection**

Represents the rotational direction of bolt.

```csharp
public Vector3 rotDirection;
```

### **highlightWhenActive**

if true, highlights the bolt green when the bolt is activated.

```csharp
public bool highlightWhenActive;
```

### **activeWhenUninstalled**

If true, Bolt is visible and logic is active when uninstalled.

```csharp
public bool activeWhenUninstalled;
```

### **size**

Represents the tool size required to un/tighten this fastener.

```csharp
public BoltSize size;
```

### **customPrefab**

Represents the custom prefab to use. set this to the prefab you want the fastener to be. leave null if you want modapi to handle model creation.

```csharp
public GameObject customPrefab;
```

## Constructors

### **BoltWithNutSettings()**

Initializes new instance of b settings with default values.

```csharp
public BoltWithNutSettings()
```

### **BoltWithNutSettings(BoltWithNutSettings)**

inits new instance of bolt settings and copies instance values.

```csharp
public BoltWithNutSettings(BoltWithNutSettings s)
```

#### Parameters

<<<<<<< HEAD
`s` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
=======
<<<<<<< HEAD
`s` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)<br>
=======
`s` [BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the instance of bolt settings to copy.

## Methods

### **copy()**

copies values to new instance and returns.

```csharp
public BoltWithNutSettings copy()
```

#### Returns

<<<<<<< HEAD
[BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
=======
<<<<<<< HEAD
[BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings)<br>
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
[BoltWithNutSettings](./tommojproductions.modapi.attachable.boltwithnutsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
