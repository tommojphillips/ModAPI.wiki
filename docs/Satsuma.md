# Satsuma

Namespace: TommoJProductions.ModApi.GameDatabase

```csharp
public class Satsuma : DatabaseVehicle
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [DatabaseVehicle](./DatabaseVehicle) → [Satsuma](./Satsuma)

## Fields

### **gameObject**

```csharp
public GameObject gameObject;
```

## Properties

### **engine**

```csharp
public GameObject engine { get; }
```

#### Property Value

GameObject<br>

### **carSimulation**

```csharp
public GameObject carSimulation { get; }
```

#### Property Value

GameObject<br>

### **drivetrain**

```csharp
public Drivetrain drivetrain { get; }
```

#### Property Value

Drivetrain<br>

### **carDynamics**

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
