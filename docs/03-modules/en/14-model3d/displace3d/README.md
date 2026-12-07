# 3D displace

Sculpts a 3D object of the graph with an image: each point of the mesh moves out or in according to the brightness of the texture at that place. An animated texture makes the relief move.

**Category** : 3D · **Identifier** : `displace3d`

## Where to use it

- **[Image graph](https://pixlub.com/en/image/graph)** : Connect it to other modules to build a richer effect.

## Inputs

The files the module page accepts: drop them on the import area, or click it to browse. A file in another format is set aside, with a message listing the allowed formats.

| Input | Accepted formats | Files |
| --- | --- | --- |
| **Displace texture** (required)<br />Image read as grayscale over the object's UVs: bright = the point moves out, dark = it stays (or moves in, depending on the neutral level). | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | One file |

> [!NOTE]
> **Guide coming soon**
>
> This module has no detailed guide yet. Its settings show their description in the app; the API view lists each of them with its limits.
