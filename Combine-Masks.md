Adds, subtracts or intersects two masks. B is resampled to the size of A.

| | |
| --- | --- |
| Family | Mask |
| Added in | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Last updated | [0.4.0](https://github.com/GustafMos/rsmps/blob/main/CHANGELOG.md) (2026-11-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a mask into A.
2. You can also wire a mask into B (optional).
3. Change Operation in the panel until it does what you want.
4. Use the Mask output: wire it into the Mask socket of an effect to limit where it works.

## Needs to be wired

- **A** _(needed)_: Wire a mask here.

## Settings

- **Operation**: Choices: Union; Add; Subtract; Intersect; Multiply; Difference. Starts as Union.

## Wires in

- [A](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(needed)_: A black and white picture that says where an effect applies (white = yes).
- [B](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire) _(optional)_: A black and white picture that says where an effect applies (white = yes).

## Wires out

- [Mask](https://github.com/GustafMos/rsmps/wiki/Mask-one-channel-wire): A black and white picture that says where an effect applies (white = yes).

## Connect next

- [AI Mask](https://github.com/GustafMos/rsmps/wiki/AI-Mask)
- [Facing Mask](https://github.com/GustafMos/rsmps/wiki/Facing-Mask)
- [Gradient Mask](https://github.com/GustafMos/rsmps/wiki/Gradient-Mask)
- [Feather Mask](https://github.com/GustafMos/rsmps/wiki/Feather-Mask)
