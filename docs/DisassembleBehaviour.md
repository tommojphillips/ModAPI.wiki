# DisassembleBehaviour

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class DisassembleBehaviour : TommoJProductions.ModApi.Interactions.InteractionRaycast
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [Interaction](./Interaction) → [InteractionRaycast](./InteractionRaycast) → [DisassembleBehaviour](./DisassembleBehaviour)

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

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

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

### **DisassembleBehaviour()**

```csharp
public DisassembleBehaviour()
```

## Methods

### **OnDisable()**

unityruntime on disable.

```csharp
public virtual void OnDisable()
```

### **onInteractionUpdate()**

Occurs when the player looks at this interaction.

```csharp
public virtual void onInteractionUpdate()
```

### **onInteractionExit()**

Occurs when the player was looking at this interaction but now isnt.

```csharp
public virtual void onInteractionExit()
```

### **colliderCheck()**

Checks if the player is looking at a collider. (eg =&gt; parts collider). used for disassemble logic.
 if [PartSettings.disassembleCollider](./PartSettings#disassemblecollider) does not equal , uses that collider, otherwise uses the parts collider.

```csharp
protected virtual bool colliderCheck()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
