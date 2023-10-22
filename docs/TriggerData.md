# TriggerData

Namespace: TommoJProductions.ModApi.Attachable

```csharp
public class TriggerData : UnityEngine.ScriptableObject
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → Object → ScriptableObject → [TriggerData](./TriggerData)

## Properties

### **id**

```csharp
public string id { get; }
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

`id` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The ID of this trigger data.

#### Returns

[TriggerData](./TriggerData)<br>
