## Default `config.yml`
<details>
  <summary>config.yml</summary>
  
  ```yaml
update-checker:
  enable: true
  frequency: 3600
outer-islands:
  structures:
    chance-per-chunk: 4
    shulker-nest:
      shulker-spawn-attempts: 8
  ruins:
    chance-per-chunk: 15
  noise: 56
  island-height: 64
  island-threshold: 30
  cave-decoration: true
  biome-size: 1024
  generate-end-cities: false
aether:
  clouds:
    enable-clouds: true
    cloud-noise: 36
    cloud-height: 128
  ores:
    enable-ores: true
    ore-chance: 20
  cave-decoration: true
  tree-multiplier: 4
trees:
  min-per-chunk: 4
  max-per-chunk: 7
  obsidian-pillars:
    max-height: 14
    min-height: 7
enable-beta-boss: false
prevent-enderman-block-pickup: true
debug: false

```

</details>

## Documentation
* <details>
  <summary>update-checker</summary>

* <details>
    <summary>enable</summary>

    Whether or not to enable the update checker

    Default value: `true`
  </details>

* <details>
    <summary>frequency</summary>

    The frequency (in seconds) to check for updates

    Default value: `3600` (1 hour)
  </details>

</details>
* <details>
  <summary>outer-islands</summary>
  
* <details>
  <summary>structures</summary>

Settings for structure generation
* <details>
  <summary>chance-per-chunk</summary>

The chance that the plugin will attempt to place a structure in each chunk

Default value: 4
</details>
* <details>
  <summary>shulker-nest</summary>

Settings for Shulker Nests
* <details>
  <summary>shulker-spawn-attempts</summary>

The number of times the plugin will attempt to spawn Shulkers after a Shulker Nest is generated

Default value: 8
</details>
</details>
</details>
* <details>
  <summary>ruins</summary>

Settings for ruin generation

* <details>
  <summary>chance-per-chunk</summary>

The percent chance that a ruin will attempt to generate in each chunk.

Default value: `15`
</details>
</details>
* <details>
  <summary>noise</summary>

The noise scale of island generation. Larger values correspond to larger islands, and smaller values to smaller islands.

Default value: `56`
</details>
* <details>
  <summary>island-height</summary>

The base height of the top of islands

Default value: `64`
</details>
* <details>
  <summary>island-threshold</summary>

The percentage of the End that is land. Higher values mean that more land will generate, with less void. A value over 100 will mean no void will generate. A value of zero will generate all void.

Default value: `30`
</details>
* <details>
  <summary>cave-decoration</summary>

Whether or not cave decorations are enabled in the End biomes (End and Shattered End, this settig does not affect the Aether)

Default value: `true`
</details>
* <details>
  <summary>biome-size</summary>

The general size of biomes. Larger values correspond to larger biomes.

Default value: `1024`
</details>
* <details>
  <summary>generate-end-cities</summary>

Whether or not to generate Vanilla End Cities

Default value: `false` (It is recommended not to change this, as End Cities have been made obsolete by plugin content)
</details>
</details>
* <details>
  <summary>aether</summary>
  

</details>
* <details>
  <summary>trees</summary>
  

</details>
* <details>
  <summary>enable-beta-boss</summary>
  Whether or not to enable the beta Gold Dungeon boss

  Not recommended, as in its current state, it is just a Zombie.

  Default value: `false`

</details>
* <details>
  <summary>prevent-enderman-block-pickup</summary>
  
  When this is enabled, Endermen will not be able to pick up blocks. This is useful for preventing Endermen from picking apart the Aether.

  Default value: `true`
</details>
* <details>
  <summary>debug</summary>
  
  Enable/disable debug logging in the plugin. Only enable this if you are having issues and a dev tells you to turn it on.

  Default value: `false`
</details>