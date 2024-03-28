_Note: this tutorial assumes that the `porytiles` executable exists on your system path. It also assumes your `pokeemerald` project is stored at the `$HOME` location. If your executable or project lives elsewhere, you'll need to change those paths in the commands below._

This tutorial continues the series we started in [Compiling A Primary Tileset](https://github.com/grunt-lucas/porytiles/wiki/Compiling-A-Primary-Tileset) and [Compiling A Secondary Tileset.](https://github.com/grunt-lucas/porytiles/wiki/Compiling-A-Secondary-Tileset)

Now that we have a nice primary and secondary tileset, let's go ahead and add some animated tiles to the primary tileset. Specifically, we'll set up an animation for the middle layer of metatile 4. You can see it below, highlighted in cyan:

![The flower metatile](https://github.com/grunt-lucas/porytiles/blob/develop/img/anim_tutorial_png_01.png)

One thing we should clarify: in the vanilla Gen III games, animations are handled on a per-tile basis, not a per-metatile basis. That is, there is no concept of an animated metatile. Rather, the animation system periodically copies a new sequence of tiles directly into a hardcoded, contiguous region of the tile section of VRAM. Those tiles will show up on-screen only insofar as they are referenced from a metatile, and they will display with whatever palette index that metatile specifies. Later in this tutorial, we will walk through the C code modifications you'll need to make this all work. If you find any of the above confusing, that's OK. Please be patient and read on.