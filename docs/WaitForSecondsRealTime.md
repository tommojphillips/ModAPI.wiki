# WaitForSecondsRealTime

Namespace: TommoJProductions.ModApi.YieldInstructions

```csharp
public class WaitForSecondsRealTime : System.Collections.IEnumerator
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [WaitForSecondsRealTime](./WaitForSecondsRealTime)<br>
Implements [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/IEnumerator)

## Fields

### **seconds**

```csharp
public float seconds;
```

## Properties

### **Current**

```csharp
public object Current { get; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/Object)<br>

## Constructors

### **WaitForSecondsRealTime(Single)**

inits new instance of wait for seconds real time.

```csharp
public WaitForSecondsRealTime(float seconds)
```

#### Parameters

`seconds` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
The number of seconds to wait in realtime for.

## Methods

### **MoveNext()**

Moves next

```csharp
public bool MoveNext()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **Reset()**

Resets the wait.

```csharp
public void Reset()
```
