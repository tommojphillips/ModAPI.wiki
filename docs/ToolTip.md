# ToolTip

Namespace: TommoJProductions.ModApi

```csharp
public class ToolTip : UnityEngine.MonoBehaviour, UnityEngine.EventSystems.IPointerEnterHandler, UnityEngine.EventSystems.IEventSystemHandler, UnityEngine.EventSystems.IPointerExitHandler
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [ToolTip](./ToolTip)<br>
Implements IPointerEnterHandler, IEventSystemHandler, IPointerExitHandler

## Fields

### **tipWait**

```csharp
public float tipWait;
```

### **layer1Index**

```csharp
public int layer1Index;
```

### **layer2Index**

```csharp
public int layer2Index;
```

## Properties

### **useGUILayout**

```csharp
public bool useGUILayout { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **enabled**

```csharp
public bool enabled { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **isActiveAndEnabled**

```csharp
public bool isActiveAndEnabled { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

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

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **name**

```csharp
public string name { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **hideFlags**

```csharp
public HideFlags hideFlags { get; set; }
```

#### Property Value

HideFlags<br>

## Constructors

### **ToolTip()**

```csharp
public ToolTip()
```

## Methods

### **OnPointerEnter(PointerEventData)**

```csharp
public virtual void OnPointerEnter(PointerEventData eventData)
```

#### Parameters

`eventData` PointerEventData<br>

### **OnPointerExit(PointerEventData)**

```csharp
public virtual void OnPointerExit(PointerEventData eventData)
```

#### Parameters

`eventData` PointerEventData<br>
