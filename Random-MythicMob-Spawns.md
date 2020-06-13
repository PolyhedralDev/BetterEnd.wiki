# NOTE: THIS IS A [PREMIUM](https://github.com/dfsek/BetterEnd-Public/wiki/Premium)-ONLY FEATURE!

## As of Premium version 3.3.0, Mythic Mobs can be configured to randomly spawn throughout the End.
* To set up this feature, create a file called `mythicSpawns.yml` in the `/plugins/BetterEnd/` directory.
* Paste the following example config in the file: 
<details> 

<summary>Example mythicSpawns.yml</summary>

```yaml
#The maximum number of Mythic Mobs in the world before the plugin stops attempting to spawn more.
mythicmob-cap: 10
#Whether the cap is calculated per-player. Ex: If the cap is 10 and there
#are 5 players online, the effective cap will be 50.
cap-is-per-player: true
#The number of seconds between spawn attempts.
spawn-frequency: 5
#The configuration of mobs
mobs:
  - name: SkeletalKnight
    biomes: 
      - AETHER
      - AETHER_HIGHLANDS
      - AETHER_FOREST
    weight: 50
    minDistance: 10
    maxDistance: 30
    minGroupSize: 1
    maxGroupSize: 2
    maxLight: 9
    spawn: GROUND
  - name: SkeletalMinion
    biomes: 
      - AETHER
      - END
    weight: 50
    minDistance: 10
    maxDistance: 30
    minGroupSize: 1
    maxGroupSize: 4
    maxLight: 9
    spawn: GROUND
  - name: PhantomSpawn
    biomes: 
      - AETHER
    weight: 50
    minDistance: 10
    maxDistance: 30
    minGroupSize: 1
    maxGroupSize: 4
    maxLight: 9
    spawn: AIR
```

</details>

* The main configuration values are outlined in the default config. The actual mob config values are outlined below:

<details>

<summary>Mob Options</summary>

```yaml
#The name of the Mythic Mob to spawn.
name: SkeletalKnight
#The biomes in which to spawn the mob. All available biome IDs are listed below.
biome:
  - AETHER
  - AETHER_FOREST
  - AETHER_HIGHLANDS
  - AETHER_HIGHLANDS_FOREST
  - END
  - SHATTEREED_END
  - SHATTERED_FOREST
  - STARFIELD
  - VOID
#The weight at which the mob is chosen. 
#The probability that a mob will be chosen is (Weight) / (Total Weights).
weight: 50
#The minimum radial distance from the player that the mob will spawn.
minDistance: 10
#The maximum radial distance from the player that the mob will spawn.
maxDistance: 30
#The minimum size of the "group" or "herd" of mobs. Must be at least one.
minGroupSize: 1
#The maximum size of the "group" or "herd" of mobs.
maxGroupSize: 4
#The maximum light level at which the mob can spawn.
maxLight: 9
#Whether to spawn the mob on the GROUND or in the AIR.
spawn: GROUND
```

</details>

* To add more mobs, simply add more items to the `mobs` list.

**NOTE: The Mob Cap is *not absolute!* It is calculated at the beginning of each spawn routine, and the routine is aborted if the number of mobs is above the cap. However, during the routine, the cap is not re-checked. This is to prevent mobs from never spawning around some players on large servers. However, this also means that on large servers, the mob cap could be exceeded drastically. You can check how many Mythic Mobs are currently active by running `/mm m listactive`. If you notice the amount of mobs getting too high, you may want to lower the cap, decrease the group size, or increase the time between spawns. Alternatively, you could include a skill in all your Mythic Mobs that despawns them automatically after they are a certain distance from a player.**