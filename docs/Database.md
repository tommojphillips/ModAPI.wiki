# Database

Namespace: TommoJProductions.ModApi.GameDatabase

Represents the game database.

```csharp
public class Database
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Database](./Database)

## Properties

### **databaseMotor**

Represents all stock engine parts.

```csharp
public static DatabaseMotor databaseMotor { get; }
```

#### Property Value

[DatabaseMotor](./DatabaseMotor)<br>

### **databaseMechanics**

Represents all database mechanics

```csharp
public static DatabaseMechanics databaseMechanics { get; }
```

#### Property Value

[DatabaseMechanics](./DatabaseMechanics)<br>

### **databaseOrders**

Represents all purchase-able parts.

```csharp
public static DatabaseOrders databaseOrders { get; }
```

#### Property Value

[DatabaseOrders](./DatabaseOrders)<br>

### **partsStatus**

Represents part stats for parts you have to buy. eg =&gt; battery, oil filters, etc.

```csharp
public static Status partsStatus { get; }
```

#### Property Value

[Status](./Status)<br>

### **databaseVehicles**

Represents the vehicle database. all vehicle references in the game.

```csharp
public static DatabaseVehicles databaseVehicles { get; }
```

#### Property Value

[DatabaseVehicles](./DatabaseVehicles)<br>

## Constructors

### **Database()**

```csharp
public Database()
```

## Methods

### **refreshCache()**

```csharp
internal static void refreshCache()
```
