Covers the surface of a 3D model with many small copies of a thing, like sprinkles on a donut.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.90.0-beta.55](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.55) (2026-12-23) |
| Used in | 2 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the 3D Model output of your model (for example a 3D Object) into Surface.
2. Optional: wire your own 3D object (or several, mixed at random) into Things to scatter. A Palette in Colors picks the colors.
3. Optional: wire a Wear Mask or a painted mask into Where: copies grow only where it is white (moss in corners, barnacles near the ground).
4. Change How many, Size, Lie flat / Stand up, and Only on top (1 = only the upward facing parts). Seed gives a different random layout. The copies turn with the surface; Top is, under advanced, can keep the top facing straight up. Wire this node's 3D Model output into the same 3D Scene as the surface, so both are drawn together.

## Needs to be wired

- **Surface** _(needed)_: Wire a 3D Model in (for example a 3D Object's 3D Model output).

## In more detail

Puts many copies of a small 3D object onto the surface of a 3D model: sprinkles on icing, pebbles on a rock, flowers on a hill. Wire several objects to mix them, or a Tree with Variants for different trees. Without your own object it scatters tiny colorful sprinkles. Where takes a Wear Mask or a painted mask: copies grow only where it is white.

## Settings

- **How many**: Starts at 400. Goes from 1 to 20000, whole numbers only.
- **Size**: 1 = each copy is about a 25th of the surface's size. Starts at 1. Goes from 0.1 to 5.
- **Size variety**: Starts at 0.3. Goes from 0 to 1.
- **How they sit**: Choices: Lie flat; Stand up; Any way. Starts as Lie flat.
- **Only on top**: 0 = everywhere. 1 = only where the surface faces straight up. Starts at 0. Goes from 0 to 1.
- **Spacing**: Keeps copies apart so they do not overlap. If there is no room, fewer are placed. Starts at 0. Goes from 0 to 1.
- **Seed**: Starts at 1. Goes from 0 to 9999, whole numbers only.
- **Sink in** _(advanced)_: Pushes copies into the surface (positive) or lifts them off it (negative). Starts at 0. Goes from -1 to 1.
- **Turn variety** _(advanced)_: How much each copy tilts away from sitting neatly. Starts at 0.2. Goes from 0 to 1.
- **Top is** _(advanced)_: The model’s top turns with the model (icing on a donut). Straight up always faces up in the scene (snow on a rock). Choices: The model’s top; Straight up. Starts as The model’s top.

## Wires in

- [Surface](https://github.com/GustafMos/rsmps/wiki/3D-model-wire) _(needed)_: A real 3D model made of meshes.
- [Things to scatter](https://github.com/GustafMos/rsmps/wiki/3D-model-wire) _(optional)_: A real 3D model made of meshes. Takes several wires.
- [Colors](https://github.com/GustafMos/rsmps/wiki/Color-list-wire) _(optional)_: A list of colors.
- [Where](https://github.com/GustafMos/rsmps/wiki/Surface-mask-wire) _(optional)_: Which places of a 3D model are worn, dirty or overgrown (edges, corners, tops), worked out from its shape on whatever model it reaches.
- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.

## Wires out

- [3D Model](https://github.com/GustafMos/rsmps/wiki/3D-model-wire): A real 3D model made of meshes.
- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [3D Object](https://github.com/GustafMos/rsmps/wiki/3D-Object)
- [3D Array](https://github.com/GustafMos/rsmps/wiki/3D-Array)
- [3D Scene](https://github.com/GustafMos/rsmps/wiki/3D-Scene)

## See it working

These templates use it. Open one and press play.

- **Worn and mossy** (template): A stone block with moss and small leaves on top and dirt in its corners, placed by its shape. Change the shape on the 3D Modeler and the moss follows.
- **Donut with sprinkles** (template): A lumpy dough ring with pink icing, sprinkles on top, a plate, soft studio light and a blurred background. Change the colors and counts.
