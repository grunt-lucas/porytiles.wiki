Creating new overworld tilesets from scratch (or even editing existing tilesets) is often confusing and tedious. You have
to draw (or copy-paste) the art you want into a tilesheet, figure out how many 16 color palettes you'll need and which tiles
will assign to which palettes, convert your art from RGB to indexed, copy-paste your tiles onto a `tiles.png` while
maintaining correct 0-15 indexing for each tile, and so on. When all that is done, you still have to paint your metatiles
using Porymap's tileset editor. This can be super frustrating for newer or less technically inclined decomp hackers. Even
for veterans, importing complicated structures (like buildings) that have tons of similar looking tiles with lots of flips
is extremely tedious and error-prone.

In comes Porytiles. Instead of all that above nonsense, use your preferred image editor to simply paint your metatiles
on two (or three) PNGs, one for each layer (most image editors like GIMP support layer-based PNG editing). You can just
use RGBA, no need to worry about manually assigning colors to different palettes or keeping indexes properly aligned.
Feed these RGB layer PNGs into Porytiles, and it will generate all the low level files Porymap needs to get you editing
your map.

Don't like the way your Pokémart roof looks after seeing it in-game? No need to manually create new tiles in `tiles.png`,
add new colors to your pals, and then repaint the metatile. Just edit it on your master PNG, re-run it through
Porytiles, and it'll re-generate everything for you in place without breaking your existing map data.

Porytiles effectively turns `metatiles.bin`, `tiles.png`, and `palettes/*.pal` into build artifacts. It can be seamlessly
integrated into any of the decomp repo Make systems, so all you have to check in are your master PNG sheets!