[`< Back`](./)

---

# CollisionSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents the parts collision settings.

```csharp
public class CollisionSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [CollisionSettings](./tommojproductions.modapi.attachable.collisionsettings.md)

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

Provided colliders. used to set physic mat on initailizePart if [PartSettings.setPhysicsMaterialOnInitialisePart](./tommojproductions.modapi.attachable.partsettings.md#setphysicsmaterialoninitialisepart) is true.
 and [CollisionSettings.physicMaterialType](./tommojproductions.modapi.attachable.collisionsettings.md#physicmaterialtype) is set to .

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

`cs` [CollisionSettings](./tommojproductions.modapi.attachable.collisionsettings.md)<br>

---

[`< Back`](./)
