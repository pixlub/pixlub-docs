# Shape

Draw a vector shape: corners set one by one, pieces united or cut out, colour, gradient or media inside.

**Category** : Generation · **Identifier** : `shape`

## Where to use it

- **[Module page](https://pixlub.com/en/module/shape)** : Drop your files, adjust, download: the module on its own, nothing else.
- **[Image graph](https://pixlub.com/en/image/graph)** : Connect it to other modules to build a richer effect.

## Inputs

The files the module page accepts: drop them on the import area, or click it to browse. A file in another format is set aside, with a message listing the allowed formats.

| Input | Accepted formats | Files |
| --- | --- | --- |
| **Media** (optional)<br />Optional image seen through the shape, instead of its colour; the outline stays on top. | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | One file |
| **Background** (optional)<br />Optional image placed under the shape; when connected, it sets the size of the result and the shape is placed on it. | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | One file |

## Video walkthrough

[![Round a corner, add a piece, unite them, colour, then an image inside the shape.](../../../../assets/modules/shape/demo.en.webp)](../../../../assets/modules/shape/demo.en.mp4)

▶ [Watch the video](../../../../assets/modules/shape/demo.en.mp4) : Round a corner, add a piece, unite them, colour, then an image inside the shape.

1. `0:00` The render shows right away
2. `0:01` Round a corner by its dot
3. `0:04` Add a piece
4. `0:07` Unite with the shape builder
5. `0:09` Colour
6. `0:15` An image inside the shape
7. `0:18` Export the result

## How to use

1. **Edit the shape**

   The preview opens the shape editor: the white arrow (**D**) moves points, the round dots round the corners.

2. **Add pieces**

   Rectangle (**M**), ellipse (**E**), polygon, star or pen (**P**) draw one more piece. The shape builder (**B**) unites the areas you drag across, Alt + click removes them.

3. **Fill**

   Colour, gradient or an image plugged into the **Media** input. Double-click inside the shape to frame the media: drag to move it, pull its corners to resize it; Esc or another double-click ends.

4. **Place on a background**

   An image plugged into the **Background** input goes under the shape and sets the size of the result. The black arrow (**V**) drags the shape anywhere on it.

5. **Rotate**

   The dot above the shape turns it: Shift in 15° steps, Ctrl turns off the quarter-turn magnet.

## Settings

| Setting | Effect |
| --- | --- |
| **Shape** | A shape from the catalogue, or a free shape once edited. |
| **Colour** / **Inner fill** | Colour or gradient; fade from the centre. |
| **Outline** | Width, colour and style (solid, dashes, dots). |
| **Corners** | One rounding for all or per corner, and style: round, inverted round or straight. |
| **Media** | Image seen through the shape: fill or whole, scale, offset. |
| **Dimensions** | Size of the shape, in pixels, or **Relative**: in % of the background, otherwise of the output size; the shape then follows their size, a circle stays round. |
| **Output size** | **Shape**: the image follows the shape and its outline. **Custom**: the image takes the given size, the shape is placed in it, transparent around. A connected background always sets the size. |
| **Position** | Offset of the shape from the centre of the background or of the custom output, in %, and rotation around its centre. |
| **Background** | Opacity of the image plugged in under the shape. |

## Tips

- A photo in a circle makes an avatar in one move.
- **Custom** output at 1920 × 1080 and a rectangle at 100% in **Relative** size: a plain or gradient backdrop for the whole graph.
- Double-click a corner dot to change its style, for that corner only. On an image or a video, it changes the style of all four corners.
- The same corners (rounding and style) apply to an image or a video in the image editor, the presentation and the video editor.

## Export

The **Download** button saves the result in the format of the imported file: a JPEG photo comes out as JPEG. The menu on its right opens the **Export settings** to pick another format, set the quality, size or background, and offers **Copy image**.

- **[The export dialog](../../../../01-app/en/02-image/04-exportation.md)** : Every format, its settings, local or server processing, batches and the local folder.
