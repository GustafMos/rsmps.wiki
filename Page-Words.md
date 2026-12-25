Sets the words on a live page.

| | |
| --- | --- |
| Family | Web |
| Added in | next beta |
| Last updated | next beta |
| Used in | 9 built-in templates and presets |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Add it next to a Page with Layout Live, or use its + button under Parts there.
2. Check that Part is wired into the page’s Parts.
3. Turn Title size, or pick a Words position and Opening words.

## In more detail

How the words of the current project look and move on a live page: their size and place, the opening words, the glow behind them and the name in the corner.

## Settings

- **Text size**: Starts at 1. Goes from 0.6 to 1.6.
- **Words position**: On a phone the words are always at the bottom. Low left, small: a quiet caption low in the corner, with a large underlined Open button. Choices: Bottom left; Bottom right; Top left; Low left, small; Low centre, small; Front panel (A dark strip along the bottom with the title, its line and an Open button, like the front of an old set); No caption (No words under the picture: only the hint and the menu). Starts as Bottom left.
- **Title size**: How large the words of the current project are. Starts at 1. Goes from 0.4 to 1.5.
- **Line size** _(advanced)_: The small line under each title. Starts at 1. Goes from 0.6 to 1.6.
- **Opening words**: Big fills the start of the page and then shrinks into the corner. Big, at the top stands centred with a glow in the accent colour until the first move. In the corner leaves the picture free from the start. Choices: Big; Big, at the top; In the corner; Not shown; On a road sign (The heading and the first line stand on a sign that the picture passes under after the first input). Starts as Big.
- **Big title** _(advanced)_: A very large name over the picture. It fades while the picture moves fast. Choices: Off; Page name, centre; On middle picture (Names the project in the middle and sits on its top edge. Works with pictures that can be clicked, like Disc Gallery). Starts as Off.
- **Name on hover** _(advanced)_: A small name label on the thing in the picture the mouse is over. A switch, off to start with.
- **Caption shows** _(advanced)_: Choices: When sharp; Always; Nearest ahead (Names the largest clickable thing in the picture, and hides when there is none). Starts as When sharp.
- **Caption motion** _(advanced)_: Choices: Letters gather; Letters slide up; Fade up. Starts as Letters gather.
- **Caption place** _(advanced)_: Where the words stand on each picture. The emptiest corner is found when the website is exported. Choices: As set; Emptiest corner. Starts as As set.
- **Hide when fast** _(advanced)_: The caption hides above this speed, in sections a second. 0 = never. Starts at 0. Goes from 0 to 20.
- **Words style** _(advanced)_: Choices: Plain; Upright bold (The name small on one line, an upright bold menu and a large Open button, like a printed poster); Gathering mist (Large titles that gather letter by letter on a soft patch of fog, a small second line, a quiet hint). Starts as Plain.
- **Button words** _(advanced)_: Liquid chrome: the large Open, Play and Close words are filled with moving bands of colour. Choices: Plain; Liquid chrome. Starts as Plain.
- **Halo behind words** _(advanced)_: A soft glow of the background colour behind the words. 0 turns it off. Starts at 0.7. Goes from 0 to 1.
- **Halo shape** _(advanced)_: Soft glow: a cloud behind the words. Around letters: a tight shadow, for words on a busy picture. Choices: Soft glow; Around letters. Starts as Soft glow.
- **Light words from** _(advanced)_: For a picture that turns dark in part of every section: the words over it are light from here (0 to 1 through the section) until Light words until. Equal = never. Starts at 0. Goes from 0 to 1.
- **Light words until** _(advanced)_: Starts at 0. Goes from 0 to 1.
- **Bold name** _(advanced)_: The small name in the corner is large and bold. A switch, off to start with.
- **Name font** _(advanced)_: A font for the bold name in the corner, such as the upright one when the text font is italic. Your own files: drop them on the node or choose them here.
- **Name links to** _(advanced)_: What a click on the name in the corner does. Choices: Nothing; The start; About page. Starts as Nothing.
- **Less on phones** _(advanced)_: On a phone the third caption line goes away where there is an Open button, and the corner links move to the end of the other pages. A switch, off to start with.

## Wires in

Nothing goes in: this node makes its result by itself.

## Wires out

- [Part](https://github.com/GustafMos/rsmps/wiki/Part-wire): Some settings of one node type, from one of its part nodes, into that node's "parts" input.

## Connect next

- [Page](https://github.com/GustafMos/rsmps/wiki/Page)

## See it working

These templates use it. Open one and press play.

- **Live portfolio page** (template): A whole portfolio website you fall through: your name, your projects over the moving pictures, a page for each, a drifting index and an About page. Press Export website.
- **Two faces** (template): A website where a cloud of soft discs turns from one of your pictures into the next as you scroll. Press Export website.
- **Picture river** (template): A website where all your pictures flow past like a river: fast, they melt into colour; a click opens one. Press Export website.
