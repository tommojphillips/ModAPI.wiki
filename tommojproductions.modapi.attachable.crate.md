[`< Back`](./)

---

# Crate

Namespace: TommoJProductions.ModApi.Attachable

Represents The Crate ([Package](./tommojproductions.modapi.attachable.package.md)). Can hold multiple parts. Can be unpacked. Use the Digging Bar to pry open the crate!

```csharp
public class Crate : Package
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Package](./tommojproductions.modapi.attachable.package.md) → [Crate](./tommojproductions.modapi.attachable.crate.md)

## Fields

### **behaviour**



```csharp
public PryBehaviour behaviour;
```

## Properties

### **packagePrefab**

The wooden crate prefab.

```csharp
public GameObject packagePrefab { get; }
```

#### Property Value

GameObject<br>

### **packedObjects**

All the parts inside the package.

```csharp
public GameObject[] packedObjects { get; }
```

#### Property Value

GameObject[]<br>

### **package**

The package gameobject. The carboard box.

```csharp
public GameObject package { get; }
```

#### Property Value

GameObject<br>

### **model**

The packages model.

```csharp
public GameObject model { get; }
```

#### Property Value

GameObject<br>

### **settings**

The package settings. pos, rot, size, part pos, rot.

```csharp
public PackageSettings settings { get; }
```

#### Property Value

[PackageSettings](./tommojproductions.modapi.attachable.packagesettings.md)<br>

### **packageRigidBody**

The packages rigidbody.

```csharp
public Rigidbody packageRigidBody { get; }
```

#### Property Value

Rigidbody<br>

### **packageMass**

The total calculated mass of the package.

```csharp
public float packageMass { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

## Constructors

### **Crate()**

Sets Package parameters to defaults.

```csharp
public Crate()
```

### **Crate(String)**

Sets Package parameters. Default position. (0, 0, 0) Haybed out back of house.

```csharp
public Crate(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the package

### **Crate(String, Vector3, Vector3, Vector3)**

Sets Package parameters.

```csharp
public Crate(string name, Vector3 packagePosition, Vector3 packageRotation, Vector3 packageScale)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the package

`packagePosition` Vector3<br>
The package spawn position.

`packageRotation` Vector3<br>
The package spawn rotation

`packageScale` Vector3<br>
The package scale.

### **Crate(PackageSettings)**

Sets Package parameters.

```csharp
public Crate(PackageSettings packageSettings)
```

#### Parameters

`packageSettings` [PackageSettings](./tommojproductions.modapi.attachable.packagesettings.md)<br>

## Methods

### **openPackage()**

Opens the package.

```csharp
public void openPackage()
```

### **createPackage(GameObject[])**

Creates the wooden crate.

```csharp
public void createPackage(GameObject[] objects)
```

#### Parameters

`objects` GameObject[]<br>
The gameobjects to pack inside.

---

[`< Back`](./)
