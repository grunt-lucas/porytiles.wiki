# Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Motivation](#motivation)
- [How To Use The Feature](#how-to-use-the-feature)
- [A Quick Example](#a-quick-example)
- [Manual Palette Allocation](#manual-palette-allocation)
- [Palette Overrides](#palette-overrides)

# Motivation
Sometimes the Porytiles palette assignment algorithm just doesn't cut it. This is a common cause of the dreaded `palette assignment parameter search matrix failed to find any suitable parameters` error message. Luckily, Porytiles palette primers provide a way for you to "hint" the assigment algorithm with some sensible allocations. It's a way to "inject" human intelligence into the not-very-intelligent assignment process. If you find that Porytiles is struggling to assign your palettes at the desired palette count, or you notice Porytiles is duplicating lots of colors unnecessarily, it might be worth helping it out by providing some palette primers.

# How To Use The Feature
First step: create a `palette-primers` directory in your source folder, right along side your layer PNGs and attributes CSV. Within the `palette-primers` directory, you can place an arbitrary number of JASC .pal files (using Windows line-ending format). These .pal files may have arbitrary names, and can have a maximum of 15 colors, They ***must not*** contain the transparency color. Porytiles handles transparency automatically.

Given a set of properly formatted .pal files in your `palette-primers` folder, Porytiles makes the following guarantees:

1. All colors in a given .pal primer are *guaranteed* to appear together in the same palette in the final allocation.
2. Each palette primer becomes a special kind of tile. The palette primer tiles are pre-allocated, that is, Porytiles palette allocation runs on them before running on your tileset's regular tiles. Hence the "priming" terminology. Thus, tiles whose colors are covered by a palette primer are guaranteed to find a palette allocation without needing to "branch" the search algorithm, since their colors are already trivially present in the result palettes.
3. Colors which appear in your layer sheets but are not present in the .pal primers will be allocated in the usual fashion.
4. If the above conditions cannot be guaranteed, compilation will fail with an error message.

Please note: palette primers make no guarantees about the ordering of colors within a given palette, nor the final ordering of palettes. For more on this, see the [Palette Overrides](#palette-overrides) section below.

# A Quick Example
In the Resources directory, [you can find a small example](https://github.com/grunt-lucas/porytiles/tree/develop/Resources/Examples/palette-primers-tutorial) that demonstrates how palette primers alter the tileset compilation process. The example is a bit contrived, but it should serve to illustrate how the feature works.

Let's walk through compilation and see what happens. The `bottom.png` file is the only relevant layer PNG for this tutorial. It looks like this:

<img src="https://github.com/grunt-lucas/porytiles/blob/develop/Resources/Examples/palette-primers-tutorial/without/bottom.png" width="800">

As you can see, one of the metatiles uses the door's red and the grass's green in the same subtile. I have deliberately setup this example so that it slightly stymies Porytiles's palette allocation algorithm. If you want to understand more deeply, [check out the How Porytiles Works article.](https://github.com/grunt-lucas/porytiles/wiki/How-Porytiles-Works) If you (understandably) don't want to read all this, the key takeaway is that this particular tile configuration will cause Porytiles to duplicate one of the door reds across two different palettes. Suffice it to say, a human can see this duplicate is not actually necessary.

So we'll start by compiling the `without` example, which does not make use of palette primers:
```
porytiles compile-primary -Wall -pals-primary-override=2 -tiles-output-pal=true-color -o without-compiled ./Resources/Examples/palette-primers-tutorial/without ./Resources/Examples/metatile_behaviors.h
```
Note the `-pals-primary-override=2` and `-tiles-output-pal=true-color`, they are essential for understanding this tutorial. If you inspect the resulting `tiles.png`, you'll see this:

<img src="https://github.com/grunt-lucas/porytiles/blob/develop/Resources/Wiki/palette_primers_tutorial_00.png">

Notice that one of the door reds is duplicated. A human can look at this palette allocation and realize that it would be better if Porytiles had put all the colors in one palette, since there are less than 15 unique colors. Palette primers to the rescue! Let's create a .pal primer called `colors.pal`, which the following contents (note that palette primers ***must*** use DOS line endings, i.e. `\r\n` or CRLF):
```
JASC-PAL
0100
13
64 72 104
96 96 120
200 64 80
216 104 96
255 0 255
64 176 128
112 192 160
96 168 232
112 184 240
128 128 136
160 208 192
184 200 224
248 248 248
```

Now, let's compile the `with` version of the tileset:
```
porytiles compile-primary -Wall -pals-primary-override=2 -tiles-output-pal=true-color -o with-compiled ./Resources/Examples/palette-primers-tutorial/with ./Resources/Examples/metatile_behaviors.h
```
Inspecting the `tiles.png`, you'll see:

<img src="https://github.com/grunt-lucas/porytiles/blob/develop/Resources/Wiki/palette_primers_tutorial_01.png">

Notice how now, Porytiles has placed all colors in the same palette. The red duplication is gone!

While this was a trivial example, you can extend the principles you've learned here to help Porytiles allocate more complex tilesets. Any time you see Porytiles duplicating colors that you know are not necessary, you can use palette primers to help it make better allocation decisions.

# Manual Palette Allocation
Palette primers provide a way to force Porytiles to use a manual palette allocation. For example, let's assume you want to manually allocate the palettes for a pokeemerald primary tileset. First, create your `palette-primers` directory within the Porytiles-format tileset directory. Then, within the `palette-primers` directory, create six .pal files. You can call them whatever you want. In each .pal file, place your desired 15 colors. Remember, palette primers should not contain the transparency color. When you compile this tileset with Porytiles, it will pre-allocate all six primary palettes with the colors from your primer .pal files. If your tiles are not allocatable with the colors you've provided, you'll receive the usual error message.

This functionality is very useful in the following scenarios:

1. You want Porytiles to handle tile flip/dupe optimization and metatile construction, but you'd like to set up palettes manually.
2. Porytiles is struggling to allocate palettes for your tileset, but you know it's possible and can see where the allocation algorithm is going wrong.
3. You have an old manually-constructed Porymap-format tileset that you've imported to Porytiles-format via the decompiler, but you want to keep your originally, manually-constructed palettes.

# Palette Overrides
You may have noticed that palette primers do not give you control over the ordering of the output palettes, nor the ordering of colors within each palette. For more direct control over palette and color orderings, you will want to use palette overrides. This feature may be especially useful for DNS systems which expect window lights to be in specific, fixed palette slots. [While this feature is not yet implemented, it is being tracked in this GitHub Issue.](https://github.com/grunt-lucas/porytiles/issues/30) ~It will be added to Porytiles 1.x after 1.x reaches feature-parity with the current 0.x offering.~ _The feature is now being tracked for 0.x since Expansion recently added merrp's DNS, which requires fixed palette slots for window colors._ Palette overrides and palette primers are complementary features. Both will work together, and (in most cases) play nicely with Porytiles's automatic palette assigment algorithm.
