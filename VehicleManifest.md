## What is the VehicleManifest?
This class contains all references to information about vehicles and serves as an automatic loader and cache for all requested manifests.

**[Sourcecode](https://github.com/Micky5991/VehicleInfoLoader/blob/master/data/VehicleManifest.cs)**

## Structure
```CSHARP
public VehicleHash hash;
public string name;
public string displayName;
public string localizedName;
public string manufacturerName;
public string localizedManufacturer;
public int vehicleClass;
public string vehicleClassName;
public string localizedVehicleClass;
public bool convertible;
public bool electric;
public bool trailer;
public bool neon;
public VehicleDimensions dimensions;
public string[] rewards;

public bool HasMods;
public IEnumerable<int> ModTypes;

public bool HasMod(int type, int mod=0);
public VehicleModType ModType(int type);
public VehicleMod Mod(int type, int mod);
public IEnumerable<int> ModIds(int type);
public IEnumerable<VehicleMod> Mods(int type);

public bool HasLiveries;
public IEnumerable<int> LiveryIds;
public IEnumerable<Livery> Liveries;
public int LiveryCount;

public bool HasLivery(int id);
public Livery Livery(int id);
```

## Examples
### Get information about the tiremod 5
```CSHARP
VehicleMod mod = VehicleInfo.Get(VehicleHash.T20).Mod(23, 5); 
// OR
VehicleMod mod = VehicleInfo.Get(VehicleHash.T20).ModType(23).Mod(5); 
```

### Get all available mods by type
```CSHARP
IEnumerable<VehicleMod> mods = VehicleInfo.Get(VehicleHash.T20).Mods(23);
```