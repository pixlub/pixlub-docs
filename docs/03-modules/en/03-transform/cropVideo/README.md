# Crop

Keep an area of a video, in a free or fixed format (9:16, 1:1, 16:9…).

**Category** : Transformation · **Identifier** : `cropVideo`

## Where to use it

- **[Module page](https://pixlub.com/en/module/cropVideo)** : Drop your files, adjust, download: the module on its own, nothing else.
- **[Video editor](https://pixlub.com/en/video/editor)** : Add it as an effect on a clip of your edit.

## Inputs

The files the module page accepts: drop them on the import area, or click it to browse. A file in another format is set aside, with a message listing the allowed formats.

| Input | Accepted formats | Files |
| --- | --- | --- |
| **Video** (required)<br />Video an area of which is kept. | `MP4`, `WebM`, `MOV`, `MKV` | One file |

## Video walkthrough

[![9:16 format, area placed on the preview, then export.](../../../../assets/modules/cropVideo/demo.en.webp)](../../../../assets/modules/cropVideo/demo.en.mp4)

▶ [Watch the video](../../../../assets/modules/cropVideo/demo.en.mp4) : 9:16 format, area placed on the preview, then export.

1. `0:00` Import a video
2. `0:03` Story format: 9:16
3. `0:07` Place the area on the preview
4. `0:15` Export the result

## How to use

1. **Import**

   Drop a video.

2. **Pick the format**

   **9:16** for a story, **1:1** for a square, **Free** to set width and height separately.

3. **Place the area**

   Drag it on the preview and pull its handles; **Alt** resizes from the center.

## Settings

| Setting | Effect |
| --- | --- |
| **Format** | Proportions of the area: free, then 9:16, 4:5, 1:1, 16:9 and 3:4, 4:3, 3:2, 21:9. |
| **Size** | With a format: share of the largest frame that fits in the video. Free: width and height, in %. |
| **Center** | Position of the area, in %; it never leaves the picture. |

The output size shows on the preview ("Output …"): it is the size of the area, never upscaled.

## Tips

- To turn a landscape video into a story, pick **9:16** and follow the subject by moving the area.
- The sound is copied as is, without re-encoding.

## Export

The result is exported from the module page or the video editor, as MP4, WebM or another video container, without leaving your browser.

- **[The video editor](../../../../01-app/en/03-video/01-video-editor.md)** : Edit, tune the effects and export a video.
