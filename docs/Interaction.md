# Interaction

Namespace: TommoJProductions.ModApi.Interactions

Represents a base interaction.

```csharp
public abstract class Interaction : UnityEngine.MonoBehaviour
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./Interaction)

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

## Methods

### **use(Boolean)**

shows/hides the interaction text.

```csharp
public bool use(bool mouseOver)
```

#### Parameters

`mouseOver` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **use(String, Boolean)**

shows/hides the interaction text with an override for the text.

```csharp
public bool use(string interactionString, bool mouseOver)
```

#### Parameters

`interactionString` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

`mouseOver` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
