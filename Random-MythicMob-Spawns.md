# NOTE: THIS IS A [PREMIUM](https://github.com/dfsek/BetterEnd-Public/wiki/Premium)-ONLY FEATURE!

## As of Premium version 3.2.1, MythicMobs can be configured to randomly spawn throughout the End.
* To set up this feature, create a file called `mythicSpawns.yml` in the `/plugins/BetterEnd/` directory.
* Paste the following in the file: 
<details> 

<summary>Example Config</summary>

```yaml
mythicmob-cap: 25
cap-is-per-player: true
max-spawn-attempts: 50
spawn-frequency: 5
mobs:
  - name: SkeletalKnight
    biome: AETHER
    weight: 50
    minDistance: 10
    maxDistance: 30
    minGroupSize: 1
    maxGroupSize: 2
    maxLight: 9
    spawn: GROUND
  - name: SkeletalMinion
    biome: AETHER
    weight: 50
    minDistance: 10
    maxDistance: 30
    minGroupSize: 1
    maxGroupSize: 4
    maxLight: 9
    spawn: GROUND
```

</details>