_Note: this tutorial assumes that the `porytiles` executable exists on your system path. It also assumes your `pokeemerald` project is stored at the `$HOME` location. If your executable or project lives elsewhere, you'll need to change those paths in the commands below._

This tutorial continues the series we started in [Compiling A Primary Tileset](https://github.com/grunt-lucas/porytiles/wiki/Compiling-A-Primary-Tileset) and [Compiling A Secondary Tileset.](https://github.com/grunt-lucas/porytiles/wiki/Compiling-A-Secondary-Tileset)

**One thing we should clarify at the outset:** in the vanilla Gen III games, animations are handled on a per-tile basis, not a per-metatile basis. That is, there is no concept of an animated metatile. Rather, the animation system periodically copies a new sequence of tiles directly into a hardcoded, contiguous region of the tile section of VRAM. Those tiles will show up on-screen only insofar as they are referenced from a metatile entry, and they will display using whichever palette that metatile entry specifies. Later in this tutorial, we will walk through the C code modifications you'll need to make this all work. If you find any of the above confusing, that's OK. Please be patient and read on.

OK! With that out of the way, let's go ahead and add some animated tiles to our primary tileset. Specifically, we'll set up an animation for the middle layer of metatile 4. You can see it below, highlighted in cyan:

![The flower metatile](https://github.com/grunt-lucas/porytiles/blob/develop/img/anim_tutorial_png_01.png)

The first thing we'll need to do is create some animation _frames_ for the flower. By _frame_, we just mean a snapshot of the animation at a particular state. You'll need to create a separate PNG image for each frame, and the PNGs must be named numerically, in increasing order. So if you have three frames, you should have three PNG files called `00.png`, `01.png`, and `02.png`. See below for the three frames I came up with:

<img src="https://github.com/grunt-lucas/porytiles/blob/develop/img/anim_tutorial_png_02.png" width="75">
<img src="https://github.com/grunt-lucas/porytiles/blob/develop/img/anim_tutorial_png_03.png" width="75">
<img src="https://github.com/grunt-lucas/porytiles/blob/develop/img/anim_tutorial_png_04.png" width="75">

If you want to use these examples to follow along, [you can find the assets here.](https://github.com/grunt-lucas/porytiles/tree/develop/res/examples/porytiles-anim-tutorial)

Recall earlier, I said that "animations are handled on a per-tile basis". The game engine copies your animation frame into VRAM tilewise left-to-right, top-to-bottom. This means that you could have formatted your flower frames like I did above. Alternatively, you could also format it in the following two ways. It doesn't matter. As long as reading it tilewise left-to-right, top-to-bottom yields the same tile order, the engine's VRAM copy will behave identically.

<img src="https://github.com/grunt-lucas/porytiles/blob/develop/img/anim_tutorial_png_05.png" width="75">
<img src="https://github.com/grunt-lucas/porytiles/blob/develop/img/anim_tutorial_png_06.png" width="75">
