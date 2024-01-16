_Note: this demo assumes you built from source and thus have a `./release/bin/porytiles` executable in the Porytiles root folder. If you downloaded a release instead, replace `./release/bin/porytiles` with the path to your `porytiles` executable. It also assumes your `pokeemerald` project is stored at the `$HOME` location. Again, if yours is elsewhere, you'll need to change that path in the commands below._

1. Open a `pokeemerald` project (`pokefirered` and `pokeruby` are also supported via command line options) in Porymap. Porytiles supports both dual-layer-tile and triple-layer-tile project configurations.

2. In Porymap, select `Tools -> New Tileset`. Create a primary set called `PorytilesPrimaryTest`.

3. In Porymap, right click one of the map groups and create a new map called `PorytilesTestMap`. For this map's primary tileset, select `gTileset_PorytilesPrimaryTest`. Then save the map.

4. Run one of the following commands, depending on the layer type of your project.

Dual layer:
```
./release/bin/porytiles compile-primary -Wall -dual-layer -o $HOME/pokeemerald/data/tilesets/primary/porytiles_primary_test res/examples/simple_primary_1 res/examples/metatile_behaviors.h
```

Triple layer:
```
./release/bin/porytiles compile-primary -Wall -o $HOME/pokeemerald/data/tilesets/primary/porytiles_primary_test res/examples/simple_primary_1 res/examples/metatile_behaviors.h
```

5. In Porymap, select `File -> Reload Project`.

6. The metatile picker on the right should now show a basic tileset! Start mapping on your new map, and then save.

7. Open one of the layer PNGs in `res/examples/simple_primary_1` and edit it. Re-run the command from Step 4, and then reload Porymap again like in Step 5. You should see your changes reflected in both the map and the metatile picker.

8. You can stop here and enjoy! Or, if you want to bring in a secondary set as well, please read on.

9. In Porymap, select `Tools -> New Tileset`. Create a secondary set called `PorytilesSecondaryTest`.

10. In Porymap, make sure `PorytilesTestMap` is open. Use the tileset selector to change `PorytilesTestMap`'s secondary tileset to `gTileset_PorytilesSecondaryTest`. Then save the map.

11. Again, run the command that corresponds to your project's layer type. Replace `../pokeemerald` with the path to your project.

Dual layer:
```
./release/bin/porytiles compile-secondary -Wall -dual-layer -o $HOME/pokeemerald/data/tilesets/secondary/porytiles_secondary_test res/examples/simple_secondary_1 res/examples/simple_primary_1 res/examples/metatile_behaviors.h
```

Triple layer:
```
./release/bin/porytiles compile-secondary -Wall -o $HOME/pokeemerald/data/tilesets/secondary/porytiles_secondary_test res/examples/simple_secondary_1 res/examples/simple_primary_1 res/examples/metatile_behaviors.h
```

12. In Porymap, select `File -> Reload Project`.

13. Your map now has a custom primary and secondary tileset! Feel free to keep editing these sets to see what Porytiles can do!