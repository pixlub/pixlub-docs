# File checksum

Compute the SHA-256, SHA-1, SHA-512, MD5, CRC32 or BLAKE3 checksum of a file, and check it matches the published one.

**Category** : Files · **Identifier** : `fileHash`

## Where to use it

- **[Module page](https://pixlub.com/en/module/fileHash)** : Drop your files, adjust, download: the module on its own, nothing else.

## How to use

1. **Import**

   Drop one or more files, of any size: they are read in chunks, without leaving your device.

2. **Check**

   Paste the published checksum, or drop the list provided with the download (SHA256SUMS, .sha256, .md5): each file is marked as matching or not.

3. **Download**

   The report is exported in the format of command-line tools (sha256sum, md5sum).

## Settings

| Setting | Effect |
| --- | --- |
| **Algorithms** | The checksums computed: SHA-256, SHA-1, SHA-512, MD5, CRC32, BLAKE3. |
| **Expected checksum** | Its algorithm is deduced from its length; it is computed even when unchecked. |

## Tips

- One click on a checksum selects all of it, ready to copy.
- Prefer SHA-256: MD5 and SHA-1 no longer protect against deliberate tampering.
