_Note: this tutorial assumes that the `porytiles` executable exists on your system path. It also assumes your `pokeemerald` project is stored at the `$HOME` location. If your executable or project lives elsewhere, you'll need to change those paths in the commands below._

# Table Of Contents
- [Table Of Contents](#table-of-contents)
- [Motivation](#motivation)
- [Attributes For `pokeruby` And `pokeemerald`](#attributes-for-pokeruby-and-pokeemerald)
- [Attributes For `pokefirered`](#attributes-for-pokefirered)
- [Attribute Options](#attribute-options)
  - [`-disable-attribute-generation`](#-disable-attribute-generation)
  - [`-default-behavior`](#-default-behavior)
  - [`-default-encounter-type`](#-default-encounter-type)
  - [`-default-terrain-type`](#-default-terrain-type)
- [Attribute Warnings](#attribute-warnings)
  - [`-Wattribute-format-mismatch`](#-wattribute-format-mismatch)
  - [`-Wmissing-attributes-csv`](#-wmissing-attributes-csv)
  - [`-Wunused-attribute`](#-wunused-attribute)

# Motivation
Metatile attributes are a key part of any good tileset. As such, Porytiles supports seamless attribute management via an easy-to-use CSV file. Simply create a file called `attributes.csv` in your source tileset folder, right next to your layer PNGs. The proper formatting for `attributes.csv` is covered below.

# Attributes For `pokeruby` And `pokeemerald`
todo

# Attributes For `pokefirered`
todo

# Attribute Options
Attribute generation can be tweaked via the following command options. These options should be supplied after the compilation command, i.e. _after_ `compile-primary` or `compile-secondary`.
## `-disable-attribute-generation`
todo
## `-default-behavior`
todo
## `-default-encounter-type`
todo
## `-default-terrain-type`
todo

# Attribute Warnings
There are a few compilation warnings that can be enabled to help catch common `attributes.csv` problems.
## `-Wattribute-format-mismatch`
This warning alerts you when the attributes specified in the header of `attributes.csv` do not match the target base game. Base games `pokeemerald`/`pokeruby` and `pokefirered` have different attribute formats. Specifically, `pokefirered` metatiles contain the same `id` and `behavior` attributes as `pokeemerald`/`pokeruby`, but they additionally contain `terrain_type` and `encounter_type` attributes. This warning will display if `attributes.csv` is missing these extra attributes while the target base game is set to `pokefirered`. It will also display if you specify fields beyond `id` and `behavior` for target base games `pokeemerald`/`pokeruby`. Defaults to off.
## `-Wmissing-attributes-csv`
This warning alerts you when `attributes.csv` is missing. When there is no `attributes.csv` in the source folder, Porytiles will apply default values to all metatile attributes. Defaults to off.
## `-Wunused-attribute`
This warning alerts you when `attributes.csv` specifies an attribute for a metatile ID that does not exist in the layer sheet. Defaults to off.
