[`< Back`](./)

---

# WaitWhile

Namespace: TommoJProductions.ModApi.YieldInstructions

USAGE:

```csharp
yield return StartCoroutine(new )
```

```csharp
public class WaitWhile : System.Collections.IEnumerator
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [WaitWhile](./tommojproductions.modapi.yieldinstructions.waitwhile.md)<br>
Implements [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)

## Properties

### **Current**

current

```csharp
public object Current { get; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Constructors

### **WaitWhile(Func&lt;Boolean&gt;)**



```csharp
public WaitWhile(Func<bool> predicate)
```

#### Parameters

`predicate` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>

## Methods

### **MoveNext()**



```csharp
public bool MoveNext()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Reset()**



```csharp
public void Reset()
```

---

[`< Back`](./)
