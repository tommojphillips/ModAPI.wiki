# ModClient

Namespace: TommoJProductions.ModApi

```csharp
public class ModClient
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/Object) → [ModClient](./ModClient)

## Fields

### **VERSION**

```csharp
public static string VERSION;
```

## Properties

### **instance**

```csharp
public static ModClient instance { get; }
```

#### Property Value

[ModClient](./ModClient)<br>

### **assembleAudio**

```csharp
public static AudioSource assembleAudio { get; }
```

#### Property Value

AudioSource<br>

### **disassembleAudio**

```csharp
public static AudioSource disassembleAudio { get; }
```

#### Property Value

AudioSource<br>

### **screwAudio**

```csharp
public static AudioSource screwAudio { get; }
```

#### Property Value

AudioSource<br>

### **guiDisassemble**

```csharp
public static FsmBool guiDisassemble { get; }
```

#### Property Value

FsmBool<br>

### **guiDisassembleBool**

```csharp
public static bool guiDisassembleBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **guiAssemble**

```csharp
public static FsmBool guiAssemble { get; }
```

#### Property Value

FsmBool<br>

### **guiAssembleBool**

```csharp
public static bool guiAssembleBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **guiUse**

```csharp
public static FsmBool guiUse { get; }
```

#### Property Value

FsmBool<br>

### **guiUseBool**

```csharp
public static bool guiUseBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **guiInteraction**

```csharp
public static FsmString guiInteraction { get; }
```

#### Property Value

FsmString<br>

### **guiInteractionBool**

```csharp
public static string guiInteractionBool { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **guiDrive**

```csharp
public static FsmBool guiDrive { get; }
```

#### Property Value

FsmBool<br>

### **guiDriveBool**

```csharp
public static bool guiDriveBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **playerInMenu**

```csharp
public static FsmBool playerInMenu { get; }
```

#### Property Value

FsmBool<br>

### **playerInMenuBool**

```csharp
public static bool playerInMenuBool { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **playerCurrentVehicle**

```csharp
public static FsmString playerCurrentVehicle { get; }
```

#### Property Value

FsmString<br>

### **getMode**

```csharp
public static PlayerMode getMode { get; }
```

#### Property Value

[PlayerMode](./PlayerMode)<br>

### **loadedParts**

```csharp
public static List<Part> loadedParts { get; }
```

#### Property Value

[List&lt;Part&gt;](https://docs.microsoft.com/en-us/dotnet/api/List`1)<br>

### **loadedBolts**

```csharp
public static List<Bolt> loadedBolts { get; }
```

#### Property Value

