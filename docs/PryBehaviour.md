# PryBehaviour

Namespace: TommoJProductions.ModApi.Attachable

Represents the crate pry behaviour.

```csharp
public class PryBehaviour : TommoJProductions.ModApi.Interactions.InteractionRaycast
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./Interaction) → [InteractionRaycast](./InteractionRaycast) → [PryBehaviour](./PryBehaviour)

## Fields

### **crate**

The crate package.

```csharp
public Crate crate;
```

### **panelIndex**

The panel index (0 - 5)

```csharp
public int panelIndex;
```

### **index**

The pry interaction index (0 - 3)

```csharp
public int index;
```

## Properties

### **interactionString**

Represents the string to use.

```csharp
public virtual string interactionString { get; }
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

## Constructors

### **PryBehaviour()**

```csharp
public PryBehaviour()
```

## Methods

### **onInteractionEnter()**

```csharp
public virtual void onInteractionEnter()
```

### **onInteractionUpdate()**

```csharp
public virtual void onInteractionUpdate()
```

### **onInteractionExit()**

```csharp
public virtual void onInteractionExit()
```
