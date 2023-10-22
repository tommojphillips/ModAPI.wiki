[`< Back`](./)

---

# TriggerData

Namespace: TommoJProductions.ModApi.Attachable

. Parts ([Part.triggerData](./tommojproductions.modapi.attachable.part.md#triggerdata)) can be installed to triggers ([TriggerCallback.triggerData](./tommojproductions.modapi.attachable.triggercallback.md#triggerdata)) that have the same [TriggerData](./tommojproductions.modapi.attachable.triggerdata.md).

```csharp
public class TriggerData : UnityEngine.ScriptableObject
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → Object → ScriptableObject → [TriggerData](./tommojproductions.modapi.attachable.triggerdata.md)

## Properties

### **id**

Represents the ID of this TriggerData.

```csharp
public string id { get; }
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

### **TriggerData()**

```csharp
public TriggerData()
```

## Methods

### **createTriggerData(String)**

Creates a new instance of trigger data with an id of .

```csharp
public static TriggerData createTriggerData(string id)
```

#### Parameters

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The ID of this trigger data.

#### Returns

[TriggerData](./tommojproductions.modapi.attachable.triggerdata.md)<br>

---

[`< Back`](./)
