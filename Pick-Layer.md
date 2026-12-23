Takes one extra layer (depth, normals, matte or motion) off a picture and gives it as a normal picture.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.90.0-beta.28](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.28) (2026-12-15) |
| Last updated | [0.90.0-beta.28](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.28) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture that carries layers into Image. The viewer names them next to the node name.
2. Pick the layer in the Layer setting.
3. Wire Image on to Output, a Depth of Field or any node that wants that picture.

## Needs to be wired

- **Image** _(needed)_: Wire a picture that carries layers here.

## In more detail

Takes a depth map, normals, an object matte or motion that travels with a picture and gives it as a normal picture.

## Settings

- **Layer**: Which layer of the picture to take. Choices: Depth; Normals; Matte; Motion. Starts as Depth.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Attach Layer](https://github.com/GustafMos/rsmps/wiki/Attach-Layer)
- [Depth from Image](https://github.com/GustafMos/rsmps/wiki/Depth-from-Image)
- [Depth Remap](https://github.com/GustafMos/rsmps/wiki/Depth-Remap)
