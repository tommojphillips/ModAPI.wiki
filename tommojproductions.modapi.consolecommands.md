[`< Back`](./)

---

# ConsoleCommands

Namespace: TommoJProductions.ModApi

Represents all console commands for modapi.

```csharp
public class ConsoleCommands : MSCLoader.ConsoleCommand
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ConsoleCommand → [ConsoleCommands](./tommojproductions.modapi.consolecommands.md)

## Properties

### **Name**

Represents the name of the base command.

```csharp
public string Name { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Help**

Represents the base help message.

```csharp
public string Help { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ShowInHelp**

```csharp
public bool ShowInHelp { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Alias**

```csharp
public string Alias { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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

`args` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Run(String[])**

Represents the main entry for the command.

```csharp
public void Run(String[] args)
```

#### Parameters

`args` [String[]](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
arguments passed to command

---

[`< Back`](./)
