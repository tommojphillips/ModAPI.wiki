# AssembleType

Namespace: TommoJProductions.ModApi.Attachable

Represents supported assemble types.

```csharp
public enum AssembleType
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/ValueType) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/Enum) → [AssembleType](./AssembleType.md)<br>
Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/IComparable), [IFormattable](https://docs.microsoft.com/en-us/dotnet/api/IFormattable), [IConvertible](https://docs.microsoft.com/en-us/dotnet/api/IConvertible)

## Fields

| Name | Value | Description |
| --- | --: | --- |
| static_rigidbodyDelete | 0 | Represents a static assembly via, deleting parts rigidbody. |
| static_rigidibodySetKinematic | 1 | Represents a static assembly via, setting the parts rigidbody to kinematic. |
| joint | 2 | Represents a fixed joint assembly via, adding a fixed joint to connect two rigidbodies together. |
