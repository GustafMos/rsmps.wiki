Moves, turns or resizes every letter of a Text separately. It does nothing alone: it hands a Letter effects wire to a Text.

| | |
| --- | --- |
| Family | Generate |
| Added in | [0.80.0-beta.1](https://github.com/GustafMos/rsmps/releases/tag/v0.80.0-beta.1) (2026-12-07) |
| Last updated | [0.80.0-beta.1](https://github.com/GustafMos/rsmps/releases/tag/v0.80.0-beta.1) (2026-12-07) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire the Letter effects output into the Letter effects socket of a Text node. The letters now ride up and down in a wave.
2. Vary by: "Wave through letters" ripples along the text, "Random per letter" scatters them, "Same for all" shifts the whole text.
3. Move across, Move down, Turn and Size say how far each letter goes at its most. Size 1 = unchanged.
4. Wave speed makes it move; for Random, Jitter speed re-rolls the letters that many times a second (0 = they stay put).

## In more detail

Moves, turns and resizes each letter of a Text on its own: all the same, random per letter (jitter), or a wave running through the letters. Wire its Letter effects output into a Text node.

## Settings

- **Vary by**: Choices: Wave through letters; Random per letter; Same for all. Starts as Wave through letters.
- **Move across**: Starts at 0 pixels. Goes from -1000 to 1000.
- **Move down**: Negative moves letters up. Starts at 20 pixels. Goes from -1000 to 1000.
- **Turn**: Starts at 0 degrees. Goes from -360 to 360.
- **Size**: 1 = unchanged. 1.5 = up to half as big again. Starts at 1. Goes from 0.05 to 4.
- **Wave speed**: Waves per second (wave), or how many times a second the letters re-roll (random: 0 = they stay put). Starts at 0.5. Goes from 0 to 20.
- **Letters per wave**: Starts at 8. Goes from 1 to 100.
- **Seed**: Change it for a different random look. Starts at 1. Goes from 0 to 9999, whole numbers only.

## Wires in

- [Letter effects](https://github.com/GustafMos/rsmps/wiki/Letter-effects-wire) _(optional)_: Effects for the letters of a Text node (typing in, moving letters, letter colors), chained one after another.

## Wires out

- [Letter effects](https://github.com/GustafMos/rsmps/wiki/Letter-effects-wire): Effects for the letters of a Text node (typing in, moving letters, letter colors), chained one after another.

## Connect next

- [Text](https://github.com/GustafMos/rsmps/wiki/Text)
- [Write On](https://github.com/GustafMos/rsmps/wiki/Write-On)
- [Letter Colors](https://github.com/GustafMos/rsmps/wiki/Letter-Colors)
