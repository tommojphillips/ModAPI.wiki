# BoltCallback

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class BoltCallback : UnityEngine.MonoBehaviour
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → Component → Behaviour → MonoBehaviour → [BoltCallback](./BoltCallback)

## Properties

### **bolt**

```csharp
public Bolt bolt { get; internal set; }
```

#### Property Value

[Bolt](./Bolt)<br>

### **boltSize**

```csharp
public BoltSize boltSize { get; internal set; }
```

#### Property Value

[BoltSize](./BoltSize)<br>

### **highlighted**

```csharp
public bool highlighted { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **boltCheck**

```csharp
public bool boltCheck { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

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

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
returns true if player is holding correct tool for the bolt.

### **vaildate()**

vaildates this bolt callback

```csharp
protected void vaildate()
```

#### Exceptions

[Exception](https://docs.microsoft.com/en-us/dotnet/api/Exception)<br>
throw an expection with a message describing the issues with the bolt callback.

### **highlight(Boolean)**

```csharp
public void highlight(bool highlight)
```

#### Parameters

`highlight` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

## Events

### **onMouseExit**

```csharp
public event Action<BoltCallback> onMouseExit;
```

### **onMouseEnter**

```csharp
public event Action<BoltCallback> onMouseEnter;
```
