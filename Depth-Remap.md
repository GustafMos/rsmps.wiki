Converts a depth picture between conventions: the Depth output of the 3D nodes (distance in scene units) and a depth map (white = near), which Depth Slice, Defocus, Image to 3D and.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.6.0](https://github.com/GustafMos/rsmps/releases/tag/v0.6.0) (2026-11-16) |
| Last updated | [0.90.0-beta.55](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.55) (2026-12-23) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Depth.
2. Change Convert, Near distance and Far distance in the panel until it looks right. Near distance: Scene units that map to white. Use the same two numbers as Image to Splats.
3. Its outputs are Depth and Mask (near = white): wire the ones you need into the nodes that use them.

## Needs to be wired

- **Depth** _(needed)_: Wire a picture here.

## In more detail

Converts a depth picture between conventions: the Depth output of the 3D nodes (distance in scene units) and a depth map (white = near), which Depth Slice, Defocus, Image to 3D and Image to Splats read.

## Settings

- **Convert**: A depth map is white = near, black = far. 3D distance is the Depth output of 3D Object, SDF 3D and Image to 3D: scene units in red, alpha 1 where something was hit. Choices: 3D distance to depth map; Depth map to 3D distance. Starts as 3D distance to depth map.
- **Near distance**: Scene units that map to white. Use the same two numbers as Image to Splats. Starts at 3.5. Goes from 0.05 to 100.
- **Far distance**: Scene units that map to black. Starts at 5.5. Goes from 0.05 to 200.
- **Lens spacing**: Map steps are even in 1 / distance, as a real lens blurs: near things get most of the range. Turn on before Defocus for a true depth of field. A switch, off to start with.
- **Invert**: Flip the result (black = near). A switch, off to start with.

## Wires in

- [Depth](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Depth](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Mask (near = white)](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [Depth from Image](https://github.com/GustafMos/rsmps/wiki/Depth-from-Image)
- [AI Depth](https://github.com/GustafMos/rsmps/wiki/AI-Depth)
- [Depth Slice](https://github.com/GustafMos/rsmps/wiki/Depth-Slice)

## See it working

These templates use it. Open one and press play.

- **Donut with sprinkles** (template): A lumpy dough ring with pink icing, sprinkles on top, a plate, soft studio light and a blurred background. Change the colors and counts.
