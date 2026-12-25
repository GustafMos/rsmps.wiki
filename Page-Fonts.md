Sets the fonts of a live page.

| | |
| --- | --- |
| Family | Web |
| Added in | next beta |
| Last updated | next beta |
| Used in | No built-in template yet |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it next to a Page with Layout Live, or use its + button under Parts there.
2. Check that Part is wired into the page’s Parts.
3. Pick a Text font, or choose Font file and add your own.

## In more detail

The fonts of a live page: one for the titles and one for running text, or your own font files.

## Settings

- **Text font**: Choices: System serif; System sans; Font file. Starts as System serif.
- **Font files**: Your own .woff2 or .ttf, up to 4 (for example one for other alphabets). Your own files: drop them on the node or choose them here.
- **Body font** _(advanced)_: The font of running text: project pages, sub pages and the third line under a title. Choices: Same as title; System sans; System serif; Font file. Starts as Same as title.
- **Body font files** _(advanced)_: Your own .woff2 or .ttf for running text, up to 4. Your own files: drop them on the node or choose them here.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Part](https://github.com/GustafMos/rsmps/wiki/Part-wire): Some settings of one node type, from one of its part nodes, into that node's "parts" input.

## Connect next

- [Page](https://github.com/GustafMos/rsmps/wiki/Page)
