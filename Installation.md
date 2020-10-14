# Bukkit (Standalone)
1. Install [Gaea](https://www.spigotmc.org/resources/84655/).
2. Make sure you're running the latest version of Paper/Spigot ([Paper](https://papermc.io/) is strongly recommended, as it's a drop-in replacement for Spigot that drastically increases performance. Think of it like OptiFine for your server.)
3. Download the plugin from our [Spigot Page](https://www.spigotmc.org/resources/betterend.79389/), and move it to your plugins folder.
4. In bukkit.yml (found in server root directory), ***add the following lines to the end*** (Replace `world_the_end` with the name of the world you would like to assign the generator to. The default End dimension is called `world_the_end`):
```yaml
worlds:
  world_the_end:
    generator: BetterEnd
``` 
5. If you have previously started your server, delete the `world_the_end` folder, to re-generate the end using the plugin's custom generator.
6. Restart (re*start*, not re*load*) your server and you're good to go!
7. It is **highly** recommended to [pregenerate your world](https://github.com/dfsek/BetterEnd-Public/wiki/Pregeneration) to _**ensure everything runs smoothly**_
---
# Multiverse (World Management Plugin)
1. Install [Gaea](https://www.spigotmc.org/resources/84655/).
2. Make sure you're running the latest version of Paper/Spigot ([Paper](https://papermc.io/) is strongly recommended, as it's a drop-in replacement for Spigot that drastically increases performance. Think of it like OptiFine for your server.)
3. Download the plugin from our [Spigot Page](https://www.spigotmc.org/resources/betterend.79389/), and move it to your plugins folder.
4. Run the command `/mv create 'NAMEOFWORLD' End -g BetterEnd` to create the world that you plan to use BetterEnd with.
#### **NOTE: The following steps are recommended to ensure generation works properly**
5. In bukkit.yml (found in server root directory), ***add the following lines to the end*** (Replace `world_the_end` with the name of the world you would like to assign the generator to. The default End dimension is called `world_the_end`):
```yaml
worlds:
  world_the_end:
    generator: BetterEnd
``` 
6. If you have previously started your server, delete the `world_the_end` folder, to re-generate the end using the plugin's custom generator.
7. Restart (re*start*, not re*load*) your server and you're good to go!
8. It is **highly** recommended to [pregenerate your world](https://github.com/dfsek/BetterEnd-Public/wiki/Pregeneration) to _**ensure everything runs smoothly**_