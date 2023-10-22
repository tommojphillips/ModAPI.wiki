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
# Package

Namespace: TommoJProductions.ModApi.Attachable

Represents a package that can hold multiple parts. Can be unpacked.

```csharp
public abstract class Package
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Package](./tommojproductions.modapi.attachable.package.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Package](./tommojproductions.modapi.attachable.package)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Package](./tommojproductions.modapi.attachable.package.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Properties

### **packagePrefab**

The package prefab.

```csharp
public abstract GameObject packagePrefab { get; }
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

<<<<<<< HEAD
[PackageSettings](./tommojproductions.modapi.attachable.packagesettings.md)<br>
=======
<<<<<<< HEAD
[PackageSettings](./tommojproductions.modapi.attachable.packagesettings)<br>
=======
[PackageSettings](./tommojproductions.modapi.attachable.packagesettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

### **Package()**

Sets Package parameters to defaults.

```csharp
public Package()
```

### **Package(String)**

Sets Package parameters. Default position. (0, 0, 0) Haybed out back of house.

```csharp
public Package(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the package

### **Package(String, Vector3, Vector3, Vector3)**

Sets Package parameters.

```csharp
public Package(string name, Vector3 packagePosition, Vector3 packageRotation, Vector3 packageScale)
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

### **Package(PackageSettings)**

Sets Package parameters.

```csharp
public Package(PackageSettings packageSettings)
```

#### Parameters

<<<<<<< HEAD
`packageSettings` [PackageSettings](./tommojproductions.modapi.attachable.packagesettings.md)<br>
=======
<<<<<<< HEAD
`packageSettings` [PackageSettings](./tommojproductions.modapi.attachable.packagesettings)<br>
=======
`packageSettings` [PackageSettings](./tommojproductions.modapi.attachable.packagesettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Methods

### **createFunction()**

createPackage phase 2. Destroys all part rigidbodies. Waits until rigidbody is Destroyed, Deactivates part and sets the parts parent to the package.

```csharp
protected IEnumerator createFunction()
```

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>

### **spawnParts()**

The part spawn logic. enables the parts inside the package.

```csharp
protected void spawnParts()
```

### **createPackage(GameObject[])**

Creates a package with  within.

```csharp
public void createPackage(GameObject[] objects)
```

#### Parameters

`objects` GameObject[]<br>
the gameobjects to pack into the created box.

### **openPackage()**

Opens the package.

```csharp
public abstract void openPackage()
```
<<<<<<< HEAD
=======
<<<<<<< HEAD
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
