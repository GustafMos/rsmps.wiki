Brings a live picture of your screen, an app window or a browser tab into your project, for picture-in-picture while you stream.

| | |
| --- | --- |
| Family | Input |
| Added in | [0.74.1](https://github.com/GustafMos/rsmps/releases/tag/v0.74.1) (2026-12-05) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | 1 built-in template or preset |

## Known limitations

- Live preview only: an export has no live picture. Record it first, then use the clip in a Media In.
- Works on computers only: phones and tablets do not let an app capture the screen.
- Computer sound: Firefox shares none, and the desktop app can share it on Windows only.

## How to use

1. Add Screen Capture and select it. Press Choose what to capture (a big button at the top of its settings).
2. Pick a screen, a window or a tab in the list that opens. The picture appears at once.
3. Wire Image to an Output node (or to Merge to put it behind or beside your webcam).
4. Want its sound too? Tick Include sound before you choose. In the browser's list pick a Chrome tab, or Entire screen and switch on Also share system audio (a single app window has no sound). Then wire Sound to an Output node.

## In more detail

Live picture of your screen, an app window, a browser tab or RSMPS itself, for picture-in-picture while you stream. Press Choose what to capture in its settings. Needs a computer (not a phone). Live preview only: to export, record it first.

## Settings

- **Include sound**: Also share the sound of the tab, window or computer. Tick this before you press Choose what to capture, then pick a Chrome tab, or Entire screen with Also share system audio switched on. A single app window has no sound; Firefox and Safari share no sound. A switch, off to start with.
- **Frame rate**: How many pictures per second to ask for. Match project asks for the project frame rate. When the picture shows RSMPS itself it never goes above the project frame rate. Choices: Match project; Auto; 15 fps; 30 fps; 60 fps. Starts as Match project.
- **Freeze**: Hold the current picture. A switch, off to start with.
- **Mouse pointer** _(advanced)_: Show or hide the mouse pointer in the picture. Some browsers decide this themselves. Choices: Show; Hide. Starts as Show.
- **Crop left** _(advanced)_: Cut this fraction (0 to 0.49) off the left side. Crop to keep only part of the picture. Starts at 0. Goes from 0 to 0.49.
- **Crop top** _(advanced)_: Starts at 0. Goes from 0 to 0.49.
- **Crop right** _(advanced)_: Starts at 0. Goes from 0 to 0.49.
- **Crop bottom** _(advanced)_: Starts at 0. Goes from 0 to 0.49.
- **Sound level** _(advanced)_: Starts at 0 dB. Goes from -40 to 40.
- **Hear it** _(advanced)_: On: the Sound output is audible. Off: it is silent. When the sound of the whole computer is shared, it also contains what RSMPS itself plays, so it echoes: share one tab's sound instead, or turn this off. A switch, on to start with.
- **Noise gate**: A switch, off to start with.
- **Gate level**: Starts at -50 dB. Goes from -90 to -10.
- **Has sound**: A switch, off to start with.
- **Capture**: Text.
- **What is captured**: Text.
- **Live tick**: Text.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Sound](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Camera In](https://github.com/GustafMos/rsmps/wiki/Camera-In)
- [Merge](https://github.com/GustafMos/rsmps/wiki/Merge)

## See it working

These templates use it. Open one and press play.

- **Picture in picture** (template): Your screen or a window fills the picture with your webcam small in the corner, like a streamer. Select Screen Capture and press Choose what to capture. Move the webcam in the Transform node.
