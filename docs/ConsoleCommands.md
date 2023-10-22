# ConsoleCommands

Namespace: TommoJProductions.ModApi

Represents all console commands for modapi.

```csharp
public class ConsoleCommands : MSCLoader.ConsoleCommand
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → ConsoleCommand → [ConsoleCommands](./ConsoleCommands)

## Properties

### **Name**

Represents the name of the base command.

```csharp
public virtual string Name { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **Help**

Represents the base help message.

```csharp
public virtual string Help { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **ShowInHelp**

```csharp
public virtual bool ShowInHelp { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **Alias**

```csharp
public virtual string Alias { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

## Constructors

### **ConsoleCommands()**

```csharp
public ConsoleCommands()
```

## Methods

### **invokeRun(String[])**

invokes the  method.

```csharp
public void invokeRun(String[] args)
```

#### Parameters

`args` [String[]](https://docs.microsoft.com/en-us/dotnet/api/String[])<br>

### **Run(String[])**

Represents the main entry for the command.

```csharp
public virtual void Run(String[] args)
```

#### Parameters

`args` [String[]](https://docs.microsoft.com/en-us/dotnet/api/String[])<br>
arguments passed to command
