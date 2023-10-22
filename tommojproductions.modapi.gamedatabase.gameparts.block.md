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
# Block

Namespace: TommoJProductions.ModApi.GameDatabase.GameParts

reps the block game part.

```csharp
public class Block : GamePart
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart.md) → [Block](./tommojproductions.modapi.gamedatabase.gameparts.block.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart) → [Block](./tommojproductions.modapi.gamedatabase.gameparts.block)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart.md) → [Block](./tommojproductions.modapi.gamedatabase.gameparts.block.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Properties

### **inHoist**

reps if the block is currently in the hoist.

```csharp
public FsmBool inHoist { get; set; }
```

#### Property Value

FsmBool<br>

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

### **Block(PlayMakerFSM)**

```csharp
public Block(PlayMakerFSM data)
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
