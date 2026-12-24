Images and videos to process. Add many files: the graph runs once per file when exporting a batch.

| | |
| --- | --- |
| Family | Input |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.90.0-beta.56](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.56) (2026-12-24) |
| Used in | 11 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes a picture by itself.
2. Choose your file in Media. Change In / out, Frame rate and Full resolution in the panel until it looks right. In / out: Use only this part of each video: drag the two ends. 0 = start of the clip, 1 = its end.
3. Its outputs are Image and Sound: wire the ones you need into the nodes that use them.

## Settings

- **Media**: Your own files: drop them on the node or choose them here.
- **In / out**: Use only this part of each video: drag the two ends. 0 = start of the clip, 1 = its end. Two numbers, starting at 0 and 1 of the picture size (0 to 1). Each goes from 0 to 1.
- **Frame rate**: Play the clip at this many of ITS frames per second (slower or faster than recorded). 0 = the rate stored in the file. Handy for scanned sequences and stop motion. Starts at 0 Hz. Goes from 0 to 240.
- **Full resolution**: Off: media larger than the project frame is read at project size, which saves a lot of memory and looks the same. Turn on to crop or zoom into a large source. A switch, off to start with.
- **Loop video**: Repeat the clip when the project is longer than it. A switch, on to start with.
- **Start offset**: Starts at 0 seconds.
- **Volume**: Only used when the Sound output is connected. Starts at 0 dB. Goes from -60 to 24.
- **Mute**: A switch, off to start with.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Sound](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.

## Connect next

- [Camera In](https://github.com/GustafMos/rsmps/wiki/Camera-In)

## See it working

These templates use it. Open one and press play.

- **Different effects on tracked regions** (template): Finds bright spots in your clip, follows them, and gives each one its own look: pixelated, inverted, and so on. Change Give effects to share them out another way.
- **Boxes on moving things** (template): Finds everything that moves in your clip and draws a numbered box on it. Works best with a steady camera.
- **Face filter (big eyes)** (template): Finds every face in your photo or clip and blows up the eyes, like a selfie-app filter. Pick other effects in Face Warp.
