# BaseBoltSettings

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class BaseBoltSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [BaseBoltSettings](./BaseBoltSettings)

## Fields

### **size**

```csharp
public BoltSize size;
```

### **customPrefab**

```csharp
public GameObject customPrefab;
```

## Constructors

### **BaseBoltSettings()**

default values

```csharp
public BaseBoltSettings()
```

### **BaseBoltSettings(BaseBoltSettings)**

inits new instance of bolt settings and copies instance values.

```csharp
public BaseBoltSettings(BaseBoltSettings s)
```

#### Parameters

`s` [BaseBoltSettings](./BaseBoltSettings)<br>
the instance of bolt settings to copy.

## Methods

### **copy()**

Copies field values to a new instance and returns.

```csharp
public BaseBoltSettings copy()
```

#### Returns

[BaseBoltSettings](./BaseBoltSettings)<br>
A new instance with the same values
