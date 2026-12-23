Replaced by Phone Link, which carries the picture, the movement and the sound over one QR code. This old node still works in saved projects.

_Older node: opens in old projects, no longer in the Add menu._

| | |
| --- | --- |
| Family | Input |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.74.5](https://github.com/GustafMos/rsmps/releases/tag/v0.74.5) (2026-12-05) |
| Used in | No built-in template yet |

## Known limitations

- Needs the desktop app or a local copy of RSMPS run with its local server (npm run dev:lan); the hosted web version cannot run it.
- Live preview only: an export has no live picture. Record it first, then use the clip in a Media In.

## How to use

1. Add it. It needs no wires: it makes a picture by itself.
2. Change Session, Mirror and Freeze in the panel until it looks right. Mirror: Flip horizontally.
3. Its outputs are Image, Sound and Silent tap (always live): wire the ones you need into the nodes that use them.

## In more detail

Replaced by Phone Link, which carries the picture, the movement and the sound over one QR code. This old node still works in saved projects. Needs the app started with "npm run dev:lan" and both devices on the same Wi-Fi.

## Settings

- **Session**: Text.
- **Mirror**: Flip horizontally. A switch, off to start with.
- **Freeze**: Hold the current frame. A switch, off to start with.
- **Rotate**: Auto uses the picture as the phone sends it (phones usually report their orientation). Choices: Auto; 0°; 90° clockwise; 180°; 270° clockwise. Starts as Auto.
- **Input gain**: Starts at 0 dB. Goes from -40 to 40.
- **Hear the phone**: Play the phone's sound on your speakers too. Off: it still goes to the Audio Output, the stream and recordings, you just don't hear it (a phone near the speakers feeds back). A switch, off to start with.
- **Noise gate**: A switch, off to start with.
- **Gate level**: Starts at -50 dB. Goes from -90 to -10.
- **Link delay ms**: How late the phone sound arrives (WiFi + WebRTC, typically 100-300 ms). A Timeline recording this sound moves the take earlier by this much so it lines up. Starts at 150. Goes from 0 to 1000.
- **Live tick**: Text.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Sound](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.
- [Silent tap (always live)](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Camera In](https://github.com/GustafMos/rsmps/wiki/Camera-In)
- [AR Camera](https://github.com/GustafMos/rsmps/wiki/AR-Camera)
- [Phone 3D Camera Rig](https://github.com/GustafMos/rsmps/wiki/Phone-3D-Camera-Rig)
