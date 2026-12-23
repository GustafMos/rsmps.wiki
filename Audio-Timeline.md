Arrange audio and MIDI clips on tracks like in a music app, layer and offset them, loop them, and record new takes into it.

| | |
| --- | --- |
| Family | Audio Source |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.90.0-beta.46](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.46) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a sound into Record audio.
2. Change Track out, Volume and Run past loop end in the panel until it sounds right. Track out: Track id or name that feeds the last two outputs.
3. Its outputs are All audio, All MIDI, Track audio and Track MIDI: wire the ones you need into the nodes that use them.

## Settings

- **Tracks and clips**: Edited with the timeline editor.
- **Track out**: Track id or name that feeds the last two outputs. Text.
- **Volume**: Starts at 0 dB. Goes from -60 to 24.
- **Run past loop end**: A switch, on to start with.
- **Loop**: Choices: With the project loop; Own loop length. Starts as With the project loop.
- **Loop bars**: The timeline's own loop length, in bars. Starts at 4. Goes from 1 to 256, whole numbers only.
- **Tempo BPM**: Starts at 120. Goes from 30 to 300.
- **Snap to grid**: Used by the editor and quantize tools; playback is never snapped. Choices: Off; Bar; 1/2; 1/4 beat; 1/8; 1/16; 1/32. Starts as 1/16.
- **Loop recording**: What happens when the loop repeats while recording. Choices: Overdub; Takes; Replace what was there. Starts as Overdub.
- **Count-in bars**: Starts at 0. Goes from 0 to 8, whole numbers only.
- **Metronome**: Click while recording (never in exports). A switch, off to start with.
- **Monitor**: Hear what is being recorded. A switch, on to start with.
- **Latency ms**: Added to the detected device latency. Raise it if recorded parts land late. Starts at 0. Goes from -250 to 500.
- **Longest recording**: Starts at 600 seconds. Goes from 5 to 3600.

## Wires in

- [Record audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire) _(optional)_: Sound.
- [Record MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire) _(optional)_: Musical notes (MIDI).

## Wires out

- [All audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.
- [All MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire): Musical notes (MIDI).
- [Track audio](https://github.com/GustafMos/rsmps/wiki/Sound-wire): Sound.
- [Track MIDI](https://github.com/GustafMos/rsmps/wiki/Notes-MIDI-wire): Musical notes (MIDI).

## Connect next

- [Audio File](https://github.com/GustafMos/rsmps/wiki/Audio-File)
