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
# TriggerCallback

Namespace: TommoJProductions.ModApi.Attachable

Represents call back for triggers.

```csharp
public class TriggerCallback : UnityEngine.MonoBehaviour
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [TriggerCallback](./tommojproductions.modapi.attachable.triggercallback.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [TriggerCallback](./tommojproductions.modapi.attachable.triggercallback)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → Component → Behaviour → MonoBehaviour → [TriggerCallback](./tommojproductions.modapi.attachable.triggercallback.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **triggerData**

Represents The Trigger Data. any part can install onto a trigger with the same trigger data.

```csharp
public TriggerData triggerData;
```

## Properties

### **part**

Represents the part that is currently installed to this trigger. note null if no installed part.

```csharp
public Part part { get; }
```

#### Property Value

<<<<<<< HEAD
[Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
[Part](./tommojproductions.modapi.attachable.part)<br>
=======
[Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **trigger**

Represents the trigger that is instance is linked to.

```csharp
public Trigger trigger { get; internal set; }
```

#### Property Value

<<<<<<< HEAD
[Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
=======
<<<<<<< HEAD
[Trigger](./tommojproductions.modapi.attachable.trigger)<br>
=======
[Trigger](./tommojproductions.modapi.attachable.trigger.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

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

### **TriggerCallback()**

```csharp
public TriggerCallback()
```

## Methods

### **setPart(Part)**

```csharp
internal void setPart(Part part)
```

#### Parameters

<<<<<<< HEAD
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>

### **triggerCheck(Collider, Part&)**

checks all parts that have this trigger to see if  is a [Part](./tommojproductions.modapi.attachable.part) and that it can be installed to this trigger.
=======
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>

### **triggerCheck(Collider, Part&)**

checks all parts that have this trigger to see if  is a [Part](./tommojproductions.modapi.attachable.part.md) and that it can be installed to this trigger.
<<<<<<< HEAD
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
protected bool triggerCheck(Collider col, Part& part)
```

#### Parameters

`col` Collider<br>
The collider that was in the trigger.

<<<<<<< HEAD
`part` [Part&](./tommojproductions.modapi.attachable.part&.md)<br>
the [Part](./tommojproductions.modapi.attachable.part.md) that was in the trigger, null if  wasn't a [Part](./tommojproductions.modapi.attachable.part.md) or if the part can't be installed to this trigger.
=======
<<<<<<< HEAD
`part` [Part&](./tommojproductions.modapi.attachable.part&)<br>
the [Part](./tommojproductions.modapi.attachable.part) that was in the trigger, null if  wasn't a [Part](./tommojproductions.modapi.attachable.part) or if the part can't be installed to this trigger.
=======
`part` [Part&](./tommojproductions.modapi.attachable.part&.md)<br>
the [Part](./tommojproductions.modapi.attachable.part.md) that was in the trigger, null if  wasn't a [Part](./tommojproductions.modapi.attachable.part.md) or if the part can't be installed to this trigger.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **OnTriggerExit(Collider)**

Occurs when a collider exits this trigger.

```csharp
protected void OnTriggerExit(Collider collider)
```

#### Parameters

`collider` Collider<br>
the collider that invoked this

### **OnTriggerEnter(Collider)**

Occurs when a collider enters this trigger.

```csharp
protected void OnTriggerEnter(Collider collider)
```

#### Parameters

`collider` Collider<br>
the collider that invoked this

## Events

### **onTriggerExit**

Represents the on trigger exit event.

```csharp
public event Action<Part, Trigger> onTriggerExit;
```

### **onTriggerEnter**

Represents the on trigger enter event.

```csharp
public event Action<Part, Trigger> onTriggerEnter;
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
