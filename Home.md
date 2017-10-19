## Welcome to the VehicleInfoLoader wiki!
In this wiki you can get all necessary information about this library and how to use it for your advantage.

## Getting started
### Installation
**Requirements**
* [Newtonsoft.JSON 10.0.2](https://www.nuget.org/packages/Newtonsoft.Json/10.0.2) *(Already supplied by GT-MP)*
* [Micky5991/GT-MP-vehicleInfo](https://github.com/Micky5991/GT-MP-vehicleInfo/releases)

**Steps**
1. Download the [latest version of the VehicleInfoLoader.dll](https://github.com/Micky5991/VehicleInfoLoader/releases/latest)
2. Paste the dll into the root GT-MP-serverfolder
3. Add the assembly to your meta.xml `<assembly ref="VehicleInfoLoader.dll" />`
4. Get the [appropiate version of Micky5991/GT-MP-vehicleInfo](https://github.com/Micky5991/GT-MP-vehicleInfo/releases)
5. Unpack the full zip file in the subfolder **vehicleinfo** of your serverfolder.
6. Add a reference to that VehicleInfo.dll in your Project --> [Tutorial for VisualStudio](https://msdn.microsoft.com/en-us/library/wkze6zky.aspx)

## Setup
### Namespace references
The easiest way to use this script is with an IDE, Visual Studio for example. But if you need the Namespaces, they  are listed down here.

```CSHARP
using VehicleInfoLoader;
using VehicleInfoLoader.Data;
```

### Settings
There are some settings available to change the behaviour of this script.

**The settings should be applied in the constructor of the mainclass, otherwise they aren't loaded properly**

```CSHARP
VehicleInfoLoader.Setup(string path, bool cache);
```
| Setting | Type | Default value | Description |
| ------- | :--: | ------------: | ----------- |
| path | string | `vehicleinfo/` | Relative path of the .json files from the root of the server |
| cache | bool | `true` | Setting if after the first request of a VehicleManifest, the result should be saved into the cache or not.

**Tip:** If you want to set the path of all .json-file-folder to your own resource, use this function: 
```CSHARP
VehicleInfoLoader.Setup(Path.Combine(API.getResourceFolder(), @"vehicleinfo\"));
```