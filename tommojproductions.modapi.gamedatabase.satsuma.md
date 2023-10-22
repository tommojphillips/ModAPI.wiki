<<<<<<< HEAD
=======
<<<<<<< HEAD
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
[`< Back`](./)

---

<<<<<<< HEAD
=======
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
# Satsuma

Namespace: TommoJProductions.ModApi.GameDatabase

Represents the satsuma.

```csharp
public class Satsuma : DatabaseVehicle
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [DatabaseVehicle](./tommojproductions.modapi.gamedatabase.databasevehicle.md) → [Satsuma](./tommojproductions.modapi.gamedatabase.satsuma.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [DatabaseVehicle](./tommojproductions.modapi.gamedatabase.databasevehicle) → [Satsuma](./tommojproductions.modapi.gamedatabase.satsuma)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [DatabaseVehicle](./tommojproductions.modapi.gamedatabase.databasevehicle.md) → [Satsuma](./tommojproductions.modapi.gamedatabase.satsuma.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **gameObject**

Represents the vehicles root game object.

```csharp
public GameObject gameObject;
```

## Properties

### **engine**

Represents the satsumas engine gameobject. if the engine is on, this gameobject is active.

```csharp
public GameObject engine { get; }
```

#### Property Value

GameObject<br>

### **carSimulation**

Represents the satsuma car simulatin game object.

```csharp
public GameObject carSimulation { get; }
```

#### Property Value

GameObject<br>

### **drivetrain**

Represents the vehicles drivetrain.

```csharp
public Drivetrain drivetrain { get; }
```

#### Property Value

Drivetrain<br>

### **carDynamics**

Represents the vehicles car dynamics.

```csharp
public CarDynamics carDynamics { get; }
```

#### Property Value

CarDynamics<br>

## Constructors

### **Satsuma(GameObject)**

inits new instance of satsuma.

```csharp
public Satsuma(GameObject vehicleReference)
```

#### Parameters

`vehicleReference` GameObject<br>
the reference to the root of a vehicle.
<<<<<<< HEAD
=======
<<<<<<< HEAD
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

---

[`< Back`](./)
<<<<<<< HEAD
=======
=======
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
