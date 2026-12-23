Puts many surfaces into one projector picture. Each surface shows a slice of a source picture, pinned onto a quad or a bent mesh where the real surface is.

| | |
| --- | --- |
| Family | Transform |
| Added in | [0.90.0-beta.30](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.30) (2026-12-15) |
| Last updated | [0.90.0-beta.30](https://github.com/GustafMos/rsmps/releases/tag/v0.90.0-beta.30) (2026-12-15) |
| Used in | 1 built-in template or preset |

## Known limitations

None recorded. Found one? [Report it](https://github.com/GustafMos/rsmps/issues/new/choose).

## How to use

1. Wire a picture into Image and select this node. The first surface covers the whole frame; tap + Surface to add more.
2. Tap a surface to select it, then drag its corner handles onto the real surface. Drag inside it to move it all.
3. In the settings, pick which part of the picture each surface shows with Slice, and which picture with Source.
4. Switch on Highlight to light the selected surface in white on the wall, or Show Guides to draw every outline.

## Needs to be wired

- **Image** _(needed)_: Wire the picture the surfaces show.

## In more detail

Lay out everything one projector lights: a list of surfaces, each showing a slice of a picture warped onto its place (a box side, a door, a wall). Drag the corners on the picture.

## Settings

- **Surfaces**: The surfaces, drawn in order (later ones on top). Each has a slice of a source picture and a quad or mesh where it lands. Edit them on the picture and in the list instead of typing.
- **Selected surface** _(advanced)_: The surface being edited. It does not change the picture unless Highlight is on. Text.
- **Highlight**: Lights the selected surface in plain white with its outline, so you can find it on the wall. A switch, off to start with.
- **Show Guides**: Draws the outline and a grid of every surface into the picture, the selected one brighter, so you see them on the wall while lining up. A switch, off to start with.
- **Background**: What the picture is where no surface is. Black is solid; Transparent lets what is behind show. Choices: Transparent; Black. Starts as Transparent.

## Wires in

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(needed)_: A picture (one frame of a picture or video).
- [Image 2](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Image 3](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).
- [Image 4](https://github.com/GustafMos/rsmps/wiki/Picture-wire) _(optional)_: A picture (one frame of a picture or video).

## Wires out

- [Image](https://github.com/GustafMos/rsmps/wiki/Picture-wire): A picture (one frame of a picture or video).

## Connect next

- [Corner Pin](https://github.com/GustafMos/rsmps/wiki/Corner-Pin)
- [Mesh Warp](https://github.com/GustafMos/rsmps/wiki/Mesh-Warp)
- [Edge Blend](https://github.com/GustafMos/rsmps/wiki/Edge-Blend)
- [Test Pattern](https://github.com/GustafMos/rsmps/wiki/Test-Pattern)

## See it working

These templates use it. Open one and press play.

- **Projection Map: three surfaces** (template): One projector, three things to light: the left, middle and right third of a picture, each placed on its own surface. Select the Projection Map and drag the corners onto your surfaces.
