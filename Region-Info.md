Reads numbers (position, size, id, count) from one region, so they can drive any setting.

| | |
| --- | --- |
| Family | Detect & Track |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.57.0](https://github.com/GustafMos/rsmps/releases/tag/v0.57.0) (2026-11-27) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire regions into Regions to read.
2. Choose which region: by number, or by id.
3. Wire an output such as Center X into any number setting of another node.

## Needs to be wired

- **Regions to read** _(needed)_: The regions to read numbers from.

## In more detail

Reads numbers from one region: center position, size, score, id and how many regions there are. Wire them into any number setting (every number setting has a socket) so tracked positions can drive any effect.

## Settings

- **Region number**: 0 = the first region in the list. Starts at 0. Goes from 0 to 63, whole numbers only.
- **Or region with id**: -1 = use the region number instead. Starts at -1. At least -1.
- **Fallback value**: Used for position, size and score when the region does not exist. Starts at 0. Goes from -1000 to 1000.

## Wires in

- [Regions to read](https://github.com/GustafMos/rsmps/wiki/Regions-wire) _(needed)_: Areas found in the picture (such as faces or objects), each with a box.

## Wires out

- [Center X](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Center Y](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Width](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Height](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Score](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Id](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Count](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.
- [Center XY](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.
- [Size XY](https://github.com/GustafMos/rsmps/wiki/Position-three-numbers-wire): Three numbers (x, y, z), such as a position or a direction in 3D.

## Connect next

- [Tracker](https://github.com/GustafMos/rsmps/wiki/Tracker)
- [Blob Tracker](https://github.com/GustafMos/rsmps/wiki/Blob-Tracker)
