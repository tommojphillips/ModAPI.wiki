[`< Back`](./)

---

# Database

Namespace: TommoJProductions.ModApi.GameDatabase

Represents the game database.

```csharp
public class Database
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Database](./tommojproductions.modapi.gamedatabase.database.md)

## Properties

### **databaseMotor**

Represents all stock engine parts.

```csharp
public static DatabaseMotor databaseMotor { get; }
```

#### Property Value

[DatabaseMotor](./tommojproductions.modapi.gamedatabase.databasemotor.md)<br>

### **databaseMechanics**

Represents all database mechanics

```csharp
public static DatabaseMechanics databaseMechanics { get; }
```

#### Property Value

[DatabaseMechanics](./tommojproductions.modapi.gamedatabase.databasemechanics.md)<br>

### **databaseOrders**

Represents all purchase-able parts.

```csharp
public static DatabaseOrders databaseOrders { get; }
```

#### Property Value

[DatabaseOrders](./tommojproductions.modapi.gamedatabase.databaseorders.md)<br>

### **partsStatus**

Represents part stats for parts you have to buy. eg =&gt; battery, oil filters, etc.

```csharp
public static Status partsStatus { get; }
```

#### Property Value

[Status](./tommojproductions.modapi.gamedatabase.status.md)<br>

### **databaseVehicles**

Represents the vehicle database. all vehicle references in the game.

```csharp
public static DatabaseVehicles databaseVehicles { get; }
```

#### Property Value

[DatabaseVehicles](./tommojproductions.modapi.gamedatabase.databasevehicles.md)<br>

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

---

[`< Back`](./)
