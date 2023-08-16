Below is a whirlwind tour of the inner workings of Porytiles. In many places, I have simplified the data structures for the purposes of explanation. It goes without saying that the actual source code is always the final word on how Porytiles works.

# Types
Porytiles makes use of quite a few custom types. We will discuss those first before outlining the general compilation algorithm. If you don't understand the types, you can't understand the algorithm.

## Color Types
Porytiles makes use of two different color formats, the 32 bit RGBA format and the 16 bit BGR15 format:

```C++
struct RGBA32 {
  std::uint8_t red;
  std::uint8_t green;
  std::uint8_t blue;
  std::uint8_t alpha;
};

struct BGR15 {
  std::uint16_t bgr;
};
```

The BGR15 format recognized by the Game Boy Advance hardware uses 5 bits for each of the blue, green, and red channels, respectively. The top bit is unused. Your tile assets, on the other hand, use RGBA32 format. This means that there will be precision loss when converting an RGBA color to a BGR color. Two unique colors in your RGBA tile assets may collapse into the same BGR color when compiled by Porytiles. This won't break your tileset, but it usually indicates an unintentional user oversight. Porytiles provides a warning to detect color precision collapse: `-Wcolor-precision-loss`. I suggest you enable it.

## Raw Tile Types
Porytiles uses two different raw tile types (raw as opposed to normalized tiles, which we will see shortly).

Raw RGBA32 tiles are represented as:

```C++
struct RGBATile {
  // Tiles are always 8*8, so 64 pixels
  std::array<RGBA32, 64> pixels;
};
```
`RGBATile`s are used to represent unprocessed image data, that is, the image data from your input tile assets.

GBA tiles are indexed, that is, each pixel is an 8-bit index into a particular palette. For Porytiles these indexes will always be valued between 0 and 15, since Porytiles is designed to work with overworld graphics which always use 4bpp tiles.

```C++
struct GBATile {
  std::array<std::uint8_t, 64> colorIndexes;
};
```
`GBATile`s are the format ultimately written to the output `tiles.png` file.

(For the special case of `-tiles-output-pal=true-color`, Porytiles technically writes out a combination of the 4-bit shifted GBATile pixel value with an 4-bit palette index in the top 4 bits of the PNG pixel. But that is beyond the scope of this document.)

## Normalized Types
The normalization process is Porytiles's secret sauce (all thanks to the genius of [mrgriffin](https://github.com/mrgriffin)). Let's take a look at what these normalized types are, and then we will discuss what they mean.

```C++
struct NormalizedPalette {
  int size;
  std::array<BGR15, 16> colors;
};

struct NormalizedPixels {
  std::array<std::uint8_t, 64> colorIndexes;
};

struct NormalizedTile {
  std::vector<NormalizedPixels> frames;
  NormalizedPalette palette;
  bool hFlip;
  bool vFlip;
};
```

# Algorithm
TODO
