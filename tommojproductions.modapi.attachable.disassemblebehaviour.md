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
# DisassembleBehaviour

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class DisassembleBehaviour : TommoJProductions.ModApi.Interactions.InteractionRaycast
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./tommojproductions.modapi.interactions.interaction.md) → [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast.md) → [DisassembleBehaviour](./tommojproductions.modapi.attachable.disassemblebehaviour.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./tommojproductions.modapi.interactions.interaction) → [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast) → [DisassembleBehaviour](./tommojproductions.modapi.attachable.disassemblebehaviour)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./tommojproductions.modapi.interactions.interaction.md) → [InteractionRaycast](./tommojproductions.modapi.interactions.interactionraycast.md) → [DisassembleBehaviour](./tommojproductions.modapi.attachable.disassemblebehaviour.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **part**

```csharp
public Part part;
```

## Properties

### **guiCheck**

Represents the gui check.

```csharp
public static bool guiCheck { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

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

## Constructors

### **DisassembleBehaviour()**

```csharp
public DisassembleBehaviour()
```

## Methods

### **OnDisable()**

unityruntime on disable.

```csharp
public void OnDisable()
```

### **onInteractionUpdate()**

Occurs when the player looks at this interaction.

```csharp
public void onInteractionUpdate()
```

### **onInteractionExit()**

Occurs when the player was looking at this interaction but now isnt.

```csharp
public void onInteractionExit()
```

### **colliderCheck()**

Checks if the player is looking at a collider. (eg =&gt; parts collider). used for disassemble logic.
<<<<<<< HEAD
 if [PartSettings.disassembleCollider](./tommojproductions.modapi.attachable.partsettings.md#disassemblecollider) does not equal , uses that collider, otherwise uses the parts collider.
=======
<<<<<<< HEAD
 if [PartSettings.disassembleCollider](./tommojproductions.modapi.attachable.partsettings#disassemblecollider) does not equal , uses that collider, otherwise uses the parts collider.
=======
 if [PartSettings.disassembleCollider](./tommojproductions.modapi.attachable.partsettings.md#disassemblecollider) does not equal , uses that collider, otherwise uses the parts collider.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
protected bool colliderCheck()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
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
