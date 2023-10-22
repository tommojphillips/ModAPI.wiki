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
# InteractionRaycast

Namespace: TommoJProductions.ModApi.Interactions

<<<<<<< HEAD
Represents an interaction by raycast. []. Interaction functions are called when the player is looking at a gameobject with an [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast.md). 
=======
<<<<<<< HEAD
Represents an interaction by raycast. []. Interaction functions are called when the player is looking at a gameobject with an [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast). 
=======
Represents an interaction by raycast. []. Interaction functions are called when the player is looking at a gameobject with an [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast.md). 
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
 Only runs logic when the player is looking at it, otherwise nothing is executed. Helps prevent lot of unity runtime update calls.

```csharp
public abstract class InteractionRaycast : Interaction
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./tommojproductions.modapi.interactions.interaction.md) → [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./tommojproductions.modapi.interactions.interaction) → [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./tommojproductions.modapi.interactions.interaction.md) → [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Properties

### **interactionString**

Represents the string to use.

```csharp
public string interactionString { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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
