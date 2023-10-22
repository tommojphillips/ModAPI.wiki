# BoltWithNutSettings

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class BoltWithNutSettings : BoltSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [BaseBoltSettings](./BaseBoltSettings) → [BoltSettings](./BoltSettings) → [BoltWithNutSettings](./BoltWithNutSettings)

## Fields

### **offset**

```csharp
public float offset;
```

### **nutSettings**

```csharp
public BaseBoltSettings nutSettings;
```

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

### **BoltWithNutSettings()**

Initializes new instance of b settings with default values.

```csharp
public BoltWithNutSettings()
```

### **BoltWithNutSettings(BoltWithNutSettings)**

inits new instance of bolt settings and copies instance values.

```csharp
public BoltWithNutSettings(BoltWithNutSettings s)
```

#### Parameters

`s` [BoltWithNutSettings](./BoltWithNutSettings)<br>
the instance of bolt settings to copy.

## Methods

### **copy()**

copies values to new instance and returns.

```csharp
public BoltWithNutSettings copy()
```

#### Returns

[BoltWithNutSettings](./BoltWithNutSettings)<br>
