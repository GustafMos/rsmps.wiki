Sets the land beside an Endless Road.

| | |
| --- | --- |
| Family | Generate |
| Added in | next beta |
| Last updated | next beta |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it next to an Endless Road, or use the + button under Parts there.
2. Check that Part is wired into the road’s Parts.
3. Write landscape names into Looks, or turn Road bend and Scenery.

## In more detail

The land the road of an Endless Road runs through: which landscapes, how much it bends and how much stands beside it.

## Settings

- **Looks**: Landscape of each project, one name per line, taken in turn. Empty = all. Violet night, Meadow noon, Golden evening, Paper day, Pagoda blossom, Dry summer, Red night, Hot thermal, Teal night, Moon, Dusk violet, Above clouds, Town night, Snow. Text.
- **Road bend**: Starts at 1. Goes from 0 to 2.
- **Scenery**: Starts at 1. Goes from 0 to 1.
- **Stretch length** _(advanced)_: Metres of road for each project. Starts at 240. Goes from 80 to 800.
- **Lengths** _(advanced)_: How long each project's road is compared with the others: "1.35 1 1". 1.9:0.6 keeps 0.6 of it for after the last billboard. Empty = all the same. Text.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Part](https://github.com/GustafMos/rsmps/wiki/Part-wire): Some settings of one node type, from one of its part nodes, into that node's "parts" input.

## Connect next

- [Endless Road](https://github.com/GustafMos/rsmps/wiki/Endless-Road)
