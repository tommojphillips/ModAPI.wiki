# WaitUntil

Namespace: TommoJProductions.ModApi.YieldInstructions

USAGE:

```csharp
yield return StartCoroutine(new )
```

```csharp
public class WaitUntil : System.Collections.IEnumerator
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [WaitUntil](./WaitUntil.md)<br>
Implements [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/IEnumerator)

## Properties

### **Current**

current

```csharp
public object Current { get; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/Object)<br>

## Constructors

### **WaitUntil(Func&lt;Boolean&gt;)**



```csharp
public WaitUntil(Func<bool> predicate)
```

#### Parameters

`predicate` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/Func`1)<br>

## Methods

### **MoveNext()**



```csharp
public bool MoveNext()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **Reset()**



```csharp
public void Reset()
```
