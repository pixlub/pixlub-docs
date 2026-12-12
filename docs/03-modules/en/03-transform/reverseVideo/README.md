# Reverse

Play a video backwards, sound included.

**Category** : Transformation · **Identifier** : `reverseVideo`

## Where to use it

- **[Module page](https://pixlub.com/en/module/reverseVideo)** : Drop your files, adjust, download: the module on its own, nothing else.
- **[Video editor](https://pixlub.com/en/video/editor)** : Add it as an effect on a clip of your edit.

## Inputs

The files the module page accepts: drop them on the import area, or click it to browse. A file in another format is set aside, with a message listing the allowed formats.

| Input | Accepted formats | Files |
| --- | --- | --- |
| **Video** (required)<br />Video played backwards. | `MP4`, `WebM`, `MOV`, `MKV` | One file |

## Video walkthrough

[![Playing backwards, then reversing a single part.](../../../../assets/modules/reverseVideo/demo.en.webp)](../../../../assets/modules/reverseVideo/demo.en.mp4)

▶ [Watch the video](../../../../assets/modules/reverseVideo/demo.en.mp4) : Playing backwards, then reversing a single part.

1. `0:00` Import a video
2. `0:03` Play backwards
3. `0:10` Reverse only one part
4. `0:19` Export the result

## How to use

1. **Import**

   Drop a video: the timeline already follows the output order, the end of the video on the left.

2. **Keep a part**

   Drag the timeline handles, or type the start and end in seconds.

## Settings

| Setting | Effect |
| --- | --- |
| **Start / End** | Reversed part, in seconds of the original video (0 as end = to the end). |
| **Keep audio** | Checked: the sound is reversed too. Unchecked: the video comes out silent. |

## Tips

- The preview plays backwards without sound; the export keeps it.
- A video decodes forwards: export reads it in batches of frames, a little slower than a [Trim](../trimVideo/README.md).

## Export

The result is exported from the module page or the video editor, as MP4, WebM or another video container, without leaving your browser.

- **[The video editor](../../../../01-app/en/03-video/01-video-editor.md)** : Edit, tune the effects and export a video.
