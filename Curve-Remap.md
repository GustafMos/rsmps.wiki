Reshape any number with a drawn curve: a number goes in, the curve decides what comes out. Good for loudness to height, or any non-straight response.

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | 4 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it. It needs no wires: it makes a number by itself.
2. Change Number in, Curve start and Input at curve end in the panel until it does what you want.
3. Use the Number output: wire it into the small socket beside any setting to make that setting follow it.

## Settings

- **Number in**: Starts at 0.5. At least -1000000.
- **Curve start**: Starts at 0. At least -1000000.
- **Input at curve end**: Starts at 1. At least -1000000.
- **Curve**: A curve you draw over the length of the loop.
- **Clamp ends**: Hold the end values outside the input range. A switch, on to start with.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Number](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Keyframes](https://github.com/GustafMos/rsmps/wiki/Keyframes)
- [Motion Path](https://github.com/GustafMos/rsmps/wiki/Motion-Path)
- [MIDI Trigger](https://github.com/GustafMos/rsmps/wiki/MIDI-Trigger)

## See it working

These templates use it. Open one and press play.

- **Fall through pictures** (template): Scroll down and fall through your pictures: cloud gathers, each turns sharp, and you fly through it into the next.
- **Live portfolio page** (template): A whole portfolio website you fall through: your name, your projects over the moving pictures, a page for each, a drifting index and an About page. Press Export website.
- **Two faces** (template): A website where a cloud of soft discs turns from one of your pictures into the next as you scroll. Press Export website.
