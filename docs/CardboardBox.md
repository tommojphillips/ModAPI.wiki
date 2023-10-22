# CardboardBox

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class CardboardBox : Package
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Package](./Package) → [CardboardBox](./CardboardBox)

## Properties

### **opened**

```csharp
public bool opened { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **foldingBox**

```csharp
public GameObject foldingBox { get; }
```

#### Property Value

GameObject<br>

### **sheets**

```csharp
public Transform sheets { get; }
```

#### Property Value

Transform<br>

### **behaviour**

```csharp
public CardboardBoxBehaviour behaviour { get; }
```

#### Property Value

[CardboardBoxBehaviour](./CardboardBoxBehaviour)<br>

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

### **CardboardBox()**

Sets Package parameters to defaults.

```csharp
public CardboardBox()
```

### **CardboardBox(String)**

Sets Package parameters. Default position. (0, 0, 0) Haybed out back of house.

```csharp
public CardboardBox(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The name of the package

### **CardboardBox(String, Vector3, Vector3, Vector3)**

Sets Package parameters.

```csharp
public CardboardBox(string name, Vector3 packagePosition, Vector3 packageRotation, Vector3 packageScale)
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

### **CardboardBox(PackageSettings)**

Sets Package parameters.

```csharp
public CardboardBox(PackageSettings packageSettings)
```

#### Parameters

`packageSettings` [PackageSettings](./PackageSettings)<br>

## Methods

### **sheetVanish()**

Waits then picks a random child and destorys it. Repeats until there arent anymore sheets.

```csharp
protected IEnumerator sheetVanish()
```

#### Returns

[IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/IEnumerator)<br>
USAGE: StartCoroutine()

### **openPackage()**

Opens the cardboard box.

```csharp
public void openPackage()
```

### **createPackage(GameObject[])**

Creates the cardboard box.

```csharp
public void createPackage(GameObject[] objects)
```

#### Parameters

`objects` GameObject[]<br>
