Builds one picture from separate channel pictures. A channel with nothing wired comes from the Base picture.

| | |
| --- | --- |
| Family | Color |
| Added in | [0.90.0-beta.19](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.19) (2026-12-14) |
| Last updated | [0.90.0-beta.19](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.19) (2026-12-14) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Base (optional): every channel you leave empty comes from it.
2. Wire a gray picture into Red, Green, Blue or Alpha to replace that channel.
3. Use Split Channels to get the gray pictures from a picture, and change them on the way.

## In more detail

Puts gray pictures back together into one picture: one for red, green, blue and alpha (or brightness and two color differences).

## Settings

- **Join from**: Choices: Red, green, blue (The pictures are red, green, blue and alpha); Brightness and color (The pictures are brightness, blue difference, red difference and alpha (what Split Channels gives in its Brightness and color mode)). Starts as Red, green, blue.

## Wires in

- [Red](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Green](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Blue](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Alpha](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Base](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Split Channels](https://github.com/GustafMos/rsmps/wiki/Split-Channels)
- [Channels](https://github.com/GustafMos/rsmps/wiki/Channels)
