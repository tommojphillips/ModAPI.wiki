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
# ModApiExtentions

Namespace: TommoJProductions.ModApi

Represents common extention methods.

```csharp
public static class ModApiExtentions
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ModApiExtentions](./tommojproductions.modapi.modapiextentions.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ModApiExtentions](./tommojproductions.modapi.modapiextentions)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ModApiExtentions](./tommojproductions.modapi.modapiextentions.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Methods

### **setID&lt;T&gt;(IEnumerable&lt;T&gt;, String&, Func&lt;T, Boolean&gt;)**

Handles ID creation.

```csharp
public static void setID<T>(IEnumerable<T> collection, String& id, Func<T, bool> func)
```

#### Type Parameters

`T`<br>

#### Parameters

`collection` IEnumerable&lt;T&gt;<br>

`id` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`func` Func&lt;T, Boolean&gt;<br>

### **makePickable(GameObject, Boolean)**

Makes the gameobject pickable in game.

```csharp
public static void makePickable(GameObject gameObject, bool pickable)
```

#### Parameters

`gameObject` GameObject<br>
the object to change pickable.

`pickable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **waitCoroutine(IEnumerator)**

Runs a coroutine synchronously. Waits for the coroutine to finish.

```csharp
public static void waitCoroutine(IEnumerator func)
```

#### Parameters

