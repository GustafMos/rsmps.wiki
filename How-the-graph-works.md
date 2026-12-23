**Nodes** do one job each. **Wires** carry the result to the next node. The order of the wires is the order of the effects.

## Only wires connect things

A node is affected only by what is wired into it. If something has no effect, check its wire first.

## Wires have types

A wire carries one kind of thing, such as a [picture](https://github.com/GustafMos/rsmps/wiki/Picture-wire), a [mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire), a [number](https://github.com/GustafMos/rsmps/wiki/Number-wire) or [sound](https://github.com/GustafMos/rsmps/wiki/Sound-wire). It only fits a socket that takes that kind. See [all wire types](https://github.com/GustafMos/rsmps/wiki/Wire-types).

## Settings can move by themselves

Many settings have a small socket beside them. Wire a number into it and the setting follows:

- **[LFO](https://github.com/GustafMos/rsmps/wiki/LFO)**: back and forth, in a loop
- **[Keyframes](https://github.com/GustafMos/rsmps/wiki/Keyframes)**: a curve you draw
- **[Beat Detector](https://github.com/GustafMos/rsmps/wiki/Beat-Detector)** or **[Envelope Follower](https://github.com/GustafMos/rsmps/wiki/Envelope-Follower)**: follows music

## Loops

Turn on **Loop** and the built-in animations repeat exactly over the length of the project. A few simulations start again at every loop instead; their pages say so.

## Groups

Select nodes and press **Ctrl+G**. They become one node that shows only the settings you choose.

## When it gets slow

Switch heavy nodes off with **B** while you work, or lower the **Preview** percentage. Neither the preview size nor the speed changes the size of the exported file.
