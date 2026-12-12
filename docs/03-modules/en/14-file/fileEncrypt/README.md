# Encrypt a file

Protect any files with a password using AES-256 (ZIP, 7z, OpenPGP, protected PDF or the file encrypted as it is), or decrypt them, in the browser.

**Category** : Files · **Identifier** : `fileEncrypt`

## Where to use it

- **[Module page](https://pixlub.com/en/module/fileEncrypt)** : Drop your files, adjust, download: the module on its own, nothing else.

## How to use

1. **Import**

   Drop the files to protect. A protected file dropped on its own (ZIP, 7z, .gpg or PDF) switches to Decrypt.

2. **Choose a password**

   Enter it in the settings; neither it nor the files leave your device.

3. **Download**

   The button opens the export window: choose the format, and the files are encrypted at that moment.

## Formats

| Format | Result | Opens with |
| --- | --- | --- |
| **Encrypted ZIP** | One AES-256 `.zip` archive | 7-Zip, WinRAR, The Unarchiver, Pixlub |
| **7z** | One AES-256 `.7z` archive, file names encrypted | 7-Zip, WinRAR, Keka, Pixlub |
| **OpenPGP** | One `.gpg` file per file, keeping its name | GnuPG, Kleopatra, GPG Suite, Pixlub |
| **Protected PDF** | The PDF stays a PDF (only when all files are PDFs) | Any PDF reader |

## Settings

| Setting | Effect |
| --- | --- |
| **Action** | Encrypt the files or decrypt the dropped file. |
| **Method** | Protected file (formats above) or Manual (bytes encrypted as they are). |
| **Password** | For a ZIP: unaccented letters, digits and common symbols. |
| **Archive name** | Name of the ZIP or 7z; the first file's name by default. |
| **Hide the names** | In the export window, for a ZIP: packs the files into a second encrypted ZIP. |

## Manual mode

The file itself is encrypted, with no archive around it: a `.png` image becomes `image.png.enc` (or keeps its name), and a file encrypted elsewhere is decrypted with the same settings.

| Setting | Effect |
| --- | --- |
| **Algorithm** | AES-GCM (checks that nothing changed, recommended), AES-CBC or AES-CTR. |
| **Key** | Password (derived with PBKDF2) or a 32- or 64-character hex key. |
| **Key size, iterations, hash** | PBKDF2 settings: 256 bits, 600,000 iterations and SHA-256 by default. |
| **Layout** | Header: salt then IV before the data. OpenSSL: compatible with `openssl enc -pbkdf2` (CBC or CTR). Raw: data only, salt and IV written to a text file alongside. |
| **Keep the file name** | Without this box, `.enc` is added to the name; it is removed when decrypting. |

A file made by `openssl enc` is recognised on import and switches to manual mode, OpenSSL layout, by itself. To read it back on the command line: `openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 -in image.png.enc -out image.png`.

## Tips

- Windows' built-in ZIP support (File Explorer) cannot open AES-256: use 7-Zip or WinRAR.
- Without the password the files can no longer be opened: keep it somewhere safe.
