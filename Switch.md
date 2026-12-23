Pick one of several images by number. The index wraps around, so it pairs well with Batch Item or Time numbers.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a picture into Images.
2. Change Index in the panel until it looks right. Index: 0 = first wire. Past the last one it wraps back to the first; negative counts from the end.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Settings

- **Index**: 0 = first wire. Past the last one it wraps back to the first; negative counts from the end. Starts at 0. At least -100000.

## Wires in

- [Images](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video). Takes several wires.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Pick Layer](https://github.com/GustafMos/rsmps/wiki/Pick-Layer)
