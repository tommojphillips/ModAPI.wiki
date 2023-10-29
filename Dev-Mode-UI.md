## Mod API Developer Mode
The Dev UI is used to edit the position and rotation of the parts, bolts and triggers that you create.

### Enabling developer mode
- Toggle Command Alias are `-t` and `toggle`
- Toggle developer mode:
![dev mode toggle command](https://github.com/tommojphillips/ModAPI/assets/39871058/84c75cf1-5a71-4e16-bae4-ad75f7b8b8b1)
- You should see a response in the console:
![dev mode toggle command repsonse ON](https://github.com/tommojphillips/ModAPI/assets/39871058/4c937411-88af-4fc6-aa30-abce2f5d84e8)

- If running a `DEBUG` version of ModAPI, Developer Mode will be on by default.

### Developer Mode UI
- Use the keybind, LCTRL + P while looking at a part to open the part inspection UI, or you could search for it in the "List ModAPI Parts" Section on the Developer Menu.
- If the part is assembled via type: `Joint`, You must uninstall the part to modify the trigger transform. Or you could temporarily change the `AssemblyType` to something other than `Joint` while editing the trigger transform.  
- You can change the `AssemblyType` in the UI with the part uninstalled.

Main Menu Dev UI

![dev mode menu](https://github.com/tommojphillips/ModAPI/assets/39871058/647f5da8-3489-43e0-af71-9eb897c09616)

Part Inspector

![Part Inspector UI](https://github.com/tommojphillips/ModAPI/assets/39871058/58f9d341-a6cd-464e-9673-50133a8a119f)

Bolt Inspector

![Bolt Inspector UI](https://github.com/tommojphillips/ModAPI/assets/39871058/d148ef3f-5528-40cc-b168-7d1ed6668728)
