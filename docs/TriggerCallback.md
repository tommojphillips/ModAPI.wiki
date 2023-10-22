# TriggerCallback

Namespace: TommoJProductions.ModApi.Attachable

Represents call back for triggers.

```csharp
public class TriggerCallback : UnityEngine.MonoBehaviour
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [TriggerCallback](./TriggerCallback)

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

[Part](./Part)<br>

### **trigger**

Represents the trigger that is instance is linked to.

```csharp
public Trigger trigger { get; internal set; }
```

#### Property Value

[Trigger](./Trigger)<br>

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

`part` [Part](./Part)<br>

### **triggerCheck(Collider, Part&)**

checks all parts that have this trigger to see if  is a [Part](./Part) and that it can be installed to this trigger.

```csharp
protected virtual bool triggerCheck(Collider col, Part& part)
```

#### Parameters

`col` Collider<br>
The collider that was in the trigger.

`part` [Part&](./Part&)<br>
the [Part](./Part) that was in the trigger, null if  wasn't a [Part](./Part) or if the part can't be installed to this trigger.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **OnTriggerExit(Collider)**

Occurs when a collider exits this trigger.

```csharp
protected virtual void OnTriggerExit(Collider collider)
```

#### Parameters

`collider` Collider<br>
the collider that invoked this

### **OnTriggerEnter(Collider)**

Occurs when a collider enters this trigger.

```csharp
protected virtual void OnTriggerEnter(Collider collider)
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
