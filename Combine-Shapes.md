Cuts a second shape out of the first, joins them, or keeps only where they overlap. Works on any images by where they are see-through.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Last updated | [0.74.0](https://github.com/GustafMos/rsmps/releases/tag/v0.74.0) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the shape you want to keep into Shape.
2. Wire the second shape, text or cutout into Cut with / join.
3. Pick Subtract, Union, Intersect or Exclude.

## Needs to be wired

- **Shape** _(needed)_: The shape (or any image with see-through parts) to start from.

## In more detail

Cuts one shape out of another, joins them, or keeps only where they overlap. Works on any two images by their transparency: two Shape nodes, text, a cutout. The second image is resampled to the size of the first.

## Settings

- **Operation**: Judged by where each image is solid or see-through (transparency). Choices: Subtract; Union; Intersect; Exclude. Starts as Subtract.

## Wires in

- [Shape](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Cut with / join](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Shape](https://github.com/GustafMos/rsmps/wiki/Shape)
- [Combine Masks](https://github.com/GustafMos/rsmps/wiki/Combine-Masks)
- [SDF Boolean](https://github.com/GustafMos/rsmps/wiki/SDF-Boolean)
