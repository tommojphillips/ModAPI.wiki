# DatabaseVehicles

Namespace: TommoJProductions.ModApi.GameDatabase

Represents all vehicles in the game.

```csharp
public class DatabaseVehicles
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [DatabaseVehicles](./DatabaseVehicles.md)

## Properties

### **satsuma**

Represents the satsuma.

```csharp
public Satsuma satsuma { get; }
```

#### Property Value

[Satsuma](./Satsuma.md)<br>

### **jonnez**

Represents the jonnez

```csharp
public DatabaseVehicle jonnez { get; }
```

#### Property Value

[DatabaseVehicle](./DatabaseVehicle.md)<br>

### **kekmet**

Represents the kekment.

```csharp
public DatabaseVehicle kekmet { get; }
```

#### Property Value

[DatabaseVehicle](./DatabaseVehicle.md)<br>

### **hayosiko**

Represents the hayosiko.

```csharp
public DatabaseVehicle hayosiko { get; }
```

#### Property Value

[DatabaseVehicle](./DatabaseVehicle.md)<br>

### **ruscko**

Represents the Ruscko

```csharp
public DatabaseVehicle ruscko { get; }
```

#### Property Value

[DatabaseVehicle](./DatabaseVehicle.md)<br>

### **ferndale**

Represents the Ferndale.

```csharp
public DatabaseVehicle ferndale { get; }
```

#### Property Value

[DatabaseVehicle](./DatabaseVehicle.md)<br>

### **combine**

Represents the Combine Harvester.

```csharp
public DatabaseVehicle combine { get; }
```

#### Property Value

[DatabaseVehicle](./DatabaseVehicle.md)<br>

### **gifu**

Represents the GIFU poop truck.

```csharp
public DatabaseVehicle gifu { get; }
```

#### Property Value

[DatabaseVehicle](./DatabaseVehicle.md)<br>

### **databaseVehicles**

Represents the all vehicles in game as an array. (includes mod vehicles)

```csharp
public DatabaseVehicle[] databaseVehicles { get; }
```

#### Property Value

[DatabaseVehicle[]](./DatabaseVehicle[].md)<br>

## Constructors

### **DatabaseVehicles()**

```csharp
public DatabaseVehicles()
```

## Methods

### **refreshVehicles()**

Refreshes data base vehicles. next call to [DatabaseVehicles.databaseVehicles](./DatabaseVehicles.md#databasevehicles) will refresh array.

```csharp
public void refreshVehicles()
```
