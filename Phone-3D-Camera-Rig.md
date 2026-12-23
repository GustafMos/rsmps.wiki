Replaced by Phone Link, whose Camera output already follows the phone. This old node still works in saved projects: wire Phone Motion's yaw, pitch and roll (and position) in.

_Older node: opens in old projects, no longer in the Add menu._

| | |
| --- | --- |
| Family | Input |
| Added in | [0.6.0](https://github.com/GustafMos/rsmps/releases/tag/v0.6.0) (2026-11-16) |
| Last updated | [0.66.0](https://github.com/GustafMos/rsmps/releases/tag/v0.66.0) (2026-12-01) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a camera into Camera.
2. Change Yaw, Pitch and Roll in the panel until it does what you want. Yaw: Wire Phone Motion → Yaw.
3. Use the Camera output: wire it into a node that takes a camera.

## Settings

- **Yaw**: Wire Phone Motion → Yaw. Starts at 0 degrees. At least -1000000.
- **Pitch**: Wire Phone Motion → Pitch. Held within ±89.5° so the horizon never flips. Starts at 0 degrees. At least -1000000.
- **Roll**: Wire Phone Motion → Roll. Starts at 0 degrees. At least -1000000.
- **Move X**: Wire Phone Motion → Position X (meters). Scaled by "Scene units per meter". Starts at 0. At least -1000000.
- **Move Y**: Starts at 0. At least -1000000.
- **Move Z**: Starts at 0. At least -1000000.
- **Units per meter**: Starts at 1. Goes from -1000 to 1000.
- **Height offset**: Raises or lowers the camera. Starts at 0. Goes from -1000 to 1000.
- **Orbit mode**: Off: the camera turns its head where it stands. On: the phone swings the camera round the target, always looking at it. A switch, off to start with.
- **Lock roll**: Ignore the phone's roll: the horizon stays level. A switch, off to start with.

## Wires in

- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire) _(optional)_: A 3D camera: the point of view, field of view and what it carries with it.

## Wires out

- [Camera](https://github.com/GustafMos/rsmps/wiki/Camera-wire): A 3D camera: the point of view, field of view and what it carries with it.

## Connect next

- [AR Camera](https://github.com/GustafMos/rsmps/wiki/AR-Camera)
- [Camera In](https://github.com/GustafMos/rsmps/wiki/Camera-In)
- [Phone Camera](https://github.com/GustafMos/rsmps/wiki/Phone-Camera)
