# Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Motivation](#motivation)
- [Basic Setup](#basic-setup)
- [Case Study: Tile Sharing](#case-study-tile-sharing)
- [Manual Palette Allocation With Overrides](#manual-palette-allocation-with-overrides)

# Motivation
You may have noticed that palette primers do not give you control over the ordering of the output palettes, nor the ordering of colors within each palette. For direct control over palette and color orderings, you're in the right place -- palette overrides. This feature may be especially useful for:

1. DNS systems which expect window lights to be in specific, fixed palette slots
2. Forcing tile sharing, i.e. saving tile space by storing one tile that can index into multiple palettes, e.g. the vanilla Pokémart and Pokécenter roof tiles
3. Cases where you want to manually construct palettes, or re-use palettes you already created manually

Palette overrides and palette primers are complementary features. Both will work together, and (in most cases) play nicely with Porytiles's automatic palette assigment algorithm.

# Basic Setup
foo

# Case Study: Tile Sharing
bar

# Manual Palette Allocation With Overrides
Palette overrides provide a way to force Porytiles to use a manual palette allocation. For example, let's assume you want to manually allocate the palettes for a pokeemerald primary tileset. First, create your `palette-overrides` directory within the Porytiles-format tileset directory. Then, copy your `00.pal` through `05.pal` into the `palette-overrides` folder. Finally, open each palette and adjust the declared size to `15` and remove the transparency color in slot 0. If your tiles are not allocatable with the palettes you've provided, you'll receive the usual error message.

This functionality is very useful in the following scenarios:

1. You want Porytiles to handle tile flip/dupe optimization and metatile construction, but you'd like to set up palettes manually.
2. Porytiles is struggling to allocate palettes for your tileset, but you know it's possible and can see where the allocation algorithm is going wrong.
3. You have an old manually-constructed Porymap-format tileset that you've imported to Porytiles-format via the decompiler, but you want to keep your originally, manually-constructed palettes.