`func` [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>
The corountine to run synchronously.

### **isEven(Int32)**

returns true if  is even.

```csharp
public static bool isEven(int integer)
```

#### Parameters

`integer` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **teleport(Part, Boolean, Vector3)**

Teleports a part to a world position.

```csharp
public static void teleport(Part part, bool force, Vector3 position)
```

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The part to teleport.

`force` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
force a uninstall if required?

`position` Vector3<br>
The position to teleport the part to.

### **teleport(GameObject, Vector3)**

Teleports a gameobject to a world position.

```csharp
public static void teleport(GameObject gameobject, Vector3 position)
```

#### Parameters

`gameobject` GameObject<br>
The gameobject to teleport

`position` Vector3<br>
The position to teleport the go to.

### **teleport(Transform, Vector3)**

Teleports a transform to a world position.

```csharp
public static void teleport(Transform transform, Vector3 position)
```

#### Parameters

`transform` Transform<br>
The transform to teleport

`position` Vector3<br>
The position to teleport the go to.

### **drawProperty&lt;T&gt;(T, String)**

<<<<<<< HEAD
[GUI] draws a property using reflection. eg =&gt; [Part.partSettings](./tommojproductions.modapi.attachable.part.md#partsettings).drawProperty("assembleType") would draw a property as such: "assembleType: joint".
=======
<<<<<<< HEAD
[GUI] draws a property using reflection. eg =&gt; [Part.partSettings](./tommojproductions.modapi.attachable.part#partsettings).drawProperty("assembleType") would draw a property as such: "assembleType: joint".
=======
[GUI] draws a property using reflection. eg =&gt; [Part.partSettings](./tommojproductions.modapi.attachable.part.md#partsettings).drawProperty("assembleType") would draw a property as such: "assembleType: joint".
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static void drawProperty<T>(T t, string memberName)
```

#### Type Parameters

`T`<br>

#### Parameters

`t` T<br>
The class instance get value from.

`memberName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The class member name to get a field/property instance from.

### **drawProperty&lt;T&gt;(T)**

[GUI] draws an enum using reflection as a property.

```csharp
public static void drawProperty<T>(T t)
```

#### Type Parameters

`T`<br>

#### Parameters

`t` T<br>
The enum instance get value from.

### **getMeshSize(MeshFilter)**

gets the actual size of the mesh. based off mesh bounds and transform scale

```csharp
public static Vector3 getMeshSize(MeshFilter filter)
```

#### Parameters

`filter` MeshFilter<br>
the mesh filter to get mesh and scale.

#### Returns

Vector3<br>
filter.mesh size * transform scale.

### **getMeshSize(Transform, Mesh)**

gets the actual size of the mesh. based off mesh bounds and transform scale

```csharp
public static Vector3 getMeshSize(Transform transform, Mesh mesh)
```

#### Parameters

`transform` Transform<br>
the transform that this mesh is on.

`mesh` Mesh<br>
the mesh to get size of

#### Returns

Vector3<br>
mesh size * transform scale.

### **loadDataOrThrow&lt;T&gt;(Mod, T&, String)**

loads data from a file or throws an error on if save data doesn't exist.

```csharp
public static void loadDataOrThrow<T>(Mod mod, T& data, string saveFileName)
```

#### Type Parameters

`T`<br>
The type of Object to load

#### Parameters

`mod` Mod<br>
The mod to save data on

`data` T&<br>
The ref to load data to

`saveFileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The save file name with or without file extention.

#### Exceptions

<<<<<<< HEAD
[saveDataNotFoundException](./tommojproductions.modapi.savedatanotfoundexception.md)<br>
=======
<<<<<<< HEAD
[saveDataNotFoundException](./tommojproductions.modapi.savedatanotfoundexception)<br>
=======
[saveDataNotFoundException](./tommojproductions.modapi.savedatanotfoundexception.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **saveData&lt;T&gt;(Mod, T, String)**

saves data to a file.

```csharp
public static void saveData<T>(Mod mod, T data, string saveFileName)
```

#### Type Parameters

`T`<br>
The type of Object to save

#### Parameters

`mod` Mod<br>
The mods config folder to save data in

`data` T<br>
the data to save.

`saveFileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The save file name with or without file extention.

### **loadOrCreateData&lt;T&gt;(Mod, T&, String)**

Loads data from a file. if data doesn't exist, creates new data.

```csharp
public static bool loadOrCreateData<T>(Mod mod, T& data, string saveFileName)
```

#### Type Parameters

`T`<br>
The type of Object to load

#### Parameters

`mod` Mod<br>
The mod to save data on

`data` T&<br>
The ref to load data to

`saveFileName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The save file name with or without file extention.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Returns  if save file exists.

### **forEach&lt;T&gt;(T[], Action&lt;T&gt;)**

executes an action on all objects of an array.

```csharp
public static void forEach<T>(T[] objects, Action<T> func)
```

#### Type Parameters

`T`<br>
The type of array

#### Parameters

`objects` T[]<br>
the instance of the array

`func` Action&lt;T&gt;<br>
the function to perform on all elements of the array.

### **first&lt;T&gt;(T[], Func&lt;T, Boolean&gt;)**

Gets the first object in array that meets

```csharp
public static T first<T>(T[] objects, Func<T, bool> func)
```

#### Type Parameters

`T`<br>
The Class to find

#### Parameters

`objects` T[]<br>
The array to find an object in.

`func` Func&lt;T, Boolean&gt;<br>
A function of type T.

#### Returns

T<br>

### **first&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Boolean&gt;)**

Gets the first object in array that meets

```csharp
public static T first<T>(IEnumerable<T> objects, Func<T, bool> func)
```

#### Type Parameters

`T`<br>
The Class to find

#### Parameters

`objects` IEnumerable&lt;T&gt;<br>
The array to find an object in.

`func` Func&lt;T, Boolean&gt;<br>
A function of type T.

#### Returns

T<br>

### **first&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Boolean&gt;, Int32&)**

Gets the first object in array that meets

```csharp
public static T first<T>(IEnumerable<T> objects, Func<T, bool> func, Int32& index)
```

#### Type Parameters

`T`<br>
The Class to find

#### Parameters

`objects` IEnumerable&lt;T&gt;<br>
The array to find an object in.

`func` Func&lt;T, Boolean&gt;<br>
A function of type T.

`index` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

#### Returns

T<br>

### **indexOf&lt;T&gt;(T[], Func&lt;T, Boolean&gt;)**

Gets the index of the first object in array that meets  if a match isn't found, returns -1.

```csharp
public static int indexOf<T>(T[] objects, Func<T, bool> func)
```

#### Type Parameters

`T`<br>
The Class to find

#### Parameters

`objects` T[]<br>
The array to find an object index in.

`func` Func&lt;T, Boolean&gt;<br>
A function of type T.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The index of the first found object in the array

### **indexOf&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T, Boolean&gt;)**

Gets the index of the first object in array that meets  if a match isn't found, returns -1.

```csharp
public static int indexOf<T>(IEnumerable<T> objects, Func<T, bool> func)
```

#### Type Parameters

`T`<br>
The Class to find

#### Parameters

`objects` IEnumerable&lt;T&gt;<br>
The array to find an object index in.

`func` Func&lt;T, Boolean&gt;<br>
A function of type T.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The index of the first found object in the array

### **getBehaviourInParent&lt;T&gt;(GameObject, Func&lt;T, Boolean&gt;)**

Gets the first found behaviour in the parent. where  action returns true.

```csharp
public static T getBehaviourInParent<T>(GameObject gameObject, Func<T, bool> func)
```

#### Type Parameters

`T`<br>
The type of behaviour to get

#### Parameters

`gameObject` GameObject<br>
The gameobject to get the behaviour on.

`func` Func&lt;T, Boolean&gt;<br>
the function to check with.

#### Returns

T<br>

### **getBehaviourInParent&lt;T&gt;(GameObject)**

Gets the first found behaviour in the parent.

```csharp
public static T getBehaviourInParent<T>(GameObject gameObject)
```

#### Type Parameters

`T`<br>
The type of behaviour to get

#### Parameters

`gameObject` GameObject<br>
The gameobject to get the behaviour on.

#### Returns

T<br>

### **getBehavioursInParent&lt;T&gt;(GameObject, Func&lt;T, Boolean&gt;)**

Gets all behaviours found in all parents. where  action returns true.

```csharp
public static T[] getBehavioursInParent<T>(GameObject gameObject, Func<T, bool> func)
```

#### Type Parameters

`T`<br>
The type of behaviour to get

#### Parameters

`gameObject` GameObject<br>
The gameobject to get the behaviour on.

`func` Func&lt;T, Boolean&gt;<br>
the function to check with.

#### Returns

T[]<br>

### **getBehavioursInParent&lt;T&gt;(GameObject)**

Gets all behaviours found in all parents.

```csharp
public static T[] getBehavioursInParent<T>(GameObject gameObject)
```

#### Type Parameters

`T`<br>
The type of behaviour to get

#### Parameters

`gameObject` GameObject<br>
The gameobject to get the behaviour on.

#### Returns

T[]<br>

### **getBehaviourInChildren&lt;T&gt;(GameObject, Func&lt;T, Boolean&gt;)**

Gets the first found behaviour in the children. where  action returns true.

```csharp
public static T getBehaviourInChildren<T>(GameObject gameObject, Func<T, bool> func)
```

#### Type Parameters

`T`<br>
The type of behaviour to get

#### Parameters

`gameObject` GameObject<br>
The gameobject to get the behaviour on.

`func` Func&lt;T, Boolean&gt;<br>
the function to check with.

#### Returns

T<br>

### **getBehaviourInChildren&lt;T&gt;(GameObject)**

Gets the first found behaviour in the children.

```csharp
public static T getBehaviourInChildren<T>(GameObject gameObject)
```

#### Type Parameters

`T`<br>
The type of behaviour to get

#### Parameters

`gameObject` GameObject<br>
The gameobject to get the behaviour on.

#### Returns

T<br>

### **getBehavioursInChildren&lt;T&gt;(GameObject, Func&lt;T, Boolean&gt;)**

Gets all behaviours found in all children. where  action returns true.

```csharp
public static T[] getBehavioursInChildren<T>(GameObject gameObject, Func<T, bool> func)
```

#### Type Parameters

`T`<br>
The type of behaviour to get

#### Parameters

`gameObject` GameObject<br>
The gameobject to get the behaviour on.

`func` Func&lt;T, Boolean&gt;<br>
the function to check with.

#### Returns

T[]<br>

### **getBehavioursInChildren&lt;T&gt;(GameObject)**

Gets all behaviours found in all children.

```csharp
public static T[] getBehavioursInChildren<T>(GameObject gameObject)
```

#### Type Parameters

`T`<br>
The type of behaviour to get

#### Parameters

`gameObject` GameObject<br>
The gameobject to get the behaviour on.

#### Returns

T[]<br>

### **isPlayerLookingAt(GameObject, Single)**

returns whether the player is currently looking at an gameobject. By raycast. Does not abid by stock game logic. 
 Returns true when looking at a  even if the player is in "ToolMode" or any other situation that prevents the player from being able to pickup objects.

```csharp
public static bool isPlayerLookingAt(GameObject gameObject, float maxDistance)
```

#### Parameters

`gameObject` GameObject<br>
The gameobject to detect againist.

`maxDistance` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
raycast within distance from main camera.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isPlayerLookingAt(Part, Single)**

returns whether the player is currently looking at a part. By raycast. Does not abid by stock game logic. 
<<<<<<< HEAD
 Returns true when looking at a [Part](./tommojproductions.modapi.attachable.part.md) even if the player is in "ToolMode" or any other situation that prevents the player from being able to pickup objects.
=======
<<<<<<< HEAD
 Returns true when looking at a [Part](./tommojproductions.modapi.attachable.part) even if the player is in "ToolMode" or any other situation that prevents the player from being able to pickup objects.
=======
 Returns true when looking at a [Part](./tommojproductions.modapi.attachable.part.md) even if the player is in "ToolMode" or any other situation that prevents the player from being able to pickup objects.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static bool isPlayerLookingAt(Part part, float maxDistance)
```

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The part to detect againist.

`maxDistance` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
raycast within distance from main camera.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isPlayerLookingAtByPickUp(GameObject)**

Checks if the player is looking at this gameobject. returns false if player is looking at nothing. by checking Players raycasthitgameobject FSM. Abids by stock game logic.
<<<<<<< HEAD
 Returns false if the player is in toolmode or any other situation that prevents the player from being able to pickup objects even if looking at a [Part](./tommojproductions.modapi.attachable.part.md)
=======
<<<<<<< HEAD
 Returns false if the player is in toolmode or any other situation that prevents the player from being able to pickup objects even if looking at a [Part](./tommojproductions.modapi.attachable.part)
=======
 Returns false if the player is in toolmode or any other situation that prevents the player from being able to pickup objects even if looking at a [Part](./tommojproductions.modapi.attachable.part.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static bool isPlayerLookingAtByPickUp(GameObject go)
```

#### Parameters

`go` GameObject<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isPlayerLookingAtByPickUp(Part)**

Checks if the player is looking at this part. returns false if player is looking at nothing. by checking Players raycasthitgameobject FSM. Abids by stock game logic.
<<<<<<< HEAD
 Returns false if the player is in toolmode or any other situation that prevents the player from being able to pickup objects even if looking at a [Part](./tommojproductions.modapi.attachable.part.md)
=======
<<<<<<< HEAD
 Returns false if the player is in toolmode or any other situation that prevents the player from being able to pickup objects even if looking at a [Part](./tommojproductions.modapi.attachable.part)
=======
 Returns false if the player is in toolmode or any other situation that prevents the player from being able to pickup objects even if looking at a [Part](./tommojproductions.modapi.attachable.part.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static bool isPlayerLookingAtByPickUp(Part part)
```

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isPlayerHolding(GameObject)**

Checks if player is holding the GameObject, . by checking if 's  
<<<<<<< HEAD
 equals [LayerMasks.Wheel](./tommojproductions.modapi.layermasks.md#wheel).
=======
<<<<<<< HEAD
 equals [LayerMasks.Wheel](./tommojproductions.modapi.layermasks#wheel).
=======
 equals [LayerMasks.Wheel](./tommojproductions.modapi.layermasks.md#wheel).
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static bool isPlayerHolding(GameObject inGameObject)
```

#### Parameters

`inGameObject` GameObject<br>
The gameObject to check on.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isPlayerHolding(Part)**

<<<<<<< HEAD
Checks if player is holding the Part, . by checking if 's  equals [LayerMasks.Wheel](./tommojproductions.modapi.layermasks.md#wheel)
=======
<<<<<<< HEAD
Checks if player is holding the Part, . by checking if 's  equals [LayerMasks.Wheel](./tommojproductions.modapi.layermasks#wheel)
=======
Checks if player is holding the Part, . by checking if 's  equals [LayerMasks.Wheel](./tommojproductions.modapi.layermasks.md#wheel)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static bool isPlayerHolding(Part part)
```

#### Parameters

<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
=======
<<<<<<< HEAD
`part` [Part](./tommojproductions.modapi.attachable.part)<br>
=======
`part` [Part](./tommojproductions.modapi.attachable.part.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The gameObject to check on.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isPlayerHoldingByPickup(GameObject)**

checks if the player is holding this gameobject. returns false if player is holding nothing. by checking Players pickedupgameobject FSM

```csharp
public static bool isPlayerHoldingByPickup(GameObject go)
```

#### Parameters

`go` GameObject<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isOnLayer(GameObject, LayerMasks)**

Checks if the gameobject is on the layer, .

```csharp
public static bool isOnLayer(GameObject gameObject, LayerMasks layer)
```

#### Parameters

`gameObject` GameObject<br>
The gameobject to check layer.

<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks)<br>
=======
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The layer to check for.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **sendChildrenToLayer(GameObject, LayerMasks)**

Sends all children of game object to layer.

```csharp
public static void sendChildrenToLayer(GameObject gameObject, LayerMasks layer)
```

#### Parameters

`gameObject` GameObject<br>
The gameobject to get children from.

<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks)<br>
=======
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The layer to send gameobject children to.

### **sendToLayer(GameObject, LayerMasks, Boolean)**

Sends a gameobject to the desired layer.

```csharp
public static void sendToLayer(GameObject gameObject, LayerMasks layer, bool sendAllChildren)
```

#### Parameters

`gameObject` GameObject<br>
The gameObject.

<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks)<br>
=======
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The Layer.

`sendAllChildren` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
[Optional] sends all children to the layer.

### **layer(LayerMasks)**

Returns the layer index number.

```csharp
public static int layer(LayerMasks layer)
```

#### Parameters

<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks)<br>
=======
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The layer to get index.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **name(LayerMasks)**

Returns the name of the layer.

```csharp
public static string name(LayerMasks layer)
```

#### Parameters

<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layer` [LayerMasks](./tommojproductions.modapi.layermasks)<br>
=======
`layer` [LayerMasks](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
The layer to get.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **createRigidbody(GameObject, RigidbodySettings)**

Creates and returns a new rigidbody on the gameobject and assigns rigidbody settings.

```csharp
public static Rigidbody createRigidbody(GameObject gameObject, RigidbodySettings settings)
```

#### Parameters

`gameObject` GameObject<br>

<<<<<<< HEAD
`settings` [RigidbodySettings](./tommojproductions.modapi.rigidbodysettings.md)<br>
=======
<<<<<<< HEAD
`settings` [RigidbodySettings](./tommojproductions.modapi.rigidbodysettings)<br>
=======
`settings` [RigidbodySettings](./tommojproductions.modapi.rigidbodysettings.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

#### Returns

Rigidbody<br>

### **addNewGlobalTransition(PlayMakerFSM, FsmEvent, String)**

```csharp
public static FsmTransition addNewGlobalTransition(PlayMakerFSM fsm, FsmEvent _event, string toStateName)
```

#### Parameters

`fsm` PlayMakerFSM<br>

`_event` FsmEvent<br>

`toStateName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

FsmTransition<br>

### **addNewTransitionToState(FsmState, String, String)**

Adds a new local transition.

```csharp
public static FsmTransition addNewTransitionToState(FsmState state, string eventName, string toStateName)
```

#### Parameters

`state` FsmState<br>
The state to add a transition.

`eventName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The event that triggers this transition.

`toStateName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the state it should change to when transition is triggered.

#### Returns

FsmTransition<br>

### **addNewTransitionToState(FsmState, String, Int32)**

Adds a new local transition.

```csharp
public static FsmTransition addNewTransitionToState(FsmState state, string eventName, int toStateIndex)
```

#### Parameters

`state` FsmState<br>
The state to add a transition.

`eventName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The event that triggers this transition.

`toStateIndex` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the state index it should change to when transition is triggered.

#### Returns

FsmTransition<br>

### **appendNewAction(FsmState, Action, CallbackType, Boolean)**

Appends an action in a state.

```csharp
public static FsmStateActionCallback appendNewAction(FsmState state, Action action, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`action` [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action)<br>
the action to append.

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **appendNewAction(FsmState, Func&lt;Boolean&gt;, CallbackType, Boolean)**

Appends an action in a state.

```csharp
public static FsmStateActionCallback appendNewAction(FsmState state, Func<bool> func, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`func` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
the action to append.

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **appendNewAction(FsmState, IEnumerator)**

Appends an enumerator in a state.

```csharp
public static FsmStateActionCallback appendNewAction(FsmState state, IEnumerator routine)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`routine` [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>
the enumerator to append.

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **prependNewAction(FsmState, Action, CallbackType, Boolean)**

prepends an action in a state.

```csharp
public static FsmStateActionCallback prependNewAction(FsmState state, Action action, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`action` [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action)<br>
the action to prepend.

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **prependNewAction(FsmState, Func&lt;Boolean&gt;, CallbackType, Boolean)**

prepends an action in a state.

```csharp
public static FsmStateActionCallback prependNewAction(FsmState state, Func<bool> func, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`func` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
the func to prepend. the func should return if fsmAction should finish.

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **prependNewAction(FsmState, IEnumerator)**

prepends an enumerator in a state.

```csharp
public static FsmStateActionCallback prependNewAction(FsmState state, IEnumerator routine)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`routine` [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>
the routine to prepend.

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **insertNewAction(FsmState, Action, Int32, CallbackType, Boolean)**

Inserts a new action in a state.

```csharp
public static FsmStateActionCallback insertNewAction(FsmState state, Action action, int index, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`action` [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action)<br>
the action to insert.

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the index to insert action

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **insertNewAction(FsmState, Func&lt;Boolean&gt;, Int32, CallbackType, Boolean)**

Inserts a new func in a state. return true if you would like the FsmAction to finish. (if true invokes, )

```csharp
public static FsmStateActionCallback insertNewAction(FsmState state, Func<bool> func, int index, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`func` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
the action to insert.

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the index to insert action

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **insertNewAction(FsmState, IEnumerator, Int32)**

Inserts an enumerator in a state.

```csharp
public static FsmStateActionCallback insertNewAction(FsmState state, IEnumerator routine, int index)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`routine` [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>
the enumerator to insert.

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the index to insert action

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **replaceAction(FsmState, Action, Int32, CallbackType, Boolean)**

Replaces an action in a state.

```csharp
public static FsmStateActionCallback replaceAction(FsmState state, Action action, int index, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`action` [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action)<br>
the action to replace.

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the index to replace action

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **replaceAction(FsmState, Func&lt;Boolean&gt;, Int32, CallbackType, Boolean)**

Replaces an func in a state. return true if you would like the FsmAction to finish. (if true invokes, )

```csharp
public static FsmStateActionCallback replaceAction(FsmState state, Func<bool> func, int index, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`func` [Func&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
the action to replace.

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the index to replace action

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **replaceAction(FsmState, IEnumerator, Int32)**

Replaces an action in a state with an enumerator.

```csharp
public static FsmStateActionCallback replaceAction(FsmState state, IEnumerator routine, int index)
```

#### Parameters

`state` FsmState<br>
the sate to modify.

`routine` [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator)<br>
the enumerator to replace.

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the index to replace action

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **injectAction(PlayMakerFSM, String, InjectType, Action, Int32, CallbackType, Boolean)**

```csharp
public static FsmStateActionCallback injectAction(PlayMakerFSM playMakerFSM, string stateName, InjectType injectType, Action callback, int index, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`playMakerFSM` PlayMakerFSM<br>

`stateName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

<<<<<<< HEAD
`injectType` [InjectType](./tommojproductions.modapi.injecttype.md)<br>
=======
<<<<<<< HEAD
`injectType` [InjectType](./tommojproductions.modapi.injecttype)<br>
=======
`injectType` [InjectType](./tommojproductions.modapi.injecttype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

`callback` [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action)<br>

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **injectAction(GameObject, String, String, InjectType, Action, Int32, CallbackType, Boolean)**

Represents inject action logic.

```csharp
public static FsmStateActionCallback injectAction(GameObject go, string fsmName, string stateName, InjectType injectType, Action callback, int index, CallbackType callbackType, bool everyFrame)
```

#### Parameters

`go` GameObject<br>
The gamobject to search on.

`fsmName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the playmaker fsm name to search on

`stateName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the state name to inject on.

<<<<<<< HEAD
`injectType` [InjectType](./tommojproductions.modapi.injecttype.md)<br>
=======
<<<<<<< HEAD
`injectType` [InjectType](./tommojproductions.modapi.injecttype)<br>
=======
`injectType` [InjectType](./tommojproductions.modapi.injecttype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
inject type.

`callback` [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action)<br>
inject callback

`index` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
<<<<<<< HEAD
index to inject at. NOTE: only applies to [InjectType.insert](./tommojproductions.modapi.injecttype.md#insert) and [InjectType.replace](./tommojproductions.modapi.injecttype.md#replace)

`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
=======
<<<<<<< HEAD
index to inject at. NOTE: only applies to [InjectType.insert](./tommojproductions.modapi.injecttype#insert) and [InjectType.replace](./tommojproductions.modapi.injecttype#replace)

`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype)<br>
=======
index to inject at. NOTE: only applies to [InjectType.insert](./tommojproductions.modapi.injecttype.md#insert) and [InjectType.replace](./tommojproductions.modapi.injecttype.md#replace)

`callbackType` [CallbackType](./tommojproductions.modapi.callbacktype.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Represents the callback type.

`everyFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Represents if it should run everyframe..

#### Returns

<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
=======
<<<<<<< HEAD
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback)<br>
=======
[FsmStateActionCallback](./tommojproductions.modapi.playmakerextentions.fsmstateactioncallback.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **round(FsmFloat, Int32)**

Rounds to

```csharp
public static FsmFloat round(FsmFloat fsmFloat, int decimalPlace)
```

#### Parameters

`fsmFloat` FsmFloat<br>
The fsmFloat to round

`decimalPlace` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
how many decimal places. eg. 2 = 0.01

#### Returns

FsmFloat<br>

### **round(Single, Int32)**

Rounds to

```csharp
public static float round(float _float, int decimalPlace)
```

#### Parameters

`_float` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
The float to round

`decimalPlace` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
how many decimal places. eg. 2 = 0.01

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **round(Double, Int32)**

Rounds to

```csharp
public static double round(double _double, int decimalPlace)
```

#### Parameters

`_double` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
The float to round

`decimalPlace` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
how many decimal places. eg. 2 = 0.01

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **mapValue(Single, Single, Single, Single, Single)**

Maps a value and its range to another. eg. (v=1 min=0, max=2). could map to (v=2 min=1 max=3).

```csharp
public static float mapValue(float mainValue, float inValueMin, float inValueMax, float outValueMin, float outValueMax)
```

#### Parameters

`mainValue` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the value to map

`inValueMin` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
value min

`inValueMax` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
value max

`outValueMin` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
result min

`outValueMax` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
result max

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **toVector3(Vector3Info)**

<<<<<<< HEAD
Converts a [Vector3Info](./tommojproductions.modapi.vector3info.md) to a .
=======
<<<<<<< HEAD
Converts a [Vector3Info](./tommojproductions.modapi.vector3info) to a .
=======
Converts a [Vector3Info](./tommojproductions.modapi.vector3info.md) to a .
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static Vector3 toVector3(Vector3Info i)
```

#### Parameters

<<<<<<< HEAD
`i` [Vector3Info](./tommojproductions.modapi.vector3info.md)<br>
=======
<<<<<<< HEAD
`i` [Vector3Info](./tommojproductions.modapi.vector3info)<br>
=======
`i` [Vector3Info](./tommojproductions.modapi.vector3info.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the vector3 info to convert

#### Returns

Vector3<br>
the vector3 info as a vector3.

### **toInfo(Vector3)**

converts a vector3.

```csharp
public static Vector3Info toInfo(Vector3 v)
```

#### Parameters

`v` Vector3<br>
the vector3 to convert.

#### Returns

<<<<<<< HEAD
[Vector3Info](./tommojproductions.modapi.vector3info.md)<br>
=======
<<<<<<< HEAD
[Vector3Info](./tommojproductions.modapi.vector3info)<br>
=======
[Vector3Info](./tommojproductions.modapi.vector3info.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
new instance Vector3Info

### **copy(Vector3)**

Creates a new vector3 from an old one.

```csharp
public static Vector3 copy(Vector3 v)
```

#### Parameters

`v` Vector3<br>

#### Returns

Vector3<br>

### **activateBolts(Bolt[], Boolean)**

De/Activates all bolts in an array.

```csharp
public static void activateBolts(Bolt[] bolts, bool active)
```

#### Parameters

<<<<<<< HEAD
`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
=======
<<<<<<< HEAD
`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt)<br>
=======
`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the bolt array

`active` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
De/Activate?

### **activateBolts(Bolt[], Func&lt;Bolt, Boolean&gt;)**

De/Activates all bolts in an array.

```csharp
public static void activateBolts(Bolt[] bolts, Func<Bolt, bool> func)
```

#### Parameters

<<<<<<< HEAD
`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
=======
<<<<<<< HEAD
`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt)<br>
=======
`bolts` [Bolt[]](./tommojproductions.modapi.attachable.bolt.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the bolt array

`func` [Func&lt;Bolt, Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-2)<br>
the func that returns De/Activate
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
