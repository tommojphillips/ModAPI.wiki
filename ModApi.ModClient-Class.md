Represents useful properties for interacting with My Summer Car and PlayMaker.

### Syntax
```cs
public static class ModClient
```

**The `ModClient` type exposes the following members**

### Properties
Name         | Description
------------ | ----------------
[version](https://github.com/tommojphillips/ModAPI/wiki/ModApi.ModClient.version-Property) | Represents the version of the api.
[assembleAudio](https://github.com/tommojphillips/ModAPI/wiki/ModApi.ModClient.assembleAudio-Property) | Represents the assemble audio source.
disassembleAudio | Represents the disassemble audio source.
guiAssemble | Represents whether the gui assemble icon is shown or not. (Tick Symbol)
guiUse | Represents whether or not the gui use icon is shown. (Hand Symbol)
guiInteraction | Represents whether or not to display gui interaction text.
getMode | Gets the current player mode, 

### Methods
Name            | Description
--------------- | ----------------
guiInteract     | Displays an interaction text and optional hand symbol. If no parameters are passed into the method (default parameters), turns off the interaction.
isPlayerHolding | Checks if player is holding the GameObject.
isOnLayer       | Checks if the gameobject is on the layer.
sendChildrenToLayer | Sends all children of game object to layer.
sendToLayer | Sends a gameobject to the desired layer.
layer | Returns the layer index number.
name | Returns the name of the layer.