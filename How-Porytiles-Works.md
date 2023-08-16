Below is a whirlwind tour of the inner workings of Porytiles. In many places, I have simplified the data structures for the purposes of explanation. It goes without saying that the actual source code is always the final word on how Porytiles works.

## Colors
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

## Tiles