_Note: this tutorial assumes that the `porytiles` executable exists on your system path. It also assumes your `pokeemerald` project is stored at the `$HOME` location. If your executable or project lives elsewhere, you'll need to change those paths in the commands below._

# Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Choosing Our Tileset](#choosing-our-tileset)
- [Decompilation Command](#decompilation-command)
- [Color Normalization](#color-normalization)
- [A Note On Animations](#a-note-on-animations)

# Choosing Our Tileset
For the purposes of this tutorial, we will be decompiling the tileset we compiled in the [Compiling A Primary Tileset](https://github.com/grunt-lucas/porytiles/wiki/Compiling-A-Primary-Tileset) tutorial. If you want to follow along exactly, please go back and check the tutorial so that you have a compiled version of the tileset featured there. You may also simply use any of the compiled primary tilesets from the vanilla game, though some special caveats about the vanilla tilesets are covered in [Editing Vanilla Tilesets.](https://github.com/grunt-lucas/porytiles/wiki/Editing-Vanilla-Tilesets)

# Decompilation Command
Decompilation is simple. We'll use the following command to decompile our tileset. Each argument and option will be explained below:
```
$ porytiles decompile-primary -o decompiled-tileset $HOME/pokeemerald/data/tilesets/primary/porytiles_primary_tutorial $HOME/pokeemerald/include/constants/metatile_behaviors.h
```
`-o decompiled-tileset`: like compilation, the `-o` option controls the output location. In this case, we'll write our output to a new directory called `decompiled-tileset` in the current working directory. If it doesn't exist, Porytiles will create it. If there is already content there, Porytiles will _overwrite it without prompt._

`$HOME/pokeemerald/data/tilesets/primary/porytiles_primary_tutorial`: this is the input tileset we want to decompile. Here, we assume you are using the compiled version of the tileset from the [Compiling A Primary Tileset](https://github.com/grunt-lucas/porytiles/wiki/Compiling-A-Primary-Tileset) tutorial. If you'll be using a different tileset, replace this path with the path to your tileset.

`$HOME/pokeemerald/include/constants/metatile_behaviors.h`: like compilation, you need to supply a behaviors header (so Porytiles will know about the text labels that correspond to the behavior integral values). Replace this path with the actual path to your `pokeemerald` (or `pokefirered`/`pokeruby`) project's behaviors header.

And that's it! Check the output directory to see your decompiled layer PNGs and attribtues CSV. You can now easily edit these and recompile them with `compile-primary`!

# Color Normalization
TODO

# A Note On Animations
At this time, Porytiles does not support automatic animation decompilation. The work for this feature is tracked in [Issue #27.](https://github.com/grunt-lucas/porytiles/issues/27) Until this feature is supported, you'll need to do some extra work to decompile animations yourself. With a competent image editor, this shouldn't be too hard. Compiled animation frames are already correctly indexed, so you'll simply need to determine which compiled palette the animation uses. And then you can create RGB animation frames that follow the format outlined in [Adding Animations](https://github.com/grunt-lucas/porytiles/wiki/Adding-Animations) tutorial.
