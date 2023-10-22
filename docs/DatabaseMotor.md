# DatabaseMotor

Namespace: TommoJProductions.ModApi.GameDatabase

```csharp
public class DatabaseMotor
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [DatabaseMotor](./DatabaseMotor)

## Properties

### **instance**

```csharp
public static DatabaseMotor instance { get; }
```

#### Property Value

[DatabaseMotor](./DatabaseMotor)<br>

### **block**

```csharp
public Block block { get; }
```

#### Property Value

[Block](./Block)<br>

### **oilPan**

```csharp
public OilPan oilPan { get; }
```

#### Property Value

[OilPan](./OilPan)<br>

### **headgasket**

```csharp
public GamePartTime headgasket { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **piston1**

```csharp
public GamePartWear piston1 { get; }
```

#### Property Value

[GamePartWear](./GamePartWear)<br>

### **piston2**

```csharp
public GamePartWear piston2 { get; }
```

#### Property Value

[GamePartWear](./GamePartWear)<br>

### **piston3**

```csharp
public GamePartWear piston3 { get; }
```

#### Property Value

[GamePartWear](./GamePartWear)<br>

### **piston4**

```csharp
public GamePartWear piston4 { get; }
```

#### Property Value

[GamePartWear](./GamePartWear)<br>

### **crankshaft**

```csharp
public GamePartTime crankshaft { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **rockershaft**

```csharp
public RockerShaft rockershaft { get; }
```

#### Property Value

[RockerShaft](./RockerShaft)<br>

### **alternator**

```csharp
public GamePartTime alternator { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **gearbox**

```csharp
public GamePart gearbox { get; }
```

#### Property Value

[GamePart](./GamePart)<br>

### **waterpump**

```csharp
public GamePart waterpump { get; }
```

#### Property Value

[GamePart](./GamePart)<br>

### **clutchPressurePlate**

```csharp
public GamePartTime clutchPressurePlate { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **clutchCoverPlate**

```csharp
public GamePartTime clutchCoverPlate { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **clutchPlate**

```csharp
public GamePart clutchPlate { get; }
```

#### Property Value

[GamePart](./GamePart)<br>

### **crankBearing1**

```csharp
public GamePartTime crankBearing1 { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **crankBearing2**

```csharp
public GamePartTime crankBearing2 { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **crankBearing3**

```csharp
public GamePartTime crankBearing3 { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **carburator**

```csharp
public Carburator carburator { get; }
```

#### Property Value

[Carburator](./Carburator)<br>

### **airFilter**

```csharp
public GamePartTime airFilter { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **driveGear**

```csharp
public GamePartTime driveGear { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **cylinderHead**

```csharp
public GamePartTime cylinderHead { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **distributor**

```csharp
public Distributor distributor { get; }
```

#### Property Value

[Distributor](./Distributor)<br>

### **enginePlate**

```csharp
public GamePartTime enginePlate { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **fuelPump**

```csharp
public GamePartTime fuelPump { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **fuelLine**

```csharp
public GamePart fuelLine { get; }
```

#### Property Value

[GamePart](./GamePart)<br>

### **flywheel**

```csharp
public GamePartTime flywheel { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **timingChain**

```csharp
public GamePartTime timingChain { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **camshaft**

```csharp
public GamePartTime camshaft { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **camshaftGear**

```csharp
public CamshaftGear camshaftGear { get; }
```

#### Property Value

[CamshaftGear](./CamshaftGear)<br>

### **valveCover**

```csharp
public GamePartTime valveCover { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **starter**

```csharp
public GamePartTime starter { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **timingCover**

```csharp
public GamePartTime timingCover { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **crankwheel**

```csharp
public GamePartTime crankwheel { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **waterPumpPulley**

```csharp
public GamePartTime waterPumpPulley { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **headers**

```csharp
public GamePartTime headers { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

### **inspectionCover**

```csharp
public GamePartTime inspectionCover { get; }
```

#### Property Value

[GamePartTime](./GamePartTime)<br>

## Constructors

### **DatabaseMotor()**

```csharp
public DatabaseMotor()
```

## Methods

### **getData(String)**

```csharp
internal PlayMakerFSM getData(string childName)
```

#### Parameters

`childName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

#### Returns

PlayMakerFSM<br>

### **getProperties()**

```csharp
internal PropertyInfo[] getProperties()
```

#### Returns

[PropertyInfo[]](https://docs.microsoft.com/en-us/dotnet/api/PropertyInfo[])<br>
