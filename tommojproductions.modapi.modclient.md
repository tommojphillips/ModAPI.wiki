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
# ModClient

Namespace: TommoJProductions.ModApi

Caches references for interacting with My Summer Car and PlayMaker. via Lazy Initialization. Many helpful functions to help mod developers make mods, 
 GUI functions, extended Mathf functions, raycast functions, sound functions.
 ModAPI Cache gets reset on GAME load.

```csharp
public class ModClient
```

<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ModClient](./tommojproductions.modapi.modclient.md)
=======
<<<<<<< HEAD
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ModClient](./tommojproductions.modapi.modclient)
=======
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ModClient](./tommojproductions.modapi.modclient.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

## Fields

### **VERSION**

Represents the complied runtime version of the api.

```csharp
public static string VERSION;
```

## Properties

### **instance**

<<<<<<< HEAD
Gets the current [ModClient](./tommojproductions.modapi.modclient.md) instance.
=======
<<<<<<< HEAD
Gets the current [ModClient](./tommojproductions.modapi.modclient) instance.
=======
Gets the current [ModClient](./tommojproductions.modapi.modclient.md) instance.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static ModClient instance { get; }
```

#### Property Value

<<<<<<< HEAD
[ModClient](./tommojproductions.modapi.modclient.md)<br>
=======
<<<<<<< HEAD
[ModClient](./tommojproductions.modapi.modclient)<br>
=======
[ModClient](./tommojproductions.modapi.modclient.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **assembleAudio**

Cache. Represents the assemble assemble audio source.

```csharp
public static AudioSource assembleAudio { get; }
```

#### Property Value

AudioSource<br>

### **disassembleAudio**

Cache. Represents the disassemble audio source.

```csharp
public static AudioSource disassembleAudio { get; }
```

#### Property Value

AudioSource<br>

### **screwAudio**

Cache. Represents the bolt screw audio source.

```csharp
public static AudioSource screwAudio { get; }
```

#### Property Value

AudioSource<br>

### **guiDisassemble**

Cache. Represents whether the gui disassemble icon is shown or not. (Circle with line through it.)

```csharp
public static FsmBool guiDisassemble { get; }
```

#### Property Value

FsmBool<br>

### **guiDisassembleBool**

Represents whether the gui disassemble icon is shown or not. (Circle with line through it.)

```csharp
public static bool guiDisassembleBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **guiAssemble**

Represents whether the gui assemble icon is shown or not. (Tick Symbol)

```csharp
public static FsmBool guiAssemble { get; }
```

#### Property Value

FsmBool<br>

### **guiAssembleBool**

Represents whether the gui assemble icon is shown or not. (Tick Symbol)

```csharp
public static bool guiAssembleBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **guiUse**

Represents whether or not the gui use icon is shown. (Hand Symbol)

```csharp
public static FsmBool guiUse { get; }
```

#### Property Value

FsmBool<br>

### **guiUseBool**

Represents whether or not the gui use icon is shown. (Hand Symbol)

```csharp
public static bool guiUseBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **guiInteraction**

Represents whether or not to display gui interaction text.

```csharp
public static FsmString guiInteraction { get; }
```

#### Property Value

FsmString<br>

### **guiInteractionBool**

Represents whether or not to display gui interaction text.

```csharp
public static string guiInteractionBool { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **guiDrive**

Represents whether or not to display gui drive icon.

```csharp
public static FsmBool guiDrive { get; }
```

#### Property Value

FsmBool<br>

### **guiDriveBool**

Represents whether or not to display gui drive icon.

```csharp
public static bool guiDriveBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **playerInMenu**

Represents whether or not the player is in the menu in GAME. (controls the cursor)

```csharp
public static FsmBool playerInMenu { get; }
```

#### Property Value

FsmBool<br>

### **playerInMenuBool**

Represents whether or not the player is in the menu in GAME. (controls the cursor)

```csharp
public static bool playerInMenuBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **playerCurrentVehicle**

Represents the player current vehicle state.

```csharp
public static FsmString playerCurrentVehicle { get; }
```

#### Property Value

FsmString<br>

### **getMode**

Gets the current player mode,

```csharp
public static PlayerMode getMode { get; }
```

#### Property Value

<<<<<<< HEAD
[PlayerMode](./tommojproductions.modapi.playermode.md)<br>
=======
<<<<<<< HEAD
[PlayerMode](./tommojproductions.modapi.playermode)<br>
=======
[PlayerMode](./tommojproductions.modapi.playermode.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **loadedParts**

Represents all parts in the current instance of my summer car. (msc mods that use MODAPI.Attachable.Part
 will be listed here)

```csharp
public static List<Part> loadedParts { get; }
```

#### Property Value

[List&lt;Part&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **loadedBolts**

Represents all bolts in the current instance of my summer car. (Parts that use bolts will be listed here)

```csharp
public static List<Bolt> loadedBolts { get; }
```

#### Property Value

[List&lt;Bolt&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **getHandPickUpFsm**

Cache. Gets the pickup playmakerfsm from the hand gameobject.

```csharp
public static PlayMakerFSM getHandPickUpFsm { get; }
```

#### Property Value

PlayMakerFSM<br>

### **getPickedUpGameObject**

Cache. Gets the gameobject that the player is holding.

```csharp
public static FsmGameObject getPickedUpGameObject { get; }
```

#### Property Value

FsmGameObject<br>

### **getRaycastHitGameObject**

Cache. Gets the gameobject that the player is looking at.

```csharp
public static FsmGameObject getRaycastHitGameObject { get; }
```

#### Property Value

FsmGameObject<br>

### **isInHandMode**

<<<<<<< HEAD
Cache. Returns true if in hand mode. determines state by [ModClient.getHandPickUpFsm](./tommojproductions.modapi.modclient.md#gethandpickupfsm).Active.
=======
<<<<<<< HEAD
Cache. Returns true if in hand mode. determines state by [ModClient.getHandPickUpFsm](./tommojproductions.modapi.modclient#gethandpickupfsm).Active.
=======
Cache. Returns true if in hand mode. determines state by [ModClient.getHandPickUpFsm](./tommojproductions.modapi.modclient.md#gethandpickupfsm).Active.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static bool isInHandMode { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **isHandEmpty**

Cache. Returns true if player is not holding anything

```csharp
public static bool isHandEmpty { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **getModsFolderFi**

Cache. Gets modloaer mods folder field info.

```csharp
public static FieldInfo getModsFolderFi { get; }
```

#### Property Value

[FieldInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo)<br>

### **getModsFolder**

Cache. Gets the currently used mods folder path.

```csharp
public static string getModsFolder { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getToolWrenchSize_boltSize**

<<<<<<< HEAD
Cache. gets the currently used wrench size casted to a [BoltSize](./tommojproductions.modapi.attachable.boltsize.md)
=======
<<<<<<< HEAD
Cache. gets the currently used wrench size casted to a [BoltSize](./tommojproductions.modapi.attachable.boltsize)
=======
Cache. gets the currently used wrench size casted to a [BoltSize](./tommojproductions.modapi.attachable.boltsize.md)
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static BoltSize getToolWrenchSize_boltSize { get; }
```

#### Property Value

<<<<<<< HEAD
[BoltSize](./tommojproductions.modapi.attachable.boltsize.md)<br>
=======
<<<<<<< HEAD
[BoltSize](./tommojproductions.modapi.attachable.boltsize)<br>
=======
[BoltSize](./tommojproductions.modapi.attachable.boltsize.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **getToolWrenchSize_float**

Cache. gets the currently used wrench size

```csharp
public static float getToolWrenchSize_float { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **getSpannerBoltingSpeed**

Gets the spanner bolting speed wait time.

```csharp
public static float getSpannerBoltingSpeed { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **getRachetBoltingSpeed**

Gets the rachet bolting speed wait time.

```csharp
public static float getRachetBoltingSpeed { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **getActiveBoltMaterial**

Cache. Gets the active bolt material. (green bolt texture)

```csharp
public static Material getActiveBoltMaterial { get; }
```

#### Property Value

Material<br>

### **getMasterAudioGameObject**

Cache. gets the master audio gameobject and caches a reference.

```csharp
public static GameObject getMasterAudioGameObject { get; }
```

#### Property Value

GameObject<br>

### **getPOV**

Cache. gets and stores a reference to the player camera gameobject (parent of player camera). PATH: "PLAYER/Pivot/AnimPivot/Camera/FPSCamera/FPSCamera"

```csharp
public static GameObject getPOV { get; }
```

#### Property Value

GameObject<br>

### **getPlayer**

Cache. gets and stores a reference to the player gameobject. PATH: "PLAYER"

```csharp
public static GameObject getPlayer { get; }
```

#### Property Value

GameObject<br>

### **getFPS**

Cache. gets and stores a reference to the player fps gameobject. PATH: "PLAYER/Pivot/AnimPivot/Camera/FPSCamera"

```csharp
public static GameObject getFPS { get; }
```

#### Property Value

GameObject<br>

### **getPlayerCamera**

cache. gets and stores a reference to the player camera.

```csharp
public static Camera getPlayerCamera { get; }
```

#### Property Value

Camera<br>

### **getGameFolder**

Cache. Gets the full game directory path on the user system.

```csharp
public static string getGameFolder { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **getPlayerHasRatchet**

Cache. Represents if the player is using the ratchet.

```csharp
public static FsmBool getPlayerHasRatchet { get; }
```

#### Property Value

FsmBool<br>

### **getRatchetSwitch**

Cache. Represents if the ratchet is switched. (direction)

```csharp
public static FsmBool getRatchetSwitch { get; }
```

#### Property Value

FsmBool<br>

### **devModeBehaviour**

Represents the dev mode behaviour instance. null if  is .

```csharp
public static DevMode devModeBehaviour { get; internal set; }
```

#### Property Value

<<<<<<< HEAD
[DevMode](./tommojproductions.modapi.devmode.md)<br>
=======
<<<<<<< HEAD
[DevMode](./tommojproductions.modapi.devmode)<br>
=======
[DevMode](./tommojproductions.modapi.devmode.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **levelManager**

Represents modapi behaviour

```csharp
public static LevelManager levelManager { get; internal set; }
```

#### Property Value

<<<<<<< HEAD
[LevelManager](./tommojproductions.modapi.levelmanager.md)<br>
=======
<<<<<<< HEAD
[LevelManager](./tommojproductions.modapi.levelmanager)<br>
=======
[LevelManager](./tommojproductions.modapi.levelmanager.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **getBoltManager**

Cache. Gets The Bolt Manager.

```csharp
public static BoltManager getBoltManager { get; }
```

#### Property Value

<<<<<<< HEAD
[BoltManager](./tommojproductions.modapi.attachable.boltmanager.md)<br>
=======
<<<<<<< HEAD
[BoltManager](./tommojproductions.modapi.attachable.boltmanager)<br>
=======
[BoltManager](./tommojproductions.modapi.attachable.boltmanager.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **getInteractionManager**

Cache. Gets The Interaction Manager.

```csharp
public static InteractionManager getInteractionManager { get; }
```

#### Property Value

<<<<<<< HEAD
[InteractionManager](./tommojproductions.modapi.interactions.interactionmanager.md)<br>
=======
<<<<<<< HEAD
[InteractionManager](./tommojproductions.modapi.interactions.interactionmanager)<br>
=======
[InteractionManager](./tommojproductions.modapi.interactions.interactionmanager.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **getPartManager**

Cache. Gets The Part Manager.

```csharp
public static PartManager getPartManager { get; }
```

#### Property Value

<<<<<<< HEAD
[PartManager](./tommojproductions.modapi.attachable.partmanager.md)<br>
=======
<<<<<<< HEAD
[PartManager](./tommojproductions.modapi.attachable.partmanager)<br>
=======
[PartManager](./tommojproductions.modapi.attachable.partmanager.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **modapiGo**

Represents the gameobject that holds the dev mode behaviour. gameobject is used to detect if game has been re-loaded/changed. used to inject mod api related stuff.

```csharp
public static GameObject modapiGo { get; }
```

#### Property Value

GameObject<br>

### **loaded**

Represents if ModAPI is Loaded or not.

```csharp
public static bool loaded { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **ModClient()**

```csharp
public ModClient()
```

## Methods

### **drawPropertyEdit(String, Double, Int32)**

[GUI] draws a double property that can be edited

```csharp
public static double drawPropertyEdit(string propertyName, double property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property double name

`property` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
the reference double to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
max length of textfield

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **drawPropertyBool(String, Boolean&)**

[GUI] draws a bool that can be edited

```csharp
public static bool drawPropertyBool(string propertyName, Boolean& property)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the property bool name

`property` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>
the reference bool to draw/edit

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if  has changed.

### **drawPropertyBool(String, Boolean)**

[GUI] draws a bool that can be edited

```csharp
public static bool drawPropertyBool(string propertyName, bool property)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the property bool name

`property` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
the reference bool to draw/edit

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **drawProperty(Object)**

[GUI] draws a property.

```csharp
public static void drawProperty(object property)
```

#### Parameters

`property` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
the reference of the property to draw.

### **drawProperty(String)**

[GUI] draws a property.

```csharp
public static void drawProperty(string property)
```

#### Parameters

`property` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the reference of the property to draw.

### **drawProperty(Object, Object)**

[GUI] draws a property.

```csharp
public static void drawProperty(object propertyName, object property)
```

#### Parameters

`propertyName` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The property object name

`property` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
the reference of the property to draw.

### **guiInteract(String, GuiInteractSymbol)**

<<<<<<< HEAD
Displays Interaction text and an optional symbol. Use [ModClient.guiInteractReset()](./tommojproductions.modapi.modclient.md#guiinteractreset) to reset the gui.
=======
<<<<<<< HEAD
Displays Interaction text and an optional symbol. Use [ModClient.guiInteractReset()](./tommojproductions.modapi.modclient#guiinteractreset) to reset the gui.
=======
Displays Interaction text and an optional symbol. Use [ModClient.guiInteractReset()](./tommojproductions.modapi.modclient.md#guiinteractreset) to reset the gui.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static void guiInteract(string text, GuiInteractSymbol guiInteractSymbol)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The text to display.

<<<<<<< HEAD
`guiInteractSymbol` [GuiInteractSymbol](./tommojproductions.modapi.guiinteractsymbol.md)<br>
=======
<<<<<<< HEAD
`guiInteractSymbol` [GuiInteractSymbol](./tommojproductions.modapi.guiinteractsymbol)<br>
=======
`guiInteractSymbol` [GuiInteractSymbol](./tommojproductions.modapi.guiinteractsymbol.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
Whether or not to display a symbol.

### **guiInteractReset()**

Resets the interaction text and symbol. Turns off the interaction.

```csharp
public static void guiInteractReset()
```

### **print(String, Object[])**

Reps modapi print-to-console function

```csharp
public static void print(string format, Object[] args)
```

#### Parameters

`format` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`args` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **getMask(LayerMasks[])**

Gets the layermask. Used to make raycast masks. if no masks are passed. returns all layers (everything) '~0'

```csharp
public static int getMask(LayerMasks[] masks)
```

#### Parameters

<<<<<<< HEAD
`masks` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`masks` [LayerMasks[]](./tommojproductions.modapi.layermasks)<br>
=======
`masks` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
layermasks

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **raycastForBehaviour&lt;T&gt;(LayerMasks[])**

Raycasts for a type of behaviour with a max distance of '1' from the camera at the cursor position.

```csharp
public static T raycastForBehaviour<T>(LayerMasks[] layers)
```

#### Type Parameters

`T`<br>
the type of behaviour to raycast for.

#### Parameters

<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks)<br>
=======
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the layers to raycast on. Note: if nothing is passed, raycasts on all layers.

#### Returns

T<br>
the instance of  if found. if not returns null.

### **raycastForBehaviour&lt;T&gt;(Boolean, LayerMasks[])**

Raycasts for a type of behaviour with a max distance of '1' from the camera.

```csharp
public static T raycastForBehaviour<T>(bool centerOfScreen, LayerMasks[] layers)
```

#### Type Parameters

`T`<br>
the type of behaviour to raycast for.

#### Parameters

`centerOfScreen` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if true. uses the center of the screen regardless where the mouse is.

<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks)<br>
=======
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the layers to raycast on. Note: if nothing is passed, raycasts on all layers.

#### Returns

T<br>
the instance of  if found. if not returns null.

### **raycastForBehaviour&lt;T&gt;(Single, LayerMasks[])**

Raycasts for a type of behaviour from the camera at the cursor position.

```csharp
public static T raycastForBehaviour<T>(float maxDistance, LayerMasks[] layers)
```

#### Type Parameters

`T`<br>
the type of behaviour to raycast for.

#### Parameters

`maxDistance` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the max distance of the ray.

<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks)<br>
=======
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the layers to raycast on. Note: if nothing is passed, raycasts on all layers.

#### Returns

T<br>
the instance of  if found. if not returns null.

### **raycastForBehaviour&lt;T&gt;(Boolean, Single, LayerMasks[])**

Raycasts for a type of behaviour

```csharp
public static T raycastForBehaviour<T>(bool centerOfScreen, float maxDistance, LayerMasks[] layers)
```

#### Type Parameters

`T`<br>
the type of behaviour to raycast for.

#### Parameters

`centerOfScreen` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if true. uses the center of the screen regardless where the mouse is.

`maxDistance` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the max distance of the ray.

<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks)<br>
=======
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the layers to raycast on. Note: if nothing is passed, raycasts on all layers.

#### Returns

T<br>
the instance of  if found. if not returns null.

### **raycast(RaycastHit&, Single, Boolean, LayerMasks[])**

<<<<<<< HEAD
raycasts. uses cached player camera (see: [ModClient.getPlayerCamera](./tommojproductions.modapi.modclient.md#getplayercamera)) for improved performace. mod developers using ModAPI are recommended to use this instead of their own  calls.
=======
<<<<<<< HEAD
raycasts. uses cached player camera (see: [ModClient.getPlayerCamera](./tommojproductions.modapi.modclient#getplayercamera)) for improved performace. mod developers using ModAPI are recommended to use this instead of their own  calls.
=======
raycasts. uses cached player camera (see: [ModClient.getPlayerCamera](./tommojproductions.modapi.modclient.md#getplayercamera)) for improved performace. mod developers using ModAPI are recommended to use this instead of their own  calls.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
public static bool raycast(RaycastHit& raycastHit, float maxDistance, bool centerOfScreen, LayerMasks[] layers)
```

#### Parameters

`raycastHit` RaycastHit&<br>
the raycast hit info.

`maxDistance` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the max distance of the ray.

`centerOfScreen` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if true. uses the center of the screen regardless where the mouse is.

<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
=======
<<<<<<< HEAD
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks)<br>
=======
`layers` [LayerMasks[]](./tommojproductions.modapi.layermasks.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e
the layers to raycast on. Note: if nothing is passed, raycasts on all layers.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the raycast hit anything.

### **addES2Type&lt;T, _ES2Type&gt;()**

Assigns ES2 types to a type.

```csharp
public static void addES2Type<T, _ES2Type>()
```

#### Type Parameters

`T`<br>
The type to link to a ES2 type

`_ES2Type`<br>
The ES2 Type to link to ()

### **setModApiGo(GameObject)**

```csharp
internal static void setModApiGo(GameObject gameObject)
```

#### Parameters

`gameObject` GameObject<br>

### **refreshCache()**

<<<<<<< HEAD
sets  to null. thus next call to [ModClient.instance](./tommojproductions.modapi.modclient.md#instance) will create a new instance.
=======
<<<<<<< HEAD
sets  to null. thus next call to [ModClient.instance](./tommojproductions.modapi.modclient#instance) will create a new instance.
=======
sets  to null. thus next call to [ModClient.instance](./tommojproductions.modapi.modclient.md#instance) will create a new instance.
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

```csharp
internal static void refreshCache()
```

### **getData(GameObject, String)**

finds child object of name  and gets playmaker called, "Data".

```csharp
internal static PlayMakerFSM getData(GameObject go, string childName)
```

#### Parameters

`go` GameObject<br>

`childName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

PlayMakerFSM<br>
"Data" playmakerFsm on child of .

### **getRandomIndex(Int32)**

Gets a random index, 0 - .

```csharp
public static int getRandomIndex(int length)
```

#### Parameters

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the max value the random index can be.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **createParentGameObject(String, Transform)**

Creates a Parent on .

```csharp
public static GameObject createParentGameObject(string parentName, Transform parent)
```

#### Parameters

`parentName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`parent` Transform<br>

#### Returns

GameObject<br>
The Parent .

### **createTextureFromColor(Int32, Int32, Color)**

creates a texure with the color provided.

```csharp
public static Texture2D createTextureFromColor(int width, int height, Color col)
```

#### Parameters

`width` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
width of texture

`height` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
height of texture

`col` Color<br>
the color of the texture

#### Returns

Texture2D<br>
a new texture instance of color param:

### **playSoundAt(Transform, String, String)**

Plays a sound at  world position. if sound is already playing, does nothing.

```csharp
public static void playSoundAt(Transform transform, string soundType, string variantName)
```

#### Parameters

`transform` Transform<br>
the world position to play sound at.

`soundType` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The sound type group. eg =&gt; CarBuilding

`variantName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The sound variant in the soundType group. eg =&gt; Assemble

### **playSoundAtInterupt(Transform, String, String)**

Plays a sound at  world position. if sound is already playing, stops and restarts.

```csharp
public static void playSoundAtInterupt(Transform transform, string soundType, string variantName)
```

#### Parameters

`transform` Transform<br>
the world position to play sound at.

`soundType` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The sound type group. eg =&gt; CarBuilding

`variantName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The sound variant in the soundType group. eg =&gt; Assemble

### **getMasterAudio(String, String)**

Gets the audio source from the master audio gameobject (MasterAudio). path =&gt; / | eg =&gt; CarBuilding/assemble. adds it to a dictionary for for a less performat hit next time. asking for the same path.

```csharp
public static AudioSource getMasterAudio(string soundType, string variantName)
```

#### Parameters

`soundType` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The sound type group. eg =&gt; CarBuilding

`variantName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The sound variant in the soundType group. eg =&gt; assemble

#### Returns

AudioSource<br>

### **unclampedLerp(Single, Single, Single)**

Same logic as , but  is not clamped. to 0 - 1.

```csharp
public static float unclampedLerp(float from, float to, float t)
```

#### Parameters

`from` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

`to` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

`t` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **clampedLerp(Single, Single, Single, Single, Single)**

Same logic as  but defines min and max clamp params for .

```csharp
public static float clampedLerp(float from, float to, float t, float min, float max)
```

#### Parameters

`from` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the start or from value.

`to` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the end or to value.

`t` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the time value.

`min` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
The min value for .

`max` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
The max value for .

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **approximately(Single, Single, Single)**

Same logic as  but with threshold parameter.

```csharp
public static bool approximately(float a, float b, float threshold)
```

#### Parameters

`a` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the a param to compare

`b` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the b param to compare.

`threshold` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **drawGamePartInfo(GamePart)**

draws a gui of info about a game part. (use within an ).

```csharp
public static void drawGamePartInfo(GamePart gp)
```

#### Parameters

<<<<<<< HEAD
`gp` [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart.md)<br>
=======
<<<<<<< HEAD
`gp` [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart)<br>
=======
`gp` [GamePart](./tommojproductions.modapi.gamedatabase.gameparts.gamepart.md)<br>
>>>>>>> d81d60782fd2b57977b0ea21c09acbc0549279ba
>>>>>>> 9ae46d3e26174e1ef950acd6603f89233a1e700e

### **drawPropertyVector3(String, Vector3&)**

[GUI] draws a vector3 that can be edited.

```csharp
public static void drawPropertyVector3(string propertyName, Vector3& vector3)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property vector3 name

`vector3` Vector3&<br>
the reference vector3 to draw/edit

### **drawPropertyVector3(String, Vector3)**

[GUI] draws a vector3 that can be edited.

```csharp
public static Vector3 drawPropertyVector3(string propertyName, Vector3 vector3)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property vector3 name

`vector3` Vector3<br>
the reference vector3 to draw/edit

#### Returns

Vector3<br>

### **drawPropertyEnum&lt;T&gt;(T&)**

[GUI] draws an enum that can be edited as a list of toggles.

```csharp
public static void drawPropertyEnum<T>(T& e)
```

#### Type Parameters

`T`<br>
The type of enum

#### Parameters

`e` T&<br>
Reference enum (selected)

### **drawPropertyEnumVertical&lt;T&gt;(T&)**

[GUI] draws an enum that can be edited as a list of toggles.

```csharp
public static void drawPropertyEnumVertical<T>(T& e)
```

#### Type Parameters

`T`<br>
The type of enum

#### Parameters

`e` T&<br>
Reference enum (selected)

### **drawPropertyEnum&lt;T&gt;(T&, String)**

[GUI] draws an enum that can be edited as a list of toggles.

```csharp
public static void drawPropertyEnum<T>(T& e, string name)
```

#### Type Parameters

`T`<br>
The type of enum

#### Parameters

`e` T&<br>
Reference enum (selected)

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the member enum.

### **drawPropertyEnum&lt;T&gt;(T)**

[GUI] draws an enum that can be edited as a list of toggles.

```csharp
public static T drawPropertyEnum<T>(T e)
```

#### Type Parameters

`T`<br>
The type of enum

#### Parameters

`e` T<br>
Reference enum (selected)

#### Returns

T<br>

### **drawPropertyEnum&lt;T&gt;(T, String)**

[GUI] draws an enum that can be edited as a list of toggles.

```csharp
public static T drawPropertyEnum<T>(T e, string name)
```

#### Type Parameters

`T`<br>
The type of enum

#### Parameters

`e` T<br>
Reference enum (selected)

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The name of the member enum.

#### Returns

T<br>

### **drawPropertyEdit(String, String&, Int32)**

[GUI] draws a property of type [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) that can be edited

```csharp
public static bool drawPropertyEdit(string propertyName, String& property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property name

`property` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>
the reference string to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
max length of textfield (number of letters.)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if  has changed.

### **drawPropertyEdit(String, String, Int32)**

[GUI] draws a property of type [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) that can be edited

```csharp
public static string drawPropertyEdit(string propertyName, string property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property name

`property` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
the reference string to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
max length of textfield (number of letters.)

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
returns the property

### **drawPropertyEdit(String, Int32&, Int32)**

[GUI] draws a property of type [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32) that can be edited

```csharp
public static bool drawPropertyEdit(string propertyName, Int32& property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property int name

`property` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>
the reference int to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
max length of textfield (number of letters.)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if  has changed.

### **drawPropertyEdit(String, Int32, Int32)**

[GUI] draws a int property that can be edited

```csharp
public static float drawPropertyEdit(string propertyName, int property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property int name

`property` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
the reference int to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
max length of textfield

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **drawPropertyEdit(String, Single&, Int32)**

[GUI] draws a property of type [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single) that can be edited

```csharp
public static bool drawPropertyEdit(string propertyName, Single& property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property float name

`property` [Single&](https://docs.microsoft.com/en-us/dotnet/api/system.single&)<br>
the reference float to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
max length of textfield (number of letters.)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if  has changed.

### **drawPropertyEdit(String, Single, Int32)**

[GUI] draws a float property that can be edited

```csharp
public static float drawPropertyEdit(string propertyName, float property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property float name

`property` [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
the reference float to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
max length of textfield

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **drawPropertyEdit(String, Double&, Int32)**

[GUI] draws a property of type [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double) that can be edited

```csharp
public static bool drawPropertyEdit(string propertyName, Double& property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The property double name

`property` [Double&](https://docs.microsoft.com/en-us/dotnet/api/system.double&)<br>
the reference double to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
max length of textfield (number of letters.)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if  has changed.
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
