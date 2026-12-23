Steadies shaky handheld video by moving the picture against the shake.

| | |
| --- | --- |
| Family | Transform |
| Added in | [0.40.0](https://github.com/GustafMos/rsmps/releases/tag/v0.40.0) (2026-11-26) |
| Last updated | [0.90.0-beta.19](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.19) (2026-12-14) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the video into Image.
2. Press Analyse once in its settings: the camera motion of the whole clip is measured and saved.
3. Choose Smooth camera to keep slow pans, or hold the first frame still.

## Needs to be wired

- **Image** _(needed)_: The shaky video.

## In more detail

Steadies shaky handheld video and smooths a hyperlapse. Press Analyse once: the camera motion of the whole clip is measured (no AI, nothing leaves your device) and saved. After that the picture is moved against the shake, either keeping the slow pans and walks (Smooth camera) or holding the first framing like a tripod (Locked off). Until it is analysed the picture passes through unchanged.

## Settings

- **Mode**: Smooth camera keeps the pans and walks you meant and removes the shake. Locked off tries to hold the first framing like a tripod. Choices: Smooth camera; Locked off. Starts as Smooth camera.
- **Smoothness**: How many seconds the camera path is smoothed over. Longer = steadier but a pan starts a little late. With the project loop on, the smoothing wraps round so the loop point does not jump. For a hyperlapse of shots a few seconds apart, use several of its shots. Starts at 1 seconds. Goes from 0.1 to 20.
- **Fix rotation**: Also take out the tilt of the horizon. A switch, on to start with.
- **Fix zoom**: Also take out the camera moving in and out. Off by default: the zoom is the least certain thing to measure. A switch, off to start with.
- **Strength**: 0 = the picture as shot, 1 = fully stabilised. Starts at 1. Goes from 0 to 1.
- **Edges**: What shows where the moved picture does not reach the frame. Zoom in to hide enlarges the whole clip just enough; Fill from nearby frames borrows the missing strip from the frames before and after. Choices: Zoom in to hide; Mirror; Stretch; Transparent; Fill from nearby frames. Starts as Zoom in to hide.
- **Max zoom**: The most Zoom in to hide may enlarge the picture. Where that is not enough the edge is stretched. Starts at 1.5. Goes from 1 to 4.
- **Show track**: Draws the camera path in the corner: orange = as shot, blue = stabilised, white dot = this frame. A switch, off to start with.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Stop Motion](https://github.com/GustafMos/rsmps/wiki/Stop-Motion)
- [Fake 360](https://github.com/GustafMos/rsmps/wiki/Fake-360)
