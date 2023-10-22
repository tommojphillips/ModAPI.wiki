# WaitForSecondsRealTime

Namespace: TommoJProductions.ModApi.YieldInstructions

Waits for seconds in real time.
 USAGE:

```csharp
yield return StartCoroutine(new )
```

```csharp
public class WaitForSecondsRealTime : System.Collections.IEnumerator
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [WaitForSecondsRealTime](./WaitForSecondsRealTime)<br>
Implements [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/IEnumerator)

## Fields

### **seconds**

Represents the number of seconds to wait in realtime for.

```csharp
public float seconds;
```

## Properties

### **Current**

Reps the current

```csharp
public virtual object Current { get; }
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
public virtual bool MoveNext()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **Reset()**

Resets the wait.

```csharp
public virtual void Reset()
```
