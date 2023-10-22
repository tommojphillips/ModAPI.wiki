# BoltSettings

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class BoltSettings : BaseBoltSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [BaseBoltSettings](./BaseBoltSettings) → [BoltSettings](./BoltSettings)

## Fields

### **name**

```csharp
public string name;
```

### **type**

```csharp
public BoltType type;
```

### **canUseRachet**

```csharp
public bool canUseRachet;
```

### **posStep**

```csharp
public float posStep;
```

### **rotStep**

```csharp
public float rotStep;
```

### **posDirection**

```csharp
public Vector3 posDirection;
```

### **rotDirection**

```csharp
public Vector3 rotDirection;
```

### **highlightWhenActive**

```csharp
public bool highlightWhenActive;
```

### **activeWhenUninstalled**

```csharp
public bool activeWhenUninstalled;
```

### **size**

```csharp
public BoltSize size;
```

### **customPrefab**

```csharp
public GameObject customPrefab;
```

## Constructors

### **BoltSettings()**

Initializes new instance of b settings with default values.

```csharp
public BoltSettings()
```

### **BoltSettings(BoltSettings)**

inits new instance of bolt settings and copies instance values.

```csharp
public BoltSettings(BoltSettings s)
```

#### Parameters

`s` [BoltSettings](./BoltSettings)<br>
the instance of bolt settings to copy.

## Methods

### **copy()**

Copies field values to a new instance and returns.

```csharp
public BoltSettings copy()
```

#### Returns

[BoltSettings](./BoltSettings)<br>
A new instance with the same values
