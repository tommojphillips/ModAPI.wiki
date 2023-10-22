[`< Back`](./)

---

# GamePartWear

Namespace: TommoJProductions.ModApi.GameDatabase.GameParts

reps a game part that has a wear member.

```csharp
public class GamePartWear : GamePartTime
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart.md) → [GamePartTime](./tommojproductions.modapi.gamedatabase.gameparts.gameparttime.md) → [GamePartWear](./tommojproductions.modapi.gamedatabase.gameparts.gamepartwear.md)

## Properties

### **wear**

wear

```csharp
public FsmFloat wear { get; set; }
```

#### Property Value

FsmFloat<br>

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

### **GamePartWear(PlayMakerFSM)**

```csharp
public GamePartWear(PlayMakerFSM data)
```

#### Parameters

`data` PlayMakerFSM<br>

---

[`< Back`](./)
