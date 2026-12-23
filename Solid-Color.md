Folded into the Color node: Color now fills the frame when you plug it into a picture input. This one stays so older projects look the same. It can still take its size from a picture.

_Older node: opens in old projects, no longer in the Add menu._

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | 5 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a picture into Size from.
2. Change Color in the panel until it looks right.
3. Use the Image output: wire it into the next effect, or into Output to see the result.

## Settings

- **Color**: A color, starting at #2e3347.

## Wires in

- [Size from](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Color](https://github.com/GustafMos/rsmps/wiki/Color)
- [Gradient](https://github.com/GustafMos/rsmps/wiki/Gradient)
- [Bend 3D](https://github.com/GustafMos/rsmps/wiki/Bend-3D)
- [Displace 3D](https://github.com/GustafMos/rsmps/wiki/Displace-3D)

## See it working

These templates use it. Open one and press play.

- **Paint out a passer-by** (template): Something crosses a wall and Paint Out removes it, using what other frames show there. Click the Before node to see it with the ball. Swap in your video and a mask that moves with the thing.
- **Things floating in water** (template): A box of water with a cube that floats and a ball that sinks. Press play. Select the cube or the ball and open Put in liquid to change what it does.
- **Neon tube drawing on** (template): A glowing neon tube draws itself along a spiral, over and over. Change the shape on 3D Path, the thickness and color on Tube Along Path, or draw your own path.
