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
# ToolTipManager

Namespace: TommoJProductions.ModApi

```csharp
public class ToolTipManager : UnityEngine.MonoBehaviour
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [ToolTipManager](./tommojproductions.modapi.tooltipmanager.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [ToolTipManager](./tommojproductions.modapi.tooltipmanager)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [ToolTipManager](./tommojproductions.modapi.tooltipmanager.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Properties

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

### **ToolTipManager()**

```csharp
public ToolTipManager()
```

## Methods

### **invokePreHover(Int32, Int32)**

Invokes the on mouse hover event.

```csharp
public static void invokePreHover(int layer1Index, int layer2Index)
```

#### Parameters

`layer1Index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The layer 1 index.

`layer2Index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The layer 2 index.

### **invokePostHover(Int32, Int32)**

Invokes the on mouse hover event.

```csharp
public static void invokePostHover(int layer1Index, int layer2Index)
```

#### Parameters

`layer1Index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The layer 1 index.

`layer2Index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The layer 2 index.

### **invokeExit()**

Invokes the on mouse exit event.

```csharp
public static void invokeExit()
```

## Events

### **OnMousePostHover**

```csharp
public static event Action<int, int> OnMousePostHover;
```

### **OnMousePreHover**

```csharp
public static event Action<int, int> OnMousePreHover;
```

### **OnMouseExit**

```csharp
public static event Action OnMouseExit;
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
