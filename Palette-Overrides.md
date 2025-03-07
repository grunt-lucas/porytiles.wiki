# Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Manual Palette Allocation](#manual-palette-allocation)
- [Palette Overrides](#palette-overrides)

# Manual Palette Allocation
Palette primers provide a way to force Porytiles to use a manual palette allocation. For example, let's assume you want to manually allocate the palettes for a pokeemerald primary tileset. First, create your `palette-primers` directory within the Porytiles-format tileset directory. Then, within the `palette-primers` directory, create six .pal files. You can call them whatever you want. In each .pal file, place your desired 15 colors. Remember, palette primers should not contain the transparency color. When you compile this tileset with Porytiles, it will pre-allocate all six primary palettes with the colors from your primer .pal files. If your tiles are not allocatable with the colors you've provided, you'll receive the usual error message.

This functionality is very useful in the following scenarios:

1. You want Porytiles to handle tile flip/dupe optimization and metatile construction, but you'd like to set up palettes manually.
2. Porytiles is struggling to allocate palettes for your tileset, but you know it's possible and can see where the allocation algorithm is going wrong.
3. You have an old manually-constructed Porymap-format tileset that you've imported to Porytiles-format via the decompiler, but you want to keep your originally, manually-constructed palettes.

# Palette Overrides
You may have noticed that palette primers do not give you control over the ordering of the output palettes, nor the ordering of colors within each palette. For more direct control over palette and color orderings, you will want to use palette overrides. This feature may be especially useful for DNS systems which expect window lights to be in specific, fixed palette slots. [While this feature is not yet implemented, it is being tracked in this GitHub Issue.](https://github.com/grunt-lucas/porytiles/issues/30) ~It will be added to Porytiles 1.x after 1.x reaches feature-parity with the current 0.x offering.~ _The feature is now being tracked for 0.x since Expansion recently added merrp's DNS, which requires fixed palette slots for window colors._ Palette overrides and palette primers are complementary features. Both will work together, and (in most cases) play nicely with Porytiles's automatic palette assigment algorithm.