# Crate

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class Crate : Package
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Package](./Package) → [Crate](./Crate)

## Fields

### **behaviour**

```csharp
public PryBehaviour behaviour;
```

## Properties

### **packagePrefab**

```csharp
public GameObject packagePrefab { get; }
```

#### Property Value

GameObject<br>

### **packedObjects**

```csharp
public GameObject[] packedObjects { get; }
```

#### Property Value

GameObject[]<br>

### **package**

```csharp
public GameObject package { get; }
```

#### Property Value

GameObject<br>

### **model**

```csharp
public GameObject model { get; }
```

#### Property Value

GameObject<br>

### **settings**

```csharp
public PackageSettings settings { get; }
```

#### Property Value

[PackageSettings](./PackageSettings)<br>

### **packageRigidBody**

```csharp
public Rigidbody packageRigidBody { get; }
```

#### Property Value

Rigidbody<br>

### **packageMass**

```csharp
public float packageMass { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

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

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The name of the package

### **Crate(String, Vector3, Vector3, Vector3)**

Sets Package parameters.

```csharp
public Crate(string name, Vector3 packagePosition, Vector3 packageRotation, Vector3 packageScale)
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

### **Crate(PackageSettings)**

Sets Package parameters.

```csharp
public Crate(PackageSettings packageSettings)
```

#### Parameters

`packageSettings` [PackageSettings](./PackageSettings)<br>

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
