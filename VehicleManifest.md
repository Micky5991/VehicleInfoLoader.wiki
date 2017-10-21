## What is _VehicleManifest_?
This class contains all references to information about vehicles and serves as an automatic loader and cache for all requested manifests.

**[Sourcecode](https://github.com/Micky5991/VehicleInfoLoader/blob/master/Data/VehicleManifest.cs)**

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

public Dictionary<string, int> bones;
public float maxSpeed;
public float maxBraking;
public float maxTraction;
public float maxAcceleration;
public float _0xBFBA3BA79CFF7EBF;
public float _0x53409B5163D5B846;
public float _0xC6AD107DDC9054CC;
public float _0x5AA3F878A178C4FC;
public int maxNumberOfPassengers;
public int maxOccupants;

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

public bool HasBone(string boneName);
public bool HasBone(int boneIndex);
public IEnumerable<string> GetBoneNames();
public IEnumerable<int> GetBoneIndexes();
```

## Examples
### Get VehicleManifest about vehicle
```CSHARP
// Get by VehicleHash
var manifest = VehicleInfoLoader.Get(VehicleHash.T20);

// Get by vehiclename
var manifest = VehicleInfoLoader.Get("t20");

// Get by vehicle object from GT-MP
var vehicle = API.createVehicle(VehicleHash.T20, player.position, player.rotation, 1, 1);
var manifest = VehicleInfoLoader.Get(vehicle);
// or even simpler
var manifest = vehicle.Manifest();
```
#### Get your needed information asynchronously
You can get all a vehiclemanifest asynchronously with `GetAsync()`.
```CSHARP
VehicleManifest manifest = await VehicleInfoLoader.GetAsync(VehicleHash.T20);

// Or with an extension
Vehicle vehicle = API.createVehicle(VehicleHash.T20, new Vector3(10.0f, 10.0f, 10.0f), new Vector3(0,0,0), 0, 0);
VehicleManifest manifest = await vehicle.ManifestAsync();
```

### Get information about the tiremod 5
```CSHARP
VehicleMod mod = VehicleInfoLoader.Get(VehicleHash.T20).Mod(23, 5); 
// OR
VehicleMod mod = VehicleInfoLoader.Get(VehicleHash.T20).ModType(23).Mod(5); 
```

### Get all available mods by type
```CSHARP
IEnumerable<VehicleMod> mods = VehicleInfoLoader.Get(VehicleHash.T20).Mods(23);
```