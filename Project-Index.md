Sets the list of all projects.

| | |
| --- | --- |
| Family | Web |
| Added in | next beta |
| Last updated | next beta |
| Used in | 2 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it next to a Page with Layout Live, or use its + button under Parts there.
2. Check that Part is wired into the page’s Parts.
3. Pick an Index look, and type an Index order such as 3 1 2.

## In more detail

The list of all projects on a live page: its look, the order, and which picture stands on each tile.

## Settings

- **Index look**: How the list of all projects looks. The colours come from the projects. Choices: Soft tiles; Wall of screens; Exit signs; Rows (A list with small pictures. With Keep picture live, the row under the mouse shows in the picture); Boards; Popping screens; Cards; Drifting mist (Soft tiles in drifting mist; their Stills flicker under the mouse); Round pictures; Teletext (A numbered list on black, like television text; typing a number opens it. Sub pages look the same). Starts as Soft tiles.
- **Index order**: The order of the list of projects, as their numbers on the page, like 3 1 2. Projects left out follow. Empty = the order of the page. Text.
- **Wide tiles**: Numbers of the projects, as on the page, whose tile is twice as wide in the Drifting mist list. Empty = every seventh tile. Text.
- **Tile stills**: Which of its Stills stands on each project’s tile in the list, one number for each project, like 1 3 2. Empty = the first. Text.
- **Hover plays stills**: With the mouse resting on the clickable picture, the Stills of that project flick past. A switch, off to start with.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Part](https://github.com/GustafMos/rsmps/wiki/Part-wire): Some settings of one node type, from one of its part nodes, into that node's "parts" input.

## Connect next

- [Page](https://github.com/GustafMos/rsmps/wiki/Page)

## See it working

These templates use it. Open one and press play.

- **Live portfolio page** (template): A whole portfolio website you fall through: your name, your projects over the moving pictures, a page for each, a drifting index and an About page. Press Export website.
- **Picture river** (template): A website where all your pictures flow past like a river: fast, they melt into colour; a click opens one. Press Export website.
