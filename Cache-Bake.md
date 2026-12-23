Bake everything before this node into a stored sequence. Baked, the nodes upstream are not calculated at all, so a finished piece of the graph stops costing time and memory.

| | |
| --- | --- |
| Family | Time |
| Added in | [0.5.0](https://github.com/GustafMos/rsmps/releases/tag/v0.5.0) (2026-11-16) |
| Last updated | [0.90.0-beta.23](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.23) (2026-12-15) |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. It already works on its own. To feed it, wire a picture into Image.
2. Change Use, Follow edits and Export baked in the panel until it looks right. Use: Always live ignores the baked picture and calculates the nodes before this one as usual (the bake is kept).
3. Its outputs are Image and Stale: wire the ones you need into the nodes that use them.

## In more detail

Bake everything before this node into a stored sequence. Baked, the nodes upstream are not calculated at all, so a finished piece of the graph stops costing time and memory. Unbaked it does nothing.

## Settings

- **Use**: Always live ignores the baked picture and calculates the nodes before this one as usual (the bake is kept). Choices: Use cache; Always live. Starts as Use cache.
- **Follow edits**: Go live when the graph before it changes. Off: the baked picture stays until you bake again, and the node only reports that it is out of date. On: any edit before this node makes it live again. A switch, off to start with.
- **Export baked**: Export from a compressed bake. A lossless bake is always used when exporting. A compressed bake is only an approximation, so exports re-render live unless this is on. A switch, off to start with.
- **Baked sequence**: Text.
- **Baked from**: Text.
- **Bake quality**: Text.
- **Baked for item**: Text.
- **Baked unit**: Text.
- **Baked width**: Text.
- **Baked frame size**: Text.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).
- [Stale](https://github.com/GustafMos/rsmps/wiki/Number-wire): A single number.

## Connect next

- [Freeze Frame](https://github.com/GustafMos/rsmps/wiki/Freeze-Frame)
