# InjectType

Namespace: TommoJProductions.ModApi

Represents inject types.

```csharp
public enum InjectType
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/ValueType) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/Enum) → [InjectType](./InjectType.md)<br>
Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/IComparable), [IFormattable](https://docs.microsoft.com/en-us/dotnet/api/IFormattable), [IConvertible](https://docs.microsoft.com/en-us/dotnet/api/IConvertible)

## Fields

| Name | Value | Description |
| --- | --: | --- |
| append | 0 | Rpresents inject type, append. appends an action a fsmState. |
| prepend | 1 | Rpresents inject type, prepend. prepends an action a fsmState |
| insert | 2 | Rpresents inject type, insert. insert an action in a fsmState at an index |
| replace | 3 | Rpresents inject type, replace. replace an action in a fsmState at an index. |
