# saveDataNotFoundException

Namespace: TommoJProductions.ModApi

reps a save data not found error

```csharp
public class saveDataNotFoundException : System.Exception, System.Runtime.Serialization.ISerializable
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/Exception) → [saveDataNotFoundException](./saveDataNotFoundException)<br>
Implements [ISerializable](https://docs.microsoft.com/en-us/dotnet/api/ISerializable)

## Properties

### **TargetSite**

```csharp
public MethodBase TargetSite { get; }
```

#### Property Value

[MethodBase](https://docs.microsoft.com/en-us/dotnet/api/MethodBase)<br>

### **Message**

```csharp
public virtual string Message { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **Data**

```csharp
public virtual IDictionary Data { get; }
```

#### Property Value

[IDictionary](https://docs.microsoft.com/en-us/dotnet/api/IDictionary)<br>

### **InnerException**

```csharp
public Exception InnerException { get; }
```

#### Property Value

[Exception](https://docs.microsoft.com/en-us/dotnet/api/Exception)<br>

### **HelpLink**

```csharp
public virtual string HelpLink { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **Source**

```csharp
public virtual string Source { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **HResult**

```csharp
public int HResult { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **StackTrace**

```csharp
public virtual string StackTrace { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

## Constructors

### **saveDataNotFoundException(String)**

reps a save data not found error with a message.

```csharp
public saveDataNotFoundException(string message)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
