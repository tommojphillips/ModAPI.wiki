[`< Back`](./)

---

# BoltSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents bolt settings eg =&gt; the size of ther bolt.

```csharp
public class BoltSettings : BaseBoltSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [BaseBoltSettings](./tommojproductions.modapi.attachable.baseboltsettings.md) → [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)

## Fields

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

Represents the position step. (how quick the position of the bolt moves in [BoltSettings.posDirection](./tommojproductions.modapi.attachable.boltsettings.md#posdirection). when un/tightening)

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

### **BoltSettings()**

Initializes new instance of b settings with default values.

```csharp
public BoltSettings()
```

### **BoltSettings(BoltSettings)**

inits new instance of bolt settings and copies instance values.

```csharp
public BoltSettings(BoltSettings s)
```

#### Parameters

`s` [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)<br>
the instance of bolt settings to copy.

## Methods

### **copy()**

Copies field values to a new instance and returns.

```csharp
public BoltSettings copy()
```

#### Returns

[BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md)<br>
A new instance with the same values

---

[`< Back`](./)
