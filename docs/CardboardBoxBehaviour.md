# CardboardBoxBehaviour

Namespace: TommoJProductions.ModApi.Attachable

Represents the cardboard box package behaviour.

```csharp
public class CardboardBoxBehaviour : TommoJProductions.ModApi.Interactions.InteractionRaycast
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./Interaction) → [InteractionRaycast](./InteractionRaycast) → [CardboardBoxBehaviour](./CardboardBoxBehaviour)

## Fields

### **cardboardBox**

The package.

```csharp
public CardboardBox cardboardBox;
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

### **CardboardBoxBehaviour()**

```csharp
public CardboardBoxBehaviour()
```

## Methods

### **onInteractionUpdate()**

Occurs when the player is looking at this interaction every update.

```csharp
public virtual void onInteractionUpdate()
```

### **onInteractionExit()**

Occurs when the player was looking at this interaction then exited.

```csharp
public virtual void onInteractionExit()
```
