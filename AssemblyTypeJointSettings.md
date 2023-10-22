# AssemblyTypeJointSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents settings for assembly type, joint

```csharp
public class AssemblyTypeJointSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [AssemblyTypeJointSettings](./AssemblyTypeJointSettings.md)

## Fields

### **breakForce**

Represents the break force to break this joint. NOTE: unbreakable joints are [Single.PositiveInfinity](https://docs.microsoft.com/en-us/dotnet/api/Single.positiveinfinity).

```csharp
public float breakForce;
```

### **boltTightnessEffectsBreakforce**

represents if the bolts tightness effects the joints breakforce.

```csharp
public bool boltTightnessEffectsBreakforce;
```

## Properties

### **breakForceMin**

Represents the breakforce min limit. Relevant only to boltable parts that have the [AssemblyTypeJointSettings.boltTightnessEffectsBreakforce](./AssemblyTypeJointSettings.md#bolttightnesseffectsbreakforce) setting set to .
 Used as an inital  value so that the part being installed doesn't fall off before the player can tighten bolts. 
 This value must be high enough to support the part's weight but lower then [AssemblyTypeJointSettings.breakForce](./AssemblyTypeJointSettings.md#breakforce).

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

`atjs` [AssemblyTypeJointSettings](./AssemblyTypeJointSettings.md)<br>
