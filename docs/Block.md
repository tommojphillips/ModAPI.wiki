# Block

Namespace: TommoJProductions.ModApi.GameDatabase.GameParts

```csharp
public class Block : GamePart
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [GamePart](./GamePart) → [Block](./Block)

## Properties

### **inHoist**

```csharp
public FsmBool inHoist { get; set; }
```

#### Property Value

FsmBool<br>

### **bolted**

```csharp
public FsmBool bolted { get; set; }
```

#### Property Value

FsmBool<br>

### **installed**

```csharp
public FsmBool installed { get; set; }
```

#### Property Value

FsmBool<br>

### **damaged**

```csharp
public FsmBool damaged { get; set; }
```

#### Property Value

FsmBool<br>

### **thisPart**

```csharp
public FsmGameObject thisPart { get; set; }
```

#### Property Value

FsmGameObject<br>

### **newMesh**

```csharp
public FsmGameObject newMesh { get; set; }
```

#### Property Value

FsmGameObject<br>

### **damagedMesh**

```csharp
public FsmGameObject damagedMesh { get; set; }
```

#### Property Value

FsmGameObject<br>

### **trigger**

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
