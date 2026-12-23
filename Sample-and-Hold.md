Update a number only now and then and keep it still in between: every few frames, or whenever a trigger number goes above 0.5 (for example a MIDI note).

| | |
| --- | --- |
| Family | Math & Utility |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.90.0-beta.45](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.45) (2026-12-22) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a number into Number.
2. You can also wire a number into Trigger (optional).
3. Change Update, Every N frames and Look back in the panel until it does what you want. Look back: If no trigger happened this recently the value stays at what it was at the start of this window.
4. Use the Number output: wire it into the small socket beside any setting to make that setting follow it.

## Needs to be wired

- **Number** _(needed)_: Wire a number here.

## Settings

- **Update**: Choices: Every few frames; When the trigger fires. Starts as Every few frames.
- **Every N frames**: Starts at 4. At least 1.
- **Look back**: If no trigger happened this recently the value stays at what it was at the start of this window. Starts at 4 seconds. Goes from 0.1 to 60.
- **Loop with project**: Steps follow the loop and triggers wrap around it. Turn off for live signals. A switch, on to start with.
- **Live delay** _(advanced)_: On a live source: By pictures counts drawn pictures, so the delay grows when the computer is slow. By the clock keeps the delay the same in seconds and gets choppier instead. Choices: By pictures; By the clock. Starts as By pictures.

## Wires in

- [Number](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(needed)_: A single number.
- [Trigger](https://github.com/GustafMos/rsmps/wiki/Number-wire) _(optional)_: A single number.

## Wires out

- [Number](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [LFO](https://github.com/GustafMos/rsmps/wiki/LFO)
- [Beat Detector](https://github.com/GustafMos/rsmps/wiki/Beat-Detector)
- [MIDI Trigger](https://github.com/GustafMos/rsmps/wiki/MIDI-Trigger)
