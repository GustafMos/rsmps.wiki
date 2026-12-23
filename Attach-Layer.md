Attaches a depth map, normals, an object matte or motion to a picture so it travels along the wire with it.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.90.0-beta.28](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.28) (2026-12-15) |
| Last updated | [0.90.0-beta.28](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.28) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the picture into Image and the extra picture (for example a depth map from Depth from Image) into Layer picture.
2. Pick what the extra picture is in the Layer setting.
3. Wire Image on to the next nodes. The viewer names the layers next to the node name.
4. To use a layer as a picture again, add Pick Layer.

## Needs to be wired

- **Image** _(needed)_: Wire the picture here.
- **Layer picture** _(needed)_: Wire the depth map, normals or matte here.

## In more detail

Attaches a depth map, normals, an object matte or motion to a picture, so the extra picture travels with it along the wire (colour work in between keeps it). Pick Layer takes it out again.

## Settings

- **Layer**: What the picture wired into Layer picture is: a depth map, normals, an object matte or motion. Choices: Depth; Normals; Matte; Motion. Starts as Depth.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Layer picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Pick Layer](https://github.com/GustafMos/rsmps/wiki/Pick-Layer)
- [Depth from Image](https://github.com/GustafMos/rsmps/wiki/Depth-from-Image)
- [AI Depth](https://github.com/GustafMos/rsmps/wiki/AI-Depth)
