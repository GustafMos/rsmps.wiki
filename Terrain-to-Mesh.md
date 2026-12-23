Makes a 3D model of the land from any black Terrain node. A terrain wire is all it needs: you see the land at once.

| | |
| --- | --- |
| Family | Terrain |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.54](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.54) (2026-12-23) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a terrain (Mountains, Hills...) into Terrain. The land appears.
2. Detail sets how many triangles it has: Rough is light for a phone, Very fine shows every gully.
3. Pick a Look for the colours, or wire a picture into Colors to drape it over the land from above.
4. Wire the 3D Model output into a 3D Scene (or any 3D node) to use it. Keep Width and Height equal to Terrain 3D if you use both.

## Needs to be wired

- **Terrain** _(needed)_: The land to turn into a model: Mountains, Hills or any black Terrain node.

## In more detail

Turns a terrain into a real 3D model made of triangles, so other 3D nodes can use it: a 3D Scene, a Camera, an exported file. It stands exactly where Terrain 3D puts the land (same Width and Height), coloured by height and steepness, or draped with your own picture.

## Settings

- **Look**: How the land is coloured: by height (valleys, hills, peaks) and by steepness (steep = rock). Plain is white, so a wired Material gives the colour. A wired Colors picture replaces it. Choices: Natural; Desert; Snowy; Volcanic; Clay; Plain. Starts as Natural.
- **Detail**: How many triangles the land has. Rough is fast on a phone; Very fine keeps every small gully. Choices: Rough; Medium; Fine; Very fine. Starts as Medium.
- **Colors**: Wire a picture (a Terrain Heightmap, a painted map) to drape it over the land seen from above. Without one the land is coloured by height and steepness. A color, starting at #66702e.
- **Crisp detail**: Lights the land from the full height field, so crags and gullies stay sharp even with few triangles. A switch, on to start with.
- **Width**: How wide the square of land is. Keep it equal to Terrain 3D (default 6) so the two line up. Starts at 6. Goes from 0.5 to 100.
- **Height**: How tall the mountains are, from the lowest ground to the highest peak. Keep it equal to Terrain 3D (default 1.5). Starts at 1.5. Goes from 0 to 20.
- **Move X** _(advanced)_: Starts at 0. Goes from -50 to 50.
- **Move Y** _(advanced)_: Up is positive. At 0 the lowest ground is at -1.5, as in Terrain 3D. Starts at 0. Goes from -20 to 20.
- **Move Z** _(advanced)_: Starts at 0. Goes from -50 to 50.
- **Edge slope** _(advanced)_: Slopes the land down to Edge height within this share of its four edges, so it does not end in mid air over a sea. 0 = off. Starts at 0. Goes from 0 to 0.5.
- **Edge height** _(advanced)_: The terrain height the edges go down to: a little under the Sea level. Starts at 0. Goes from -0.3 to 1.6.
- **Turn**: Walk around the land in the picture. Used only when no Camera is wired. Starts at 30 degrees. Goes from -180 to 180.
- **Tilt**: How high you look from. 89 is straight down. Used only when no Camera is wired. Starts at 35 degrees. Goes from 3 to 89.
- **Size in picture**: How big the land is in the picture. Used only when no Camera is wired. Starts at 1. Goes from 0.3 to 6.
- **Light azimuth** _(advanced)_: Left to right. Starts at -35 degrees. Goes from -180 to 180.
- **Light height** _(advanced)_: Starts at 40 degrees. Goes from -90 to 90.
- **Ambient light** _(advanced)_: Starts at 0.35. Goes from 0 to 1.
- **Shininess** _(advanced)_: Starts at 0.35. Goes from 0 to 1.
- **Highlight focus** _(advanced)_: Starts at 32. Goes from 2 to 256.
- **Cel shading** _(advanced)_: Posterises the light into a few flat bands. Great for pixel art. A switch, off to start with.
- **Shading bands** _(advanced)_: Starts at 3. Goes from 2 to 8, whole numbers only.
- **Light from camera** _(advanced)_: When the wired camera knows the light of the room (the World AR Camera with "Match the room's light"), use it instead of the light below. No effect with other cameras. A switch, on to start with.

## Wires in

- [Terrain](https://github.com/GustafMos/rsmps/wiki/Landscape-wire) _(needed)_: A landscape height map.
- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.
- [Material](https://github.com/GustafMos/rsmps/wiki/Material-wire) _(optional)_: What the surface of a 3D object looks like (color, shine, texture).
- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.

## Connect next

- [Terrain 3D](https://github.com/GustafMos/rsmps/wiki/Terrain-3D)
- [Scatter on Terrain](https://github.com/GustafMos/rsmps/wiki/Scatter-on-Terrain)
- [3D Scene](https://github.com/GustafMos/rsmps/wiki/3D-Scene)
