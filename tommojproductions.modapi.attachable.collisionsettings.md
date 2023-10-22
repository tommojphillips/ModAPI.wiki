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
# CollisionSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents the parts collision settings.

```csharp
public class CollisionSettings
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [CollisionSettings](./tommojproductions.modapi.attachable.collisionsettings.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [CollisionSettings](./tommojproductions.modapi.attachable.collisionsettings)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [CollisionSettings](./tommojproductions.modapi.attachable.collisionsettings.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **installedCollisionDetectionMode**

Represents the collision detection mode on installed parts.

```csharp
public CollisionDetectionMode installedCollisionDetectionMode;
```

### **notInstalledCollisionDetectionMode**

Represents the collision detection mode on not installed parts. (pickable items)

```csharp
public CollisionDetectionMode notInstalledCollisionDetectionMode;
```

### **physicMaterial**

Represents the physic material.

```csharp
public PhysicMaterial physicMaterial;
```

### **physicMaterialType**

Represents the current physic material type setting.

```csharp
public PhysicMaterialType physicMaterialType;
```

### **providedColliders**

<<<<<<< HEAD
Provided colliders. used to set physic mat on initailizePart if [PartSettings.setPhysicsMaterialOnInitialisePart](./tommojproductions.modapi.attachable.partsettings.md#setphysicsmaterialoninitialisepart) is true.
 and [CollisionSettings.physicMaterialType](./tommojproductions.modapi.attachable.collisionsettings.md#physicmaterialtype) is set to .
=======
<<<<<<< HEAD
Provided colliders. used to set physic mat on initailizePart if [PartSettings.setPhysicsMaterialOnInitialisePart](./tommojproductions.modapi.attachable.partsettings#setphysicsmaterialoninitialisepart) is true.
 and [CollisionSettings.physicMaterialType](./tommojproductions.modapi.attachable.collisionsettings#physicmaterialtype) is set to .
=======
Provided colliders. used to set physic mat on initailizePart if [PartSettings.setPhysicsMaterialOnInitialisePart](./tommojproductions.modapi.attachable.partsettings.md#setphysicsmaterialoninitialisepart) is true.
 and [CollisionSettings.physicMaterialType](./tommojproductions.modapi.attachable.collisionsettings.md#physicmaterialtype) is set to .
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public Collider[] providedColliders;
```

### **defaultPhysicMaterial**

Represents the default part physic material.

```csharp
public static PhysicMaterial defaultPhysicMaterial;
```

## Constructors

### **CollisionSettings()**

Inits new isntance

```csharp
public CollisionSettings()
```

### **CollisionSettings(CollisionSettings)**

inits new instacne and assigns instance variables.

```csharp
public CollisionSettings(CollisionSettings cs)
```

#### Parameters

<<<<<<< HEAD
`cs` [CollisionSettings](./tommojproductions.modapi.attachable.collisionsettings.md)<br>
=======
<<<<<<< HEAD
`cs` [CollisionSettings](./tommojproductions.modapi.attachable.collisionsettings)<br>
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
`cs` [CollisionSettings](./tommojproductions.modapi.attachable.collisionsettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
