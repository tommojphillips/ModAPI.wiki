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
# PhysicsMatrixUI

Namespace: TommoJProductions.ModApi

Represents the Physics matrix UI

```csharp
public class PhysicsMatrixUI : UnityEngine.MonoBehaviour
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [PhysicsMatrixUI](./tommojproductions.modapi.physicsmatrixui.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [PhysicsMatrixUI](./tommojproductions.modapi.physicsmatrixui)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [PhysicsMatrixUI](./tommojproductions.modapi.physicsmatrixui.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Properties

### **xLine**

Represents the x line of toggles in a jaggered array.
 Rank 1 represents all layers (0 - 31). 
 Rank 2 represents all the toggles (UI Element) that are in the same layer (rank 1 index) and on the x axis.

```csharp
public static Toggle[][] xLine { get; }
```

#### Property Value

Toggle[][]<br>

### **yLine**

Represents the y line of toggles in a jaggered array.
 Rank 1 represents all layers (0 - 31). 
 Rank 2 represents all the toggles (UI Element) that are in the same layer (rank 1 index) and on the y axis.

```csharp
public static Toggle[][] yLine { get; }
```

#### Property Value

Toggle[][]<br>

### **useGUILayout**

```csharp
public bool useGUILayout { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **enabled**

```csharp
public bool enabled { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isActiveAndEnabled**

```csharp
public bool isActiveAndEnabled { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **transform**

```csharp
public Transform transform { get; }
```

#### Property Value

Transform<br>

### **gameObject**

```csharp
public GameObject gameObject { get; }
```

#### Property Value

GameObject<br>

### **tag**

```csharp
public string tag { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **name**

```csharp
public string name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **hideFlags**

```csharp
public HideFlags hideFlags { get; set; }
```

#### Property Value

HideFlags<br>

## Constructors

### **PhysicsMatrixUI()**

```csharp
public PhysicsMatrixUI()
```

## Methods

### **getLayerName(Int32)**

Gets the layers name, if the layer has no name, uses "Layer" appened by the layers index.

```csharp
public static string getLayerName(int layer)
```

#### Parameters

`layer` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The layer index to get the name. (0 - 31)

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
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
