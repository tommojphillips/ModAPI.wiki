## Packages
- Packages hold GameObjects inside them until the player opens it.

- Currently there are 2 types of packages:
    - [Cardboard Box](CardboardBox) - When opened, the parts spawn, the sheets fall around the parts inside and after a short while they start disappearing.
![ModAPI CardboardBox](https://github.com/tommojphillips/ModAPI/assets/39871058/742e6ab2-e0dc-435c-89c8-6b1223ea8f0d)
    - [Crate](Crate) - The player has to pry each corner of each panel. 1 panel has to be completely pried before the parts spawn inside. 
![ModAPI Crate](https://github.com/tommojphillips/ModAPI/assets/39871058/f9c525c7-c7a8-4ad9-8381-d32771a46e0f)

- See [Package Settings](PackageSettings#fields) for a list of all settings for a packge.
- Parts packed inside a package must be initialized first!
- Package.createPackage Signature
```cs
public virtual void createPackage(params GameObject[] objects)
```

- Package settings initialization would look something like this:
```cs
PackageSettings packageSettings = new PackageSettings()
{
    name = "Package(xxxxx)", // Package name
    position = new Vector3(-9.7f, 0, 6.2f), // Package spawn position.
    rotation = new Vector3(0, 180, 0), // Package spawn rotation.
    scale = new Vector3(1.8f, 1.8f, 0.9f), // Package Scale.
    partPositions = new Vector3[] // Position of part/s inside the package.
    {
         new Vector3(0.0925f, 0, 0.075f),
     },
     partRotations = new Vector3[] // Rotation of part/s inside the package.
     {
         new Vector3(90, 0, 0),
     }
};
```

- Creating a Cardboard Box
```cs

CardboardBox cardboardBox = new CardboardBox(packageSettings);
cardboardBox.createPackage(part);

```

- Creating a Crate
```cs

Crate crate = new Crate(packageSettings);
crate.createPackage(part);

```

- If you would like to spawn your parts in a package only when there is no save data present and when using the autosave feature, You could check if Part.[doesSaveDataExist](https://github.com/tommojphillips/ModAPI/wiki/Part#doessavedataexist) is false.
```cs

if (part.doesSaveDataExist() == false)
{
    Crate crate = new Crate(packageSettings);
    crate.createPackage(part);
}

```