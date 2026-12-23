Animates a virtual camera over a background and cutout layers (back to front) so nearer layers move more: a looping 2.5D parallax. Manual mode lets you drive the camera yourself.

| | |
| --- | --- |
| Family | Composite |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Background.
2. You can also wire a picture into Layers (back to front) (optional).
3. Change Motion, Amount and Cycles per loop in the panel until it looks right. Amount: Camera travel; the nearest layer moves by this much.
4. Use the Image output: wire it into the next effect, or into Output to see the result.

## Needs to be wired

- **Background** _(needed)_: Wire a picture here.

## Settings

- **Motion**: Choices: Sway horizontal; Sway vertical; Circle; Figure eight; Push in / out; Manual. Starts as Sway horizontal.
- **Amount**: Camera travel; the nearest layer moves by this much. Starts at 24 pixels. Goes from 0 to 500.
- **Speed**: Starts at 1 cycles per loop, or per second (the unit button). Goes from 1 to 16, whole numbers only.
- **Camera X**: Starts at 0 pixels. Goes from -500 to 500.
- **Camera Y**: Starts at 0 pixels. Goes from -500 to 500.
- **Camera zoom**: Push in (+) or out (-). Nearer layers scale more. Starts at 0. Goes from -0.5 to 0.5.
- **Depth spread**: 0 = everything moves together, 1 = front layer moves by the full amount, above 1 exaggerates. Starts at 1. Goes from 0 to 3.
- **Background motion**: Share of the camera motion the background follows. Starts at 0.1. Goes from 0 to 1.
- **Extra overscan**: Starts at 0 percent. Goes from 0 to 50.
- **Auto overscan**: Scales each layer just enough that its shifted edges never show. A switch, on to start with.
- **Rotation**: Subtle tilt that follows the camera (scaled by depth). Starts at 0 degrees. Goes from -15 to 15.

## Wires in

- [Background](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Layers (back to front)](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video). Takes several wires.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Depth Slice](https://github.com/GustafMos/rsmps/wiki/Depth-Slice)
- [Depth from Image](https://github.com/GustafMos/rsmps/wiki/Depth-from-Image)
- [Split Layers](https://github.com/GustafMos/rsmps/wiki/Split-Layers)
