1. Make sure you're running the latest version of Paper/Spigot ([Paper](https://papermc.io/) is strongly recommended, as it's a drop-in replacement for Spigot that drastically increases performance. Think of it like OptiFine for your server.)
2. Install [WorldEdit](https://worldedit.enginehub.org/en/latest/) on your server. BetterEnd uses WorldEdit's API for structure generation.
3. Download the plugin from our [Spigot Page](https://www.spigotmc.org/resources/betterend.79389/), and move it to your plugins folder.
4. In bukkit.yml (found in server root directory), add the following lines to the end (Replace `world_the_end` with the name of the world you would like to assign the generator to. The default End dimension is called `world_the_end`):
```yaml
worlds:
  world_the_end:
    generator: BetterEnd
``` 
5. If you have previously started your server, delete the `world_the_end` folder, to re-generate the end using the plugin's custom generator.
6. Restart (re*start*, not re*load*) your server and you're good to go!

### **NOTE: A custom generator such as this *will* be laggy, therefore it is *highly* recommended to [pregenerate your world](https://github.com/dfsek/BetterEnd-Public/wiki/Pregeneration)**