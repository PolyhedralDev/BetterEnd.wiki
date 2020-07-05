Since any and all world generation plugins will have a performance impact (even vanilla worldgen is laggy) it is **highly** recommended to pregenerate your world when using BetterEnd.

Pregeneration generates all the chunks in your world out to a certain distance, meaning that when players are exploring your world, the chunks are loaded from the disk, rather than being generated live. It is recommended to set the world border to this distance, to prevent new chunks from ever being generated when the server is live.

Pregeneration can be done using plugins such as [Chunkmaster](https://www.spigotmc.org/resources/chunkmaster.71351/). Documentation can be found on their respective pages.

Other pregeneration plugins exist, but Chunkmaster is recommended, as it is designed around Paper's optimized chunk generation.