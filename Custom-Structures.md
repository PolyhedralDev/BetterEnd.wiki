# NOTE: THIS IS A [PREMIUM](https://github.com/dfsek/BetterEnd-Public/wiki/Premium)-ONLY FEATURE!

## As of Premium version 3.5.0, users may implement custom structures.

* To insert your build as a custom structure, [export it as a Minecraft structure file](https://www.digminecraft.com/getting_started/structure_block_save_mode.php).
* Create a directory in the `plugins/BetterEnd` folder called `structures`. Place your structure's NBT file inside.
* Create a file in the `plugins/BetterEnd` folder called `customStructures.yml`. Paste the following inside:
<details> 

<summary>Example customStructures.yml</summary>

```yaml
#The chance (per chunk) to attempt to generate a structure.
master-chance-per-chunk: 24
#The structure information
structures:
    #The name of the structure (in this example, the NBT file would be named test_structure.nbt)
  - name: test_structure
    #Where the structure will generate. Valid options are AIR and GROUND.
    generate: GROUND
    #The biomes in which the structure will generate. All biomes are listed below.
    biomes:
      - AETHER
      - AETHER_FOREST
      - AETHER_HIGHLANDS
      - AETHER_HIGHLANDS_FOREST
      - END
      - SHATTEREED_END
      - SHATTERED_FOREST
      - STARFIELD
      - VOID
    #If the bottom of your structure goes above/under the ground, adjust this value.
    y-offset: -1
    #The weight at which the structure is chosen. 
    #The probability that a structure will be chosen is (Weight) / (Total Weights).
    weight: 50
    #Whether or not to override all spawn checks. This needs to be true for any structure to successfully generate in the AIR.
    override-checks: false
    #Whether to use strict spawn checking. Recommended for small GROUND structures. (Size of Aether Ruins or smaller)
    strict-check: false
    #Whether or not to attempt to register a loot table for this structure.
    populate-loot: true
    #Minimum Y-level to generate the structure on (Only applicable for AIR structures)
    min-height: 128
    #Maximum Y-level to generate the structure on (Only applicable for AIR structures)
    max-height: 150
```

</details>

* If your structure has chests, and you want to implement a loot table, follow the instructions [here](https://github.com/dfsek/BetterEnd-Public/wiki/Custom-Loot-Tables), using your structure ID for the loot table name.

### **Configure custom structures on a test server before moving to production! Incorrect configuration may cause strange generation, console error spam, and other nasty things!**
