[`< Back`](./)

---

# DevMode

Namespace: TommoJProductions.ModApi

Represents debug behaviour for mod api.

```csharp
public class DevMode : UnityEngine.MonoBehaviour
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [DevMode](./tommojproductions.modapi.devmode.md)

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

### **DevMode()**

```csharp
public DevMode()
```

## Methods

### **setInspectionPart(Part)**

```csharp
internal void setInspectionPart(Part part)
```

#### Parameters

`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **setInspectionBolt(Bolt)**

```csharp
internal void setInspectionBolt(Bolt bolt)
```

#### Parameters

`bolt` [Bolt](./tommojproductions.modapi.attachable.bolt.md)<br>

---

[`< Back`](./)
