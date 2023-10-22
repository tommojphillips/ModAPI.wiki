# AssemblyTypeJointSettings

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class AssemblyTypeJointSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [AssemblyTypeJointSettings](./AssemblyTypeJointSettings)

## Fields

### **breakForce**

```csharp
public float breakForce;
```

### **boltTightnessEffectsBreakforce**

```csharp
public bool boltTightnessEffectsBreakforce;
```

## Properties

### **breakForceMin**

```csharp
public float breakForceMin { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

## Constructors

### **AssemblyTypeJointSettings()**

Inits new joint settings class with default values

```csharp
public AssemblyTypeJointSettings()
```

### **AssemblyTypeJointSettings(Single)**

Inits new joint settings class and assigns class variables.

```csharp
public AssemblyTypeJointSettings(float breakForce)
```

#### Parameters

`breakForce` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **AssemblyTypeJointSettings(Single, Single, Boolean)**

Inits new joint settings class and assigns all class variables.

```csharp
public AssemblyTypeJointSettings(float breakForce, float breakForceMin, bool boltTightnessEffectsBreakForce)
```

#### Parameters

`breakForce` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

`breakForceMin` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

`boltTightnessEffectsBreakForce` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **AssemblyTypeJointSettings(AssemblyTypeJointSettings)**

Inits new joint settings class and assigns instance variables.

```csharp
public AssemblyTypeJointSettings(AssemblyTypeJointSettings atjs)
```

#### Parameters

`atjs` [AssemblyTypeJointSettings](./AssemblyTypeJointSettings)<br>
