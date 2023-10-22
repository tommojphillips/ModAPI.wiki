# Package

Namespace: TommoJProductions.ModApi.Attachable

Represents a package that can hold multiple parts. Can be unpacked.

```csharp
public abstract class Package
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Package](./Package)

## Properties

### **packagePrefab**

The package prefab.

```csharp
public abstract virtual GameObject packagePrefab { get; }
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

[PackageSettings](./PackageSettings)<br>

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

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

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

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The name of the package

### **Package(String, Vector3, Vector3, Vector3)**

Sets Package parameters.

```csharp
public Package(string name, Vector3 packagePosition, Vector3 packageRotation, Vector3 packageScale)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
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

`packageSettings` [PackageSettings](./PackageSettings)<br>

## Methods

### **createFunction()**

createPackage phase 2. Destroys all part rigidbodies. Waits until rigidbody is Destroyed, Deactivates part and sets the parts parent to the package.

```csharp
protected virtual IEnumerator createFunction()
```

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/IEnumerator)<br>

### **spawnParts()**

The part spawn logic. enables the parts inside the package.

```csharp
protected virtual void spawnParts()
```

### **createPackage(GameObject[])**

Creates a package with  within.

```csharp
public virtual void createPackage(GameObject[] objects)
```

#### Parameters

`objects` GameObject[]<br>
the gameobjects to pack into the created box.

### **openPackage()**

Opens the package.

```csharp
public abstract virtual void openPackage()
```
