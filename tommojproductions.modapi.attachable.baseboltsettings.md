[`< Back`](./)

---

# BaseBoltSettings

Namespace: TommoJProductions.ModApi.Attachable

Represents base bolt settings eg =&gt; the size of the bolt.

```csharp
public class BaseBoltSettings
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [BaseBoltSettings](./tommojproductions.modapi.attachable.baseboltsettings.md)

## Fields

### **size**

Represents the tool size required to un/tighten this fastener.

```csharp
public BoltSize size;
```

### **customPrefab**

Represents the custom prefab to use. set this to the prefab you want the fastener to be. leave null if you want modapi to handle model creation.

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

`s` [BaseBoltSettings](./tommojproductions.modapi.attachable.baseboltsettings.md)<br>
the instance of bolt settings to copy.

## Methods

### **copy()**

Copies field values to a new instance and returns.

```csharp
public BaseBoltSettings copy()
```

#### Returns

[BaseBoltSettings](./tommojproductions.modapi.attachable.baseboltsettings.md)<br>
A new instance with the same values

---

[`< Back`](./)
