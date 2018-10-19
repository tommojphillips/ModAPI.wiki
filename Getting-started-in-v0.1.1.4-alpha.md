# Getting starting in Mod Api v0.1.1.4 is quite simple.
***
* There are a few things you need before you can get started with creating a new part:
>## Requirements:
>1. A Steam copy of [My Summer Car](https://store.steampowered.com/app/516750/My_Summer_Car/)
>2. Latest version of [MSC Mod Loader](https://github.com/piotrulos/MSCModLoader/releases/latest) by piotrulos
>3. Good understanding of C# 
>4. An understanding of [ModLoader](http://my-summer-car.ml/docs/html/f8b2ac71-d27f-42aa-9d98-fc36e2ba5ac2.htm).
>5. A good idea for a part.
***
>## Links:
>* https://github.com/piotrulos/MSCModLoader/wiki/How-to-create-and-use-Asset-Bundles
>* https://github.com/piotrulos/MSCModLoader/wiki/Detailed---location-when-debugging-API's-for-mods
***
>* To create a part in my summer car you will need to create a new class that _derives_ from `ModApi.Attachable.Part`:
>```csharp
>using ModApi.Attachable.Part;
>
>public class TruckEnginePart : Part
>{
>
>}
>```
***
>* You will need to implement the abstract class:
>```csharp
>using ModApi.Attachable.Part;
>
>public class TruckEnginePart : Part
>{
>        public TruckEngine(PartSaveInfo inPartSaveInfo, Trigger inPartTrigger, Vector3 inPartPosition, Quaternion inPartRotation, GameObject part, GameObject parent) :
>        base(inPartSaveInfo, part, parent, inPartTrigger, inPartPosition, inPartRotation)
>        {
>            // This is where you would add components to 'RigidPart' And/Or 'ActivePart'
>        }
>
>        protected override PartSaveInfo defaultPartSaveInfo => new PartSaveInfo() // Set default part settings here: this will be loaded if no save is found.
>        {
>            installed = false,
>            position = new Vector3(-20.7f, 10, 10.9f),
>            rotation = Quaternion.Euler(0, 90, 90),
>        };
>        protected override GameObject rigidPart // The installed/fixed part.
>        {
>            get;
>            set;
>       }
>        protected override GameObject activePart // The free/pickable part.
>       {
>            get;
>            set;
>        }
>
>        protected override void assemble(bool startUp = false)
>        {
>            // do stuff on assemble.
>            base.assemble(startUp); // if you want assemble function, you need to call base!
>        }
>
>        protected override void disassemble(bool startup = false)
>        {
>            // do stuff on dissemble.
>            base.disassemble(startup); // if you want dissemble function, you need to call base!
>        }
>}
>```
***
>* After creating a new class that derives from `ModApi.Attachable.Part` and implementing abstract class, head over to your `Mod` and 'OnLoad' you should load the asset and create a new instance of the new class you created, "TruckEngine" _**NOTE ModAPI expects the part to have a collider and rigidbody attached before passing to the derived class.**_
>```csharp
>public override void OnLoad()
>{
>    // Loading the asset bundle that contains the prefab.
>    AssetBundle bundle = LoadAssets.LoadBundle(this, "truck_engine.unity3d");
>    // Loading prefab.
>    GameObject truckEngineGo = bundle.LoadAsset("truckengine.prefab") as GameObject;
>    // Get an instance of the parent for the part; The object that the part 'installs' to. (in this case, the satsuma)
>    GameObject parent = GameObject.Find("SATSUMA(557kg, 248)");
>    // Create a trigger for the part. _**NOTE ModAPI expects the part to have a collider and rigidbody attached before passing to the derived class.**_
>    Trigger trigger = new Trigger("TruckEngineTrigger", parent, new Vector3(0.0f, 1.3f, -0.3f), Quaternion.Euler(0, 0, 0), new Vector3(1f, 1f, 1f), false);
>    // Create the truck engine part: 
>    TruckEnginePart truckEnginePart = new TruckEnginePart(null, trigger, new Vector3(0.0f, 0.63f, 1.5f), new Quaternion(0, 90, 90, 0), truckEngineGo, parent);
>}
>```
>* As i passed `null` as the first parameter in the initialization of `TruckEnginePart`, ModApi will always load the default values for the part, `TruckEnginePart`.