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
<details>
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
<details>
  <summary>outer-islands</summary>
  

</details>
<details>
  <summary>aether</summary>
  

</details>
<details>
  <summary>trees</summary>
  

</details>
<details>
  <summary>enable-beta-boss</summary>
  Whether or not to enable the beta Gold Dungeon boss

  Not recommended, as in its current state, it is just a Zombie.

  Default value: `false`

</details>
<details>
  <summary>prevent-enderman-block-pickup</summary>
  
  When this is enabled, Endermen will not be able to pick up blocks. This is useful for preventing Endermen from picking apart the Aether.

  Default value: `true`
</details>
<details>
  <summary>debug</summary>
  
  Enable/disable debug logging in the plugin. Only enable this if you are having issues and a dev tells you to turn it on.

  Default value: `false`
</details>