[`< Back`](./)

---

# TorqueToYieldBoltSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents Torque to yield bolt specific settings.

```csharp
public class TorqueToYieldBoltSettings : BoltSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [BaseBoltSettings](./tommojproductions.modapi.attachable.baseboltsettings.md) → [BoltSettings](./tommojproductions.modapi.attachable.boltsettings.md) → [TorqueToYieldBoltSettings](./tommojproductions.modapi.attachable.torquetoyieldboltsettings.md)

## Fields

### **torqueAngle**

The torque angle of this bolt.

```csharp
public float torqueAngle;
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

### **TorqueToYieldBoltSettings()**

```csharp
public TorqueToYieldBoltSettings()
```

### **TorqueToYieldBoltSettings(TorqueToYieldBoltSettings)**

```csharp
public TorqueToYieldBoltSettings(TorqueToYieldBoltSettings s)
```

#### Parameters

`s` [TorqueToYieldBoltSettings](./tommojproductions.modapi.attachable.torquetoyieldboltsettings.md)<br>

## Methods

### **copy()**

```csharp
public TorqueToYieldBoltSettings copy()
```

#### Returns

[TorqueToYieldBoltSettings](./tommojproductions.modapi.attachable.torquetoyieldboltsettings.md)<br>

---

[`< Back`](./)
