# InteractionRaycast

Namespace: TommoJProductions.ModApi.Interactions

```csharp
public abstract class InteractionRaycast : Interaction
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./Interaction) → [InteractionRaycast](./InteractionRaycast)

## Properties

### **interactionString**

```csharp
public string interactionString { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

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

## Methods

### **onInteractionEnter()**

Invokes on interaction enter.

```csharp
public void onInteractionEnter()
```

### **onInteractionUpdate()**

Invokes on interaction update.

```csharp
public void onInteractionUpdate()
```

### **onInteractionExit()**

Invokes on interaction exit.

```csharp
public void onInteractionExit()
```

### **OnDisable()**

Unity runtime on disable.

```csharp
public void OnDisable()
```
