Plays one camera after another, so one scene is seen from several shots.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.90.0-beta.54](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.54) (2026-12-23) |
| Last updated | [0.90.0-beta.54](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.54) (2026-12-23) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire two or more 3D Cameras (or Path Cameras) into Cameras, then wire the output into the Camera socket of a 3D Scene.
2. Write the Shot list, one line each: seconds, then the camera, e.g. "0 1", "4 2", "7 1". Left empty, the time is split evenly.
3. Raise Blend to glide from one camera to the next instead of cutting.

## Needs to be wired

- **Cameras** _(needed)_: Wire at least one camera (3D Camera or Path Camera) into Cameras.

## In more detail

Switches between several cameras over time, like cuts in a film: wire the cameras in, list when each one takes over, and wire the result into a 3D Scene. Motion blur, echoes and frame blending never mix two shots across a hard cut.

## Settings

- **Shot list**: One shot per line: the second it starts, then the camera number (1 = first wired) or a name of your own, e.g. "0 wide", "7 feet". Names go to the cameras in the order they first appear. Empty = equal shots. Text.
- **Blend**: 0 = hard cut. Longer glides from the old camera to the new one. Starts at 0 seconds. Goes from 0 to 10.

## Wires in

- [Cameras](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it. Takes several wires.

## Wires out

- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire): A 3D camera: the point of view, field of view and what it carries with it.

## Connect next

- [3D Camera](https://github.com/GustafMos/rsmps/wiki/3D-Camera)
- [Path Camera](https://github.com/GustafMos/rsmps/wiki/Path-Camera)
- [3D Scene](https://github.com/GustafMos/rsmps/wiki/3D-Scene)
