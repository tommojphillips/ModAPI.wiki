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
# TriggerSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents settings for Triggers.

```csharp
public class TriggerSettings
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **triggerID**

The name of the Trigger.

```csharp
public string triggerID;
```

### **triggerData**

The Data type for this trigger. Parts with the same Data type will be installable.

```csharp
public TriggerData triggerData;
```

### **triggerPosition**

The Triggers Position. (local space to parent)

```csharp
public Vector3 triggerPosition;
```

### **triggerEuler**

The Triggers Rotation. (local space to parent)

```csharp
public Vector3 triggerEuler;
```

### **triggerRadius**

The Triggers Size. (Trigger Collider)

```csharp
public float triggerRadius;
```

### **pivotPosition**

The Install point Position. (local space to parent)

```csharp
public Vector3 pivotPosition;
```

### **pivotEuler**

The Install point Rotation. (local space to parent)

```csharp
public Vector3 pivotEuler;
```

### **useTriggerTransformData**

<<<<<<< HEAD
If , [TriggerSettings.triggerPosition](./tommojproductions.modapi.attachable.triggersettings.md#triggerposition) and [TriggerSettings.triggerEuler](./tommojproductions.modapi.attachable.triggersettings.md#triggereuler) will be used in place of [TriggerSettings.pivotPosition](./tommojproductions.modapi.attachable.triggersettings.md#pivotposition) and [TriggerSettings.pivotEuler](./tommojproductions.modapi.attachable.triggersettings.md#pivoteuler). 
=======
<<<<<<< HEAD
If , [TriggerSettings.triggerPosition](./tommojproductions.modapi.attachable.triggersettings#triggerposition) and [TriggerSettings.triggerEuler](./tommojproductions.modapi.attachable.triggersettings#triggereuler) will be used in place of [TriggerSettings.pivotPosition](./tommojproductions.modapi.attachable.triggersettings#pivotposition) and [TriggerSettings.pivotEuler](./tommojproductions.modapi.attachable.triggersettings#pivoteuler). 
=======
If , [TriggerSettings.triggerPosition](./tommojproductions.modapi.attachable.triggersettings.md#triggerposition) and [TriggerSettings.triggerEuler](./tommojproductions.modapi.attachable.triggersettings.md#triggereuler) will be used in place of [TriggerSettings.pivotPosition](./tommojproductions.modapi.attachable.triggersettings.md#pivotposition) and [TriggerSettings.pivotEuler](./tommojproductions.modapi.attachable.triggersettings.md#pivoteuler). 
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
 To position where the part will be when installed.

```csharp
public bool useTriggerTransformData;
```

## Constructors

### **TriggerSettings()**

Initializes a new instance of trigger settings with default values.

```csharp
public TriggerSettings()
```

### **TriggerSettings(TriggerSettings)**

Initializes a new instance of trigger settings and sets all class fields to the provided settings instance, .

```csharp
public TriggerSettings(TriggerSettings s)
```

#### Parameters

<<<<<<< HEAD
`s` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>
=======
<<<<<<< HEAD
`s` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings)<br>
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The Setting instance to replicate.

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
`s` [TriggerSettings](./tommojproductions.modapi.attachable.triggersettings.md)<br>
The Setting instance to replicate.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
