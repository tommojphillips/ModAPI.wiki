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
# AssemblyTypeJointSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents settings for assembly type, joint

```csharp
public class AssemblyTypeJointSettings
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AssemblyTypeJointSettings](./tommojproductions.modapi.attachable.assemblytypejointsettings.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AssemblyTypeJointSettings](./tommojproductions.modapi.attachable.assemblytypejointsettings)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AssemblyTypeJointSettings](./tommojproductions.modapi.attachable.assemblytypejointsettings.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **breakForce**

Represents the break force to break this joint. NOTE: unbreakable joints are [Single.PositiveInfinity](https://docs.microsoft.com/en-us/dotnet/api/system.single.positiveinfinity).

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

<<<<<<< HEAD
Represents the breakforce min limit. Relevant only to boltable parts that have the [AssemblyTypeJointSettings.boltTightnessEffectsBreakforce](./tommojproductions.modapi.attachable.assemblytypejointsettings.md#bolttightnesseffectsbreakforce) setting set to .
 Used as an inital  value so that the part being installed doesn't fall off before the player can tighten bolts. 
 This value must be high enough to support the part's weight but lower then [AssemblyTypeJointSettings.breakForce](./tommojproductions.modapi.attachable.assemblytypejointsettings.md#breakforce).
=======
<<<<<<< HEAD
Represents the breakforce min limit. Relevant only to boltable parts that have the [AssemblyTypeJointSettings.boltTightnessEffectsBreakforce](./tommojproductions.modapi.attachable.assemblytypejointsettings#bolttightnesseffectsbreakforce) setting set to .
 Used as an inital  value so that the part being installed doesn't fall off before the player can tighten bolts. 
 This value must be high enough to support the part's weight but lower then [AssemblyTypeJointSettings.breakForce](./tommojproductions.modapi.attachable.assemblytypejointsettings#breakforce).
=======
Represents the breakforce min limit. Relevant only to boltable parts that have the [AssemblyTypeJointSettings.boltTightnessEffectsBreakforce](./tommojproductions.modapi.attachable.assemblytypejointsettings.md#bolttightnesseffectsbreakforce) setting set to .
 Used as an inital  value so that the part being installed doesn't fall off before the player can tighten bolts. 
 This value must be high enough to support the part's weight but lower then [AssemblyTypeJointSettings.breakForce](./tommojproductions.modapi.attachable.assemblytypejointsettings.md#breakforce).
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public float breakForceMin { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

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

`breakForce` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **AssemblyTypeJointSettings(Single, Single, Boolean)**

Inits new joint settings class and assigns all class variables.

```csharp
public AssemblyTypeJointSettings(float breakForce, float breakForceMin, bool boltTightnessEffectsBreakForce)
```

#### Parameters

`breakForce` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

`breakForceMin` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

`boltTightnessEffectsBreakForce` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **AssemblyTypeJointSettings(AssemblyTypeJointSettings)**

Inits new joint settings class and assigns instance variables.

```csharp
public AssemblyTypeJointSettings(AssemblyTypeJointSettings atjs)
```

#### Parameters

<<<<<<< HEAD
`atjs` [AssemblyTypeJointSettings](./tommojproductions.modapi.attachable.assemblytypejointsettings.md)<br>
=======
<<<<<<< HEAD
`atjs` [AssemblyTypeJointSettings](./tommojproductions.modapi.attachable.assemblytypejointsettings)<br>
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
`atjs` [AssemblyTypeJointSettings](./tommojproductions.modapi.attachable.assemblytypejointsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
