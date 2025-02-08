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
2. Colors which appear in your layer sheets but are not present in the .pal primers will be allocated in the usual fashion.
3. If the above conditions cannot be guaranteed, compilation will fail with an error message.

Please note: palette primers make no guarantees about the ordering of colors within a given palette, nor the final ordering of palettes. For more on this, see the [Palette Overrides](#palette-overrides) section below.

# A Quick Example
foo

# Manual Palette Allocation
Palette primers provide a way to force Porytiles to use a manual palette allocation. For example, let's assume you want to manually allocate the palettes for a pokeemerald primary tileset. First, create your `palette-primers` directory within the Porytiles-format tileset directory. Then, within the `palette-primers` directory, create six .pal files. You can call them whatever you want. In each .pal file, place your desired 15 colors. Remember, palette primers should not contain the transparency color. When you compile this tileset with Porytiles, it will pre-allocate all six primary palettes with the colors from your primer .pal files. If your tiles are not allocatable with the colors you've provided, you'll receive the usual error message.

This functionality is very useful in the following scenarios:

1. You want Porytiles to handle tile flip/dupe optimization and metatile construction, but you'd like to set up palettes manually.
2. Porytiles is struggling to allocate palettes for your tileset, but you know it's possible and can see where the allocation algorithm is going wrong.
3. You have an old manually-constructed Porymap-format tileset that you've imported to Porytiles-format via the decompiler, but you want to keep your originally, manually-constructed palettes.

# Palette Overrides
You may have noticed that palette primers do not give you control over the ordering of the output palettes, nor the ordering of colors within each palette. For more direct control over palette and color orderings, you will want to use palette overrides. [This feature is not yet implemented,](https://github.com/grunt-lucas/porytiles/issues/30) but it will be added to Porytiles 1.x after 1.x reaches feature-parity with the current 0.x offering. Palette overrides and palette primers are complementary features. Both will work together, and (in most cases) play nicely with Porytiles's automatic palette assigment algorithm.