[List&lt;Bolt&gt;](https://docs.microsoft.com/en-us/dotnet/api/List`1)<br>

### **getHandPickUpFsm**

```csharp
public static PlayMakerFSM getHandPickUpFsm { get; }
```

#### Property Value

PlayMakerFSM<br>

### **getPickedUpGameObject**

```csharp
public static FsmGameObject getPickedUpGameObject { get; }
```

#### Property Value

FsmGameObject<br>

### **getRaycastHitGameObject**

```csharp
public static FsmGameObject getRaycastHitGameObject { get; }
```

#### Property Value

FsmGameObject<br>

### **isInHandMode**

```csharp
public static bool isInHandMode { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **isHandEmpty**

```csharp
public static bool isHandEmpty { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **getModsFolderFi**

```csharp
public static FieldInfo getModsFolderFi { get; }
```

#### Property Value

[FieldInfo](https://docs.microsoft.com/en-us/dotnet/api/FieldInfo)<br>

### **getModsFolder**

```csharp
public static string getModsFolder { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **getToolWrenchSize_boltSize**

```csharp
public static BoltSize getToolWrenchSize_boltSize { get; }
```

#### Property Value

[BoltSize](./BoltSize)<br>

### **getToolWrenchSize_float**

```csharp
public static float getToolWrenchSize_float { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **getSpannerBoltingSpeed**

```csharp
public static float getSpannerBoltingSpeed { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **getRachetBoltingSpeed**

```csharp
public static float getRachetBoltingSpeed { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **getActiveBoltMaterial**

```csharp
public static Material getActiveBoltMaterial { get; }
```

#### Property Value

Material<br>

### **getMasterAudioGameObject**

```csharp
public static GameObject getMasterAudioGameObject { get; }
```

#### Property Value

GameObject<br>

### **getPOV**

```csharp
public static GameObject getPOV { get; }
```

#### Property Value

GameObject<br>

### **getPlayer**

```csharp
public static GameObject getPlayer { get; }
```

#### Property Value

GameObject<br>

### **getFPS**

```csharp
public static GameObject getFPS { get; }
```

#### Property Value

GameObject<br>

### **getPlayerCamera**

```csharp
public static Camera getPlayerCamera { get; }
```

#### Property Value

Camera<br>

### **getGameFolder**

```csharp
public static string getGameFolder { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

### **getPlayerHasRatchet**

```csharp
public static FsmBool getPlayerHasRatchet { get; }
```

#### Property Value

FsmBool<br>

### **getRatchetSwitch**

```csharp
public static FsmBool getRatchetSwitch { get; }
```

#### Property Value

FsmBool<br>

### **devModeBehaviour**

```csharp
public static DevMode devModeBehaviour { get; internal set; }
```

#### Property Value

[DevMode](./DevMode)<br>

### **levelManager**

```csharp
public static LevelManager levelManager { get; internal set; }
```

#### Property Value

[LevelManager](./LevelManager)<br>

### **getBoltManager**

```csharp
public static BoltManager getBoltManager { get; }
```

#### Property Value

[BoltManager](./BoltManager)<br>

### **getInteractionManager**

```csharp
public static InteractionManager getInteractionManager { get; }
```

#### Property Value

[InteractionManager](./InteractionManager)<br>

### **getPartManager**

```csharp
public static PartManager getPartManager { get; }
```

#### Property Value

[PartManager](./PartManager)<br>

### **modapiGo**

```csharp
public static GameObject modapiGo { get; }
```

#### Property Value

GameObject<br>

### **loaded**

```csharp
public static bool loaded { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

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

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property double name

`property` [Double](https://docs.microsoft.com/en-us/dotnet/api/Double)<br>
the reference double to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
max length of textfield

#### Returns

[Double](https://docs.microsoft.com/en-us/dotnet/api/Double)<br>

### **drawPropertyBool(String, Boolean&)**

[GUI] draws a bool that can be edited

```csharp
public static bool drawPropertyBool(string propertyName, Boolean& property)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
the property bool name

`property` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/Boolean&)<br>
the reference bool to draw/edit

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
if  has changed.

### **drawPropertyBool(String, Boolean)**

[GUI] draws a bool that can be edited

```csharp
public static bool drawPropertyBool(string propertyName, bool property)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
the property bool name

`property` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
the reference bool to draw/edit

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **drawProperty(Object)**

[GUI] draws a property.

```csharp
public static void drawProperty(object property)
```

#### Parameters

`property` [Object](https://docs.microsoft.com/en-us/dotnet/api/Object)<br>
the reference of the property to draw.

### **drawProperty(String)**

[GUI] draws a property.

```csharp
public static void drawProperty(string property)
```

#### Parameters

`property` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
the reference of the property to draw.

### **drawProperty(Object, Object)**

[GUI] draws a property.

```csharp
public static void drawProperty(object propertyName, object property)
```

#### Parameters

`propertyName` [Object](https://docs.microsoft.com/en-us/dotnet/api/Object)<br>
The property object name

`property` [Object](https://docs.microsoft.com/en-us/dotnet/api/Object)<br>
the reference of the property to draw.

### **guiInteract(String, GuiInteractSymbol)**

Displays Interaction text and an optional symbol. Use [ModClient.guiInteractReset()](./ModClient#guiinteractreset) to reset the gui.

```csharp
public static void guiInteract(string text, GuiInteractSymbol guiInteractSymbol)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The text to display.

`guiInteractSymbol` [GuiInteractSymbol](./GuiInteractSymbol)<br>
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

`format` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

`args` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/Object[])<br>

### **getMask(LayerMasks[])**

Gets the layermask. Used to make raycast masks. if no masks are passed. returns all layers (everything) '~0'

```csharp
public static int getMask(LayerMasks[] masks)
```

#### Parameters

`masks` [LayerMasks[]](./LayerMasks[])<br>
layermasks

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **raycastForBehaviour&lt;T&gt;(LayerMasks[])**

Raycasts for a type of behaviour with a max distance of '1' from the camera at the cursor position.

```csharp
public static T raycastForBehaviour<T>(LayerMasks[] layers)
```

#### Type Parameters

`T`<br>
the type of behaviour to raycast for.

#### Parameters

`layers` [LayerMasks[]](./LayerMasks[])<br>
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

`centerOfScreen` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
if true. uses the center of the screen regardless where the mouse is.

`layers` [LayerMasks[]](./LayerMasks[])<br>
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

`maxDistance` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the max distance of the ray.

`layers` [LayerMasks[]](./LayerMasks[])<br>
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

`centerOfScreen` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
if true. uses the center of the screen regardless where the mouse is.

`maxDistance` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the max distance of the ray.

`layers` [LayerMasks[]](./LayerMasks[])<br>
the layers to raycast on. Note: if nothing is passed, raycasts on all layers.

#### Returns

T<br>
the instance of  if found. if not returns null.

### **raycast(RaycastHit&, Single, Boolean, LayerMasks[])**

raycasts. uses cached player camera (see: [ModClient.getPlayerCamera](./ModClient#getplayercamera)) for improved performace. mod developers using ModAPI are recommended to use this instead of their own  calls.

```csharp
public static bool raycast(RaycastHit& raycastHit, float maxDistance, bool centerOfScreen, LayerMasks[] layers)
```

#### Parameters

`raycastHit` RaycastHit&<br>
the raycast hit info.

`maxDistance` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the max distance of the ray.

`centerOfScreen` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
if true. uses the center of the screen regardless where the mouse is.

`layers` [LayerMasks[]](./LayerMasks[])<br>
the layers to raycast on. Note: if nothing is passed, raycasts on all layers.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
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

sets  to null. thus next call to [ModClient.instance](./ModClient#instance) will create a new instance.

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

`childName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

#### Returns

PlayMakerFSM<br>
"Data" playmakerFsm on child of .

### **getRandomIndex(Int32)**

Gets a random index, 0 - .

```csharp
public static int getRandomIndex(int length)
```

#### Parameters

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
the max value the random index can be.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>

### **createParentGameObject(String, Transform)**

Creates a Parent on .

```csharp
public static GameObject createParentGameObject(string parentName, Transform parent)
```

#### Parameters

`parentName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>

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

`width` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
width of texture

`height` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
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

`soundType` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The sound type group. eg =&gt; CarBuilding

`variantName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The sound variant in the soundType group. eg =&gt; Assemble

### **playSoundAtInterupt(Transform, String, String)**

Plays a sound at  world position. if sound is already playing, stops and restarts.

```csharp
public static void playSoundAtInterupt(Transform transform, string soundType, string variantName)
```

#### Parameters

`transform` Transform<br>
the world position to play sound at.

`soundType` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The sound type group. eg =&gt; CarBuilding

`variantName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The sound variant in the soundType group. eg =&gt; Assemble

### **getMasterAudio(String, String)**

Gets the audio source from the master audio gameobject (MasterAudio). path =&gt; / | eg =&gt; CarBuilding/assemble. adds it to a dictionary for for a less performat hit next time. asking for the same path.

```csharp
public static AudioSource getMasterAudio(string soundType, string variantName)
```

#### Parameters

`soundType` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The sound type group. eg =&gt; CarBuilding

`variantName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The sound variant in the soundType group. eg =&gt; assemble

#### Returns

AudioSource<br>

### **unclampedLerp(Single, Single, Single)**

Same logic as , but  is not clamped. to 0 - 1.

```csharp
public static float unclampedLerp(float from, float to, float t)
```

#### Parameters

`from` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

`to` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

`t` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **clampedLerp(Single, Single, Single, Single, Single)**

Same logic as  but defines min and max clamp params for .

```csharp
public static float clampedLerp(float from, float to, float t, float min, float max)
```

#### Parameters

`from` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the start or from value.

`to` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the end or to value.

`t` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the time value.

`min` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
The min value for .

`max` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
The max value for .

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **approximately(Single, Single, Single)**

Same logic as  but with threshold parameter.

```csharp
public static bool approximately(float a, float b, float threshold)
```

#### Parameters

`a` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the a param to compare

`b` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the b param to compare.

`threshold` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>

### **drawGamePartInfo(GamePart)**

draws a gui of info about a game part. (use within an ).

```csharp
public static void drawGamePartInfo(GamePart gp)
```

#### Parameters

`gp` [GamePart](./GamePart)<br>

### **drawPropertyVector3(String, Vector3&)**

[GUI] draws a vector3 that can be edited.

```csharp
public static void drawPropertyVector3(string propertyName, Vector3& vector3)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property vector3 name

`vector3` Vector3&<br>
the reference vector3 to draw/edit

### **drawPropertyVector3(String, Vector3)**

[GUI] draws a vector3 that can be edited.

```csharp
public static Vector3 drawPropertyVector3(string propertyName, Vector3 vector3)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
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

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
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

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The name of the member enum.

#### Returns

T<br>

### **drawPropertyEdit(String, String&, Int32)**

[GUI] draws a property of type [String](https://docs.microsoft.com/en-us/dotnet/api/String) that can be edited

```csharp
public static bool drawPropertyEdit(string propertyName, String& property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property name

`property` [String&](https://docs.microsoft.com/en-us/dotnet/api/String&)<br>
the reference string to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
max length of textfield (number of letters.)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
if  has changed.

### **drawPropertyEdit(String, String, Int32)**

[GUI] draws a property of type [String](https://docs.microsoft.com/en-us/dotnet/api/String) that can be edited

```csharp
public static string drawPropertyEdit(string propertyName, string property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property name

`property` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
the reference string to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
max length of textfield (number of letters.)

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
returns the property

### **drawPropertyEdit(String, Int32&, Int32)**

[GUI] draws a property of type [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32) that can be edited

```csharp
public static bool drawPropertyEdit(string propertyName, Int32& property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property int name

`property` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/Int32&)<br>
the reference int to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
max length of textfield (number of letters.)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
if  has changed.

### **drawPropertyEdit(String, Int32, Int32)**

[GUI] draws a int property that can be edited

```csharp
public static float drawPropertyEdit(string propertyName, int property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property int name

`property` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
the reference int to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
max length of textfield

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **drawPropertyEdit(String, Single&, Int32)**

[GUI] draws a property of type [Single](https://docs.microsoft.com/en-us/dotnet/api/Single) that can be edited

```csharp
public static bool drawPropertyEdit(string propertyName, Single& property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property float name

`property` [Single&](https://docs.microsoft.com/en-us/dotnet/api/Single&)<br>
the reference float to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
max length of textfield (number of letters.)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
if  has changed.

### **drawPropertyEdit(String, Single, Int32)**

[GUI] draws a float property that can be edited

```csharp
public static float drawPropertyEdit(string propertyName, float property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property float name

`property` [Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>
the reference float to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
max length of textfield

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/Single)<br>

### **drawPropertyEdit(String, Double&, Int32)**

[GUI] draws a property of type [Double](https://docs.microsoft.com/en-us/dotnet/api/Double) that can be edited

```csharp
public static bool drawPropertyEdit(string propertyName, Double& property, int maxLength)
```

#### Parameters

`propertyName` [String](https://docs.microsoft.com/en-us/dotnet/api/String)<br>
The property double name

`property` [Double&](https://docs.microsoft.com/en-us/dotnet/api/Double&)<br>
the reference double to draw/edit

`maxLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/Int32)<br>
max length of textfield (number of letters.)

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/Boolean)<br>
if  has changed.
