## What is the _VehicleModType_?
This contains the amount of mods available in this type and a method to receive a specific mod.

**[Sourcecode](https://github.com/Micky5991/VehicleInfoLoader/blob/master/data/VehicleModType.cs)**

## Structure
```CSHARP
public int amount;

public VehicleMod Mod(int mod);
public bool HasMod(int mod);
```