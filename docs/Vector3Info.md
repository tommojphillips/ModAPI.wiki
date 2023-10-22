# Vector3Info

Namespace: TommoJProductions.ModApi

Represents a only x, y, z from a Vector3

```csharp
public class Vector3Info
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [Vector3Info](./Vector3Info)

## Properties

### **x**

represents the x cord.

```csharp
public float x { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **y**

represents the y cord.

```csharp
public float y { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **z**

represents the z cord.

```csharp
public float z { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

## Constructors

### **Vector3Info()**

inits a new info with zeros.

```csharp
public Vector3Info()
```

### **Vector3Info(Single, Single, Single)**

inits a new info.

```csharp
public Vector3Info(float x, float y, float z)
```

#### Parameters

`x` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

`y` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

`z` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **Vector3Info(Vector3)**

inits a new vector3info with vector3 values.

```csharp
public Vector3Info(Vector3 v)
```

#### Parameters

`v` Vector3<br>

## Methods

### **getInfo(Vector3)**

converts a vector3.

```csharp
public static Vector3Info getInfo(Vector3 v)
```

#### Parameters

`v` Vector3<br>
the vector3 to convert.

#### Returns

[Vector3Info](./Vector3Info)<br>
new instance Vector3Info

### **Equals(Object)**

Determines if object is a vector 3 info and if that instance equals this instance.

```csharp
public virtual bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/Object)<br>
the object to test.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **GetHashCode()**

gets the vector3 hashcode.

```csharp
public virtual int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
