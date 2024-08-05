_Note: this tutorial assumes that the `porytiles` executable exists on your system path. It also assumes your `pokeemerald` project is stored at the `$HOME` location. If your executable or project lives elsewhere, you'll need to change those paths in the commands below._

# Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Choosing Our Tileset](#choosing-our-tileset)
- [Decompilation Command](#decompilation-command)
- [Animations](#animations)

# Choosing Our Tileset
For the purposes of this tutorial, we will be decompiling the tileset we compiled in the [Compiling A Primary Tileset](https://github.com/grunt-lucas/porytiles/wiki/Compiling-A-Primary-Tileset) tutorial. If you want to follow along exactly, please go back and check the tutorial so that you have a compiled version of the tileset featured there. You may also simply use any of the compiled primary tilesets from the vanilla game, though some special caveats about the vanilla tilesets are covered in [Editing Vanilla Tilesets.](https://github.com/grunt-lucas/porytiles/wiki/Editing-Vanilla-Tilesets)

# Decompilation Command
Decompilation is simple. We'll use the following command to decompile our tileset. Each argument and option will be explained below:
```
$ porytiles decompile-primary -o decompiled-tileset $HOME/compiled-tileset $HOME/pokeemerald/include/constants/metatile_behaviors.h
```


# Animations
At this time, Porytiles does not support automatic animation decompilation. The work for this feature is tracked in [Issue #27.](https://github.com/grunt-lucas/porytiles/issues/27) Until this feature is supported, you'll need to do some extra work to decompile animations yourself. With a competent image editor, this shouldn't be too hard. Compiled animation frames are already correctly indexed, so you'll simply need to determine which compiled palette the animation uses. And then you can create RGB animation frames that follow the format outlined in [Adding Animations](https://github.com/grunt-lucas/porytiles/wiki/Adding-Animations) tutorial.
