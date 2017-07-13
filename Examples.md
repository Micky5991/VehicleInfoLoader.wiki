# Extended Examples
Here are some examples of full scripts where the VehicleInfoLoader is utilized

### GT-MP command to create a vehicle and directly print the name into the chat.
Command: `/vehicle [vehicle] [color1] [color2]`
```CSHARP
public class VehicleCreator {
	[Command]
	public void vehicle(Client sender, VehicleHash vehicle, int color1, int color2) {
		Vehicle veh = API.createVehicle(vehicle, sender.position, sender.rotation, color1, color2);
		API.setPlayerIntoVehicle(sender, veh, -1);	
		
		VehicleManifest manifest = veh.Manifest();
		sender.sendChatMessage("You created a " + manifest.localizedName + " by " + manifest.localizedManufacturer);
	}
}
```


### Command to add a mod to a vehicle and check if its available at the same time
Command: `/modvehicle [modtype] [mod]`
```CSHARP
public class VehicleModder {
	[Command]
	public void modvehicle(Client sender, int modtype, int mod) {
		if (!sender.isInVehicle) [
			sender.sendChatMessage("~r~You have to be in the vehicle you want to mod!");
			return;
		}
		Vehicle veh = sender.vehicle;
		VehicleManifest manifest = veh.Manifest();
		if(!manifest.HasMod(modtype, mod)) {
			sender.sendChatMessage("~r~The requested mod is not available!");
			return;
		}
		API.setVehicleMod(veh, modtype, mod);	
		sender.sendChatMessage("You modded the " + manifest.localizedName + " with: " + manifest.Mod(modtype, mod).localizedName);
	}
}
```