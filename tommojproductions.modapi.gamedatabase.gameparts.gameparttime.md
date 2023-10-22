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
# GamePartTime

Namespace: TommoJProductions.ModApi.GameDatabase.GameParts

reps a game part that has a time member.

```csharp
public class GamePartTime : GamePart
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart.md) → [GamePartTime](./tommojproductions.modapi.gamedatabase.gameparts.gameparttime.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart) → [GamePartTime](./tommojproductions.modapi.gamedatabase.gameparts.gameparttime)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart.md) → [GamePartTime](./tommojproductions.modapi.gamedatabase.gameparts.gameparttime.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Properties

### **time**

time

```csharp
public FsmFloat time { get; set; }
```

#### Property Value

FsmFloat<br>

### **bolted**

reps if the game part is bolted

```csharp
public FsmBool bolted { get; set; }
```

#### Property Value

FsmBool<br>

### **installed**

reps if the game part is installed

```csharp
public FsmBool installed { get; set; }
```

#### Property Value

FsmBool<br>

### **damaged**

reps if the game part is damaged

```csharp
public FsmBool damaged { get; set; }
```

#### Property Value

FsmBool<br>

### **thisPart**

reps the ingame gameobject reference.

```csharp
public FsmGameObject thisPart { get; set; }
```

#### Property Value

FsmGameObject<br>

### **newMesh**

reps the 'not broken' mesh for the game part.

```csharp
public FsmGameObject newMesh { get; set; }
```

#### Property Value

FsmGameObject<br>

### **damagedMesh**

reps the 'broken' mesh for the game part.

```csharp
public FsmGameObject damagedMesh { get; set; }
```

#### Property Value

FsmGameObject<br>

### **trigger**

reps the trigger gameobject for the game part.

```csharp
public FsmGameObject trigger { get; set; }
```

#### Property Value

FsmGameObject<br>

## Constructors

### **GamePartTime(PlayMakerFSM)**

```csharp
public GamePartTime(PlayMakerFSM data)
```

#### Parameters

`data` PlayMakerFSM<br>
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
