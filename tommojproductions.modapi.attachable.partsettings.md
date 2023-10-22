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
# PartSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents settings for the part class.

```csharp
public class PartSettings
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartSettings](./tommojproductions.modapi.attachable.partsettings.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartSettings](./tommojproductions.modapi.attachable.partsettings)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [PartSettings](./tommojproductions.modapi.attachable.partsettings.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **collisionSettings**

Represents the physic Material Settings.

```csharp
public CollisionSettings collisionSettings;
```

### **assembleType**

Represents the assemble type of the part.

```csharp
public AssembleType assembleType;
```

### **assemblyTypeJointSettings**

<<<<<<< HEAD
Represents '[AssembleType.joint](./tommojproductions.modapi.attachable.assembletype.md#joint)' settings.
=======
<<<<<<< HEAD
Represents '[AssembleType.joint](./tommojproductions.modapi.attachable.assembletype#joint)' settings.
=======
Represents '[AssembleType.joint](./tommojproductions.modapi.attachable.assembletype.md#joint)' settings.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public AssemblyTypeJointSettings assemblyTypeJointSettings;
```

### **installedPartToLayer**

Represents the layer to send a part that is installed

```csharp
public LayerMasks installedPartToLayer;
```

### **notInstalledPartToLayer**

Represents the layer to send a part that is not installed

```csharp
public LayerMasks notInstalledPartToLayer;
```

### **setPositionRotationOnInitialisePart**

<<<<<<< HEAD
Represents if [Part.initPart(PartSaveInfo, TriggerData, PartSettings, Bolt[])](./tommojproductions.modapi.attachable.part.md#initpartpartsaveinfo-triggerdata-partsettings-bolt) will set pos and rot of part if NOT installed.
=======
<<<<<<< HEAD
Represents if [Part.initPart(PartSaveInfo, TriggerData, PartSettings, Bolt[])](./tommojproductions.modapi.attachable.part#initpartpartsaveinfo-triggerdata-partsettings-bolt) will set pos and rot of part if NOT installed.
=======
Represents if [Part.initPart(PartSaveInfo, TriggerData, PartSettings, Bolt[])](./tommojproductions.modapi.attachable.part.md#initpartpartsaveinfo-triggerdata-partsettings-bolt) will set pos and rot of part if NOT installed.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public bool setPositionRotationOnInitialisePart;
```

### **setPhysicsMaterialOnInitialisePart**

Sets the parts colliders physics material if enabled.

```csharp
public bool setPhysicsMaterialOnInitialisePart;
```

### **disassembleCollider**

Represents the disassemble collider. collider must not be of IsTrigger. if null, logic uses Parts Gameobject to determine if part is being looked at. otherwise logic uses this collider to determine if part is being looked at.

```csharp
public Collider disassembleCollider;
```

### **assembleCollider**

Represents the assemble collider. collider must be of IsTrigger. if not null, logic uses this collider to determine if part is in trigger.

```csharp
public Collider assembleCollider;
```

### **installEitherDirection**

Represents whether this part can be installed by: 1.) (false) holding this part in one of its triggers. OR 2.) (true) if the trigger is a child of another part. you can hold the root part to install aswell.

```csharp
public bool installEitherDirection;
```

### **tightnessThreshold**

Represents the tightness threshold. (Range: 0.25f - 1f). at what percent of all bolt tightness does the part trigger disable. 0.25f = triggers will disable at 25% of total tightness. 1 = triggers will disable at 100% of total tightness (tightness == maxTightness)

```csharp
public float tightnessThreshold;
```

### **autoSave**

Represents if the part should autoSave.

```csharp
public bool autoSave;
```

## Constructors

### **PartSettings()**

Initializes a new instance of part settings.

```csharp
public PartSettings()
```

### **PartSettings(PartSettings)**

Initializes a new instance of part settings and sets all class fields to the provided settings instance, .

```csharp
public PartSettings(PartSettings s)
```

#### Parameters

<<<<<<< HEAD
`s` [PartSettings](./tommojproductions.modapi.attachable.partsettings.md)<br>
=======
<<<<<<< HEAD
`s` [PartSettings](./tommojproductions.modapi.attachable.partsettings)<br>
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The Setting instance to rep.

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
`s` [PartSettings](./tommojproductions.modapi.attachable.partsettings.md)<br>
The Setting instance to rep.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
