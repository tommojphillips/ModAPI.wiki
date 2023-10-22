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
# Crate

Namespace: TommoJProductions.ModApi.Attachable

<<<<<<< HEAD
Represents The Crate ([Package](./tommojproductions.modapi.attachable.package.md)). Can hold multiple parts. Can be unpacked. Use the Digging Bar to pry open the crate!
=======
<<<<<<< HEAD
Represents The Crate ([Package](./tommojproductions.modapi.attachable.package)). Can hold multiple parts. Can be unpacked. Use the Digging Bar to pry open the crate!
=======
Represents The Crate ([Package](./tommojproductions.modapi.attachable.package.md)). Can hold multiple parts. Can be unpacked. Use the Digging Bar to pry open the crate!
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public class Crate : Package
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Package](./tommojproductions.modapi.attachable.package.md) → [Crate](./tommojproductions.modapi.attachable.crate.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Package](./tommojproductions.modapi.attachable.package) → [Crate](./tommojproductions.modapi.attachable.crate)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Package](./tommojproductions.modapi.attachable.package.md) → [Crate](./tommojproductions.modapi.attachable.crate.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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
