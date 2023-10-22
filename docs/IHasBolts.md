# IHasBolts

Namespace: TommoJProductions.ModApi.Attachable

Represents the Has Bolts interface.

```csharp
public interface IHasBolts
```

## Properties

### **bolts**

The bolts.

```csharp
public abstract virtual Bolt[] bolts { get; }
```

#### Property Value

[Bolt[]](./Bolt[])<br>

### **hasBolts**

if this object has bolts.

```csharp
public abstract virtual bool hasBolts { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

## Methods

### **initBolts(Bolt[])**

inits bolts.

```csharp
void initBolts(Bolt[] bolts)
```

#### Parameters

`bolts` [Bolt[]](./Bolt[])<br>
the array of bolt references to init.
