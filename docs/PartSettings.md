# PartSettings

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class PartSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [PartSettings](./PartSettings)

## Fields

### **disassembleCollider**

```csharp
public Collider disassembleCollider;
```

### **collisionSettings**

```csharp
public CollisionSettings collisionSettings;
```

### **assembleType**

```csharp
public AssembleType assembleType;
```

### **assemblyTypeJointSettings**

```csharp
public AssemblyTypeJointSettings assemblyTypeJointSettings;
```

### **installedPartToLayer**

```csharp
public LayerMasks installedPartToLayer;
```

### **notInstalledPartToLayer**

```csharp
public LayerMasks notInstalledPartToLayer;
```

### **setPositionRotationOnInitialisePart**

```csharp
public bool setPositionRotationOnInitialisePart;
```

### **setPhysicsMaterialOnInitialisePart**

```csharp
public bool setPhysicsMaterialOnInitialisePart;
```

### **assembleCollider**

```csharp
public Collider assembleCollider;
```

### **installEitherDirection**

```csharp
public bool installEitherDirection;
```

### **tightnessThreshold**

```csharp
public float tightnessThreshold;
```

### **autoSave**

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

`s` [PartSettings](./PartSettings)<br>
The Setting instance to rep.
