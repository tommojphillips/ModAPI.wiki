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
# BoltCallback

Namespace: TommoJProductions.ModApi.Attachable

Represents a callback for bolts.

```csharp
public class BoltCallback : UnityEngine.MonoBehaviour
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [BoltCallback](./tommojproductions.modapi.attachable.boltcallback.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [BoltCallback](./tommojproductions.modapi.attachable.boltcallback)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [BoltCallback](./tommojproductions.modapi.attachable.boltcallback.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Properties

### **bolt**

Represents the bolt that this callback is linked to.

```csharp
public Bolt bolt { get; internal set; }
```

#### Property Value

<<<<<<< HEAD
[Bolt](./tommojproductions.modapi.attachable.bolt.md)<br>
=======
<<<<<<< HEAD
[Bolt](./tommojproductions.modapi.attachable.bolt)<br>
=======
[Bolt](./tommojproductions.modapi.attachable.bolt.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **boltSize**

The bolt size for this callback.

```csharp
public BoltSize boltSize { get; internal set; }
```

#### Property Value

<<<<<<< HEAD
[BoltSize](./tommojproductions.modapi.attachable.boltsize.md)<br>
=======
<<<<<<< HEAD
[BoltSize](./tommojproductions.modapi.attachable.boltsize)<br>
=======
[BoltSize](./tommojproductions.modapi.attachable.boltsize.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **highlighted**



```csharp
public bool highlighted { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **boltCheck**

<<<<<<< HEAD
Represents the bolt check. checks if in the correct mode based on [BoltCallback.boltSize](./tommojproductions.modapi.attachable.boltcallback.md#boltsize) (if [BoltSize.hand](./tommojproductions.modapi.attachable.boltsize.md#hand) player would need to be in HandMode otherwise tool mode would be required) and that the player is holding the correct tool for the fastener.
=======
<<<<<<< HEAD
Represents the bolt check. checks if in the correct mode based on [BoltCallback.boltSize](./tommojproductions.modapi.attachable.boltcallback#boltsize) (if [BoltSize.hand](./tommojproductions.modapi.attachable.boltsize#hand) player would need to be in HandMode otherwise tool mode would be required) and that the player is holding the correct tool for the fastener.
=======
Represents the bolt check. checks if in the correct mode based on [BoltCallback.boltSize](./tommojproductions.modapi.attachable.boltcallback.md#boltsize) (if [BoltSize.hand](./tommojproductions.modapi.attachable.boltsize.md#hand) player would need to be in HandMode otherwise tool mode would be required) and that the player is holding the correct tool for the fastener.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public bool boltCheck { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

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

### **BoltCallback()**

```csharp
public BoltCallback()
```

## Methods

### **Awake()**

awake

```csharp
protected void Awake()
```

### **onBoltEnter()**

The bolt on enter logic

```csharp
protected internal void onBoltEnter()
```

### **onBoltExit()**

The bolt on exit logic

```csharp
protected internal void onBoltExit()
```

### **doBoltCheck()**

executes stock bolt check.

```csharp
protected bool doBoltCheck()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
returns true if player is holding correct tool for the bolt.

### **vaildate()**

vaildates this bolt callback

```csharp
protected void vaildate()
```

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>
throw an expection with a message describing the issues with the bolt callback.

### **highlight(Boolean)**

```csharp
public void highlight(bool highlight)
```

#### Parameters

`highlight` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Events

### **onMouseExit**

Represents the on bolt exit event.

```csharp
public event Action<BoltCallback> onMouseExit;
```

### **onMouseEnter**

Represents the on bolt enter event.

```csharp
public event Action<BoltCallback> onMouseEnter;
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
