Cuts the picture down to one region and keeps it at a fixed size, like a camera that follows one thing.

| | |
| --- | --- |
| Family | Detect & Track |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.57.0](https://github.com/GustafMos/rsmps/releases/tag/v0.57.0) (2026-11-27) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire your picture into Picture.
2. Wire regions into Regions (boxes), through Track so the box moves smoothly.
3. Choose which region with Region number or Or region with id.

## Needs to be wired

- **Picture** _(needed)_: The picture to cut from.
- **Regions (boxes)** _(needed)_: The boxes to cut out.

## In more detail

Cuts the image down to one region and outputs it at a fixed size: a "follow cam" that stays on a tracked subject, or a way to extract a subject as its own picture. Put Track before it for smooth movement.

## Settings

- **Region number**: 0 = the first region in the list. Starts at 0. Goes from 0 to 63, whole numbers only.
- **Or region with id**: -1 = use the region number instead. Starts at -1. At least -1.
- **Output width**: In pixels. Starts at 256. Goes from 1 to 4096, whole numbers only.
- **Output height**: Starts at 256. Goes from 1 to 4096, whole numbers only.
- **Padding**: Fraction of the region size added on each side. Starts at 0.15. Goes from 0 to 3.
- **Keep in frame**: Slides the window back when it would leave the picture. A switch, on to start with.
- **When missing**: What to do if the region is missing. Choices: Show the whole frame; Transparent. Starts as Show the whole frame.

## Wires in

- [Picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Regions (boxes)](https://github.com/GustafMos/rsmps/wiki/Regions-wire) _(needed)_: Areas found in the picture (such as faces or objects), each with a box.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Tracker](https://github.com/GustafMos/rsmps/wiki/Tracker)
- [Blob Tracker](https://github.com/GustafMos/rsmps/wiki/Blob-Tracker)
- [Filter Regions](https://github.com/GustafMos/rsmps/wiki/Filter-Regions)
