Cross-fade between two images. If they differ in size, image B is stretched to the size of A.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into A.
2. You can also wire a picture into B (optional).
3. Change Factor in the panel until it looks right. Factor: 0 = only A, 1 = only B. Wire a number (e.g. LFO) to fade over time.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **A** _(needed)_: Wire a picture here.

## Settings

- **Mix**: 0 = only A, 1 = only B. Wire a number (e.g. Animate) to fade over time. Starts at 0.5. Goes from 0 to 1.

## Wires in

- [A](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [B](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Merge](https://github.com/GustafMos/rsmps/wiki/Merge)
