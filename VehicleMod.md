## What is _VehicleMod_?
These objects contain names and flags about a single vehiclemod.

**[Sourcecode](https://github.com/Micky5991/VehicleInfoLoader/blob/master/Data/VehicleMod.cs)**

## Structure
```CSHARP
public string name;
public string localizedName;
public string[] flags;
```

## Examples

**1. Get an object of VehicleMod**
```CSHARP
var mod = VehicleInfoLoader.Get(VehicleHash.T20).Mod(23, 5);

// Use it to display the localized name
API.sendChatMessageToAll("Vehiclemod: " + mod.localizedName);
```

**2. Get all chrome tires**
```CSHARP
List<VehicleMod> chrome = new List<VehicleMod>();
foreach(var mod in VehicleInfoLoader.Get(VehicleHash.T20).Mods(23)) {
    if(mod.HasFlag("chrome")) chrome.Add(mod);
}
```