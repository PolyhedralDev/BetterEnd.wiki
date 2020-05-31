<ul>
    <li>
       <details>
          <summary>update-checker</summary>
          <ul>
             <li>
                <details>

                   <summary>enable</summary>

                   Whether or not to enable the update checker

                   Default value: `true`

                </details>
             </li>
             <li>
                <details>

                   <summary>frequency</summary>
                   The frequency (in seconds) to check for updates

                   Default value: `3600` (1 hour)

                </details>

             </li>
          </ul>
       </details>
    </li>
    <li>
       <details>

          <summary>outer-islands</summary>
          <ul>
             <li>
                <details>
                   <summary>structures</summary>
                   Settings for structure generation
                   <ul>
                      <li>
                         <details>
                            <summary>chance-per-chunk</summary>
                            The chance that the plugin will attempt to place a structure in each chunk

                            Default value: 4
                         </details>
                      </li>
                      <li>
                         <details>
                            <summary>shulker-nest</summary>
                            Settings for Shulker Nests
                            <ul>
                               <li>
                                  <details>
                                     <summary>shulker-spawn-attempts</summary>
                                     The number of times the plugin will attempt to spawn Shulkers after a Shulker Nest is generated

                                     Default value: 8
                                  </details></li>
                            </ul>
                       </li>
                    </ul>
                </details></li>
            </ul>
             </details></li>
             <li>
                <details>

                   <summary>ruins</summary>

                   Settings for ruin generation

                   <ul>
                      <li>
                         <details>

                            <summary>chance-per-chunk</summary>

                            The percent chance that a ruin will attempt to generate in each chunk.

                            Default value: `15`

                         </details>
                      </li>
                   </ul>
                </details>
             </li>
             <li>
                <details>

                   <summary>noise</summary>

                   The noise scale of island generation. Larger values correspond to larger islands, and smaller values to smaller islands.

                   Default value: `56`

                </details>
             </li>
             <li>
                <details>

                   <summary>island-height</summary>

                   The base height of the top of islands

                   Default value: `64`

                </details>
             </li>
             <li>
                 
                <details>

                   <summary>island-threshold</summary>

                   The percentage of the End that is land. Higher values mean that more land will generate, with less void. A value over 100 will mean no void will generate. A value of zero will generate all void.

                   Default value: `30`

                </details>
             </li>
             <li>
                <details>

                   <summary>cave-decoration</summary>

                   Whether or not cave decorations are enabled in the End biomes (End and Shattered End, this settig does not affect the Aether)

                   Default value: `true`

                </details>
             </li>
             <li>
                <details>

                   <summary>biome-size</summary>

                   The general size of biomes. Larger values correspond to larger biomes.

                   Default value: `1024`

                </details>
             </li>
             <li>
                <details>

                   <summary>generate-end-cities</summary>
                   
                   Whether or not to generate Vanilla End Cities

                   Default value: `false` (It is recommended not to change this, as End Cities have been made obsolete by plugin content)

                </details>
             </li>
       </details>
    <li>
       <details>

          <summary>aether</summary>

       </details>
    </li>
    <li>
       <details>

          <summary>trees</summary>

       </details>
    </li>
    <li>
       <details>

          <summary>enable-beta-boss</summary>

          Whether or not to enable the beta Gold Dungeon boss
          Not recommended, as in its current state, it is just a Zombie.

          Default value: `false`

       </details>
    </li>
    <li>
       <details>

          <summary>prevent-enderman-block-pickup</summary>

          When this is enabled, Endermen will not be able to pick up blocks. This is useful for preventing Endermen from picking apart the Aether.

          Default value: `true`

       </details>
    </li>
    <li>
       <details>
           
          <summary>debug</summary>

          Enable/disable debug logging in the plugin. Only enable this if you are having issues and a dev tells you to turn it on.

          Default value: `false`

       </details>
    </li>
 </ul>