# Getting started with ModAPI v0.2.1
- Contents
    - [Creating and importing an asset bundle](#Creating-and-importing-an-asset-bundle)
    - [Creating a Part](#Creating-a-Part)
    - [Creating a Trigger](#Creating-a-Trigger)
***
* There are a few things you need before you can get started with creating a new part:
## Requirements:
1. A Steam copy of [My Summer Car](https://store.steampowered.com/app/516750/My_Summer_Car/)
2. Install [MSC Mod Loader](https://github.com/piotrulos/MSCModLoader/releases/latest) by piotrulos. PRO is not supported.
3. Install [ModAPI](https://github.com/tommojphillips/ModAPI/blob/master/README.md#installation)
4. A good understanding of C#, [Unity 5.0.0f1](https://docs.unity3d.com/500/Documentation/Manual/index.html), and [ModLoader](http://my-summer-car.ml/docs/html/f8b2ac71-d27f-42aa-9d98-fc36e2ba5ac2.htm).
5. A part idea.

## Creating and importing an asset bundle.
- First, You will have to import a model in to the game, to do that you will have to create an asset bundle. See: [How to create and use asset bundles](https://github.com/piotrulos/MSCModLoader/wiki/How-to-create-and-use-Asset-Bundles)
- To load an asset bundle, it would look something like this:
```cs
using UnityEngine;
using MSCLoader;
using TommoJProductions.ModApi.Attachable;

public class Demo : Mod
{
    ...
    ...
    ...

    public void OnLoad()
    {
        // Load the asset bundle that you created.
        AssetBundle ab = MSCLoader.LoadAssets.LoadBundle(this,"part.unity3d");
        // Load the prefab.
        GameObject prefab = ab.LoadAsset<GameObject>("test.prefab");
        // unload the asset bundle after loading all objects.
        ab.Unload(false);
        
        ...
        ...
        ...
    }
}
```

## Creating a Part
- With the new ModAPI Structure ( > 0.1.2.*), you don't have to create a new class for every [Part](https://github.com/tommojphillips/ModAPI/wiki/Part) now. You can still do that to create your own parts with custom logic, as Part is completely overridable when derived from!
- See [Part Settings](https://github.com/tommojphillips/ModAPI/wiki/PartSettings#fields) for a list of all settings. 
- To create a part, it would look something like this:
```cs
using UnityEngine;
using MSCLoader;
using TommoJProductions.ModApi.Attachable;

public class Demo : Mod
{
    ...
    ...
    ...

    public void OnLoad()
    {
        ...
        ...
        ...

        // Instantiate the object.
        Gameobject go = Object.Instantiate(prefab);
        
        // Create the trigger data for the part. Make sure the name is UNIQUE!
        TriggerData triggerData = TriggerData.createTriggerData("testTriggerData");

        // Create the Part
        Part part = go.AddComponent<Part>();
        
        // Add default save data
        part.defaultSaveInfo.position = new Vector3(-9.7f, 0, 6.2f); // kitchen room

        // Create Part Settings
        PartSettings settings = new PartSettings()
        {
            autoSave = true
        }

        // Initialize the part.
        part.initPart(triggerData, settings);  
        
        ...
        ...
        ...  
    }        
}
```

## Creating a Trigger
- A [Trigger](https://github.com/tommojphillips/ModAPI/wiki/Trigger) is used to create an install point for a part to attach to. It can be parented on any gameobject, eg => The Satsuma, Another part, A static gameobject, etc.
- [Part](https://github.com/tommojphillips/ModAPI/wiki/Part)s can only be installed to [Triggers](https://github.com/tommojphillips/ModAPI/wiki/Trigger) with the same [TriggerData](https://github.com/tommojphillips/ModAPI/wiki/TriggerData).

```cs
using UnityEngine;
using MSCLoader;
using TommoJProductions.ModApi.Attachable;

public class Demo : Mod
{
    ...
    ...
    ...

    public void OnLoad()
    {
        ...
        ...
        ...

        // Get an instance of the parent for the part; The object that the part 'installs' to. (in this case, the satsuma)
        GameObject parent = GameObject.Find("SATSUMA(557kg, 248)");
    
        // Create trigger for the part.
        TriggerSettings triggerSettings = new TriggerSettings() 
        {
            triggerID = "testTrigger",
            triggerData = triggerData,
            triggerPosition = new Vector3(0.0f, 1.3f, -0.3f)
        };
    
        Trigger trigger = new Trigger(parent, triggerSettings);
    }
}
```