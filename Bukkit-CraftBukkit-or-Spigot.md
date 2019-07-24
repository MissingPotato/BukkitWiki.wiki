# Minecraft Server Builds

## Vanilla Minecraft Server
The vanilla minecraft server can be downloaded off of https://minecraft.net/download/server and is the original server file, this file has many functions in it, those include but are not limited to ( Player packets, Data packets, Entity Packets, Login Packets, etc.. )  

#### Packets?
Packets are the data sent/received from/to the server, they are bytes of data that your client/server receives/sends  
  
## Bukkit
Bukkit has taken the minecraft vanilla server file and create it's own functions, these functions have their own names and **NEVER**(or rarely) change, depending on the minecraft features. The raw minecraft server file **OFTEN IF NOT ALWAYS** changes their packet's names and function's names, this is one of the main reasons compatibilty breaks over minecraft versions.  
  
## CraftBukkit
CraftBukkit is a usable bukkit version, which can be used to run a server off of, but is also lacking in API and has little plugin support, as most developers use spigot. **( Not recommended )**  
  
## [Spigot](http://spigotmc.org)
[Spigot](http://spigotmc.org) is CraftBukkit with a lot of optimization and balancing, it's not as resource heavy and it's waaay more optimized, people usually run this as it's what plugins are made based off of.

# Special Builds

## [PaperMC](https://papermc.io/downloads) **HIGHLY RECOMMENDED TO RUN THIS**
[PaperMC](https://papermc.io/downloads) is a highly recommended server build to run, it's spigot but it adds support for multi-threading.  
Paper contains numerous improvements and optimizations resulting in a significant improvement in performance. Paper also includes the next version of Timings, enabling you to quickly find out what's slowing down your server.  
  
## [Sponge](https://www.spongepowered.org/)
Sponge is the CraftBukkit of the forge world, if you are running a modded server this is what you are looking for, it supports forge up to a certain version (right now 1.12), and it works flawlessly with bukkit/spigot plugins!