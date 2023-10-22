# TriggerSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents settings for Triggers.

```csharp
public class TriggerSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [TriggerSettings](./TriggerSettings.md)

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

If , [TriggerSettings.triggerPosition](./TriggerSettings.md#triggerposition) and [TriggerSettings.triggerEuler](./TriggerSettings.md#triggereuler) will be used in place of [TriggerSettings.pivotPosition](./TriggerSettings.md#pivotposition) and [TriggerSettings.pivotEuler](./TriggerSettings.md#pivoteuler). 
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

`s` [TriggerSettings](./TriggerSettings.md)<br>
The Setting instance to replicate.
