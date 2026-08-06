# EXIF Cleaner & Editor (v0_1)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No Backend](https://img.shields.io/badge/backend-none-brightgreen)

> A lightweight, **100% client-side** web app for viewing, editing, and stripping the EXIF metadata embedded in photos — no server, no uploads, no data leaves your machine.
>
> Sister project of [Metadata Cleaner & Editor](../README.md), which does the same job for Office documents and PDFs.

---

## What It Does

Every photo from a camera or phone carries invisible EXIF metadata: the exact GPS coordinates where it was taken, the date and time, the camera and lens you own, the software you edit with, and sometimes free-text comments. This information travels with the photo when you post, send, or publish it — often long after it should.

**EXIF Cleaner & Editor** lets you:

- **Drag and drop** one photo or many to instantly extract their EXIF properties
- **Review and edit** the common fields in a clean form, one photo at a time — description, artist, copyright, camera, lens, dates, GPS coordinates, and comments
- **See at a glance which photos carry GPS data** (📍 in the file queue) plus a read-only technical summary: dimensions, exposure, aperture, ISO, focal length, flash, orientation
- **Remove GPS from a whole batch** in one click, or **strip the entire EXIF block** for a full privacy clean
- **Apply a template** to normalize fields in one click (e.g. a copyright stamp across a shoot)
- **Save the cleaned photos** — original filenames, a renamed copy, or one ZIP for the whole batch
- Do all of this **entirely in your browser**, with no data ever sent to a server

Image pixels are never re-encoded — only the metadata block is touched, so there is **zero quality loss**.

---

## Working With Several Photos

Pick or drop as many photos as you like — they collect in a queue below the upload zone, each showing its format, size, GPS indicator, and current status.

| Action | What it does |
|--------|--------------|
| **Click a row** | Loads that photo into the form and shows its preview and technical info. Each photo keeps its own values, so edits never bleed across files. |
| **Tick boxes** | Choose which photos the batch actions and saving apply to. |
| **Apply to Selected** | Copies the non-blank fields currently in the form onto every ticked photo. Blank fields are left untouched, so a partial edit can't wipe metadata you didn't mean to change. |
| **Remove GPS** | Deletes all GPS location data from every ticked photo, leaving the rest of the EXIF intact. |
| **Strip EXIF** | Removes the entire EXIF block — camera, dates, GPS, thumbnail, everything — from every ticked photo. |
| **Save Changes** | One photo downloads on its own; several are bundled into a single `exif-cleaned-<timestamp>.zip`. The ▾ menu also offers individual downloads and an export that adds a filename suffix to every photo. |

Nothing is written until you save, and the original files on disk are never modified — you always get new copies.

---

## Screenshot

![App UI](ExifCleanerandEditorUI.jpg)

---

## Supported File Types

| Format | Extensions | Metadata Location |
|--------|------------|-------------------|
| JPEG | `.jpg`, `.jpeg` | APP1 `Exif` segment |
| PNG  | `.png`  | `eXIf` chunk |
| WebP | `.webp` | RIFF `EXIF` chunk (+ `VP8X` feature flags) |

All three formats support full read **and** write, including creating EXIF in files that never had any (for WebP this means synthesizing a spec-compliant `VP8X` header when needed).

---

## Metadata Fields

| Field | EXIF Tag | Description |
|-------|----------|-------------|
| **Image Description** | `ImageDescription` | Title or caption embedded in the photo |
| **Artist / Photographer** | `Artist` | Who took the picture |
| **Copyright** | `Copyright` | Rights statement embedded in the file |
| **Camera Make** | `Make` | Camera or phone manufacturer |
| **Camera Model** | `Model` | Exact device model — fingerprints your gear |
| **Lens Model** | `LensModel` | Lens used for the shot |
| **Software** | `Software` | App that created or last edited the photo |
| **Date Taken** | `DateTimeOriginal` | When the shutter fired |
| **Date Digitized** | `DateTimeDigitized` | When the image was converted to digital form |
| **Date Modified** | `DateTime` | When the file was last changed |
| **Latitude / Longitude** | `GPSLatitude` / `GPSLongitude` | Where the photo was taken, entered as decimal degrees — the single biggest privacy leak in photo metadata |
| **Altitude** | `GPSAltitude` | Meters above sea level |
| **User Comment** | `UserComment` | Free-text note in the EXIF block (ASCII and Unicode both handled) |

A blank field means the tag is removed from the saved photo, so clearing the form is a genuine clean rather than a cosmetic one. Technical tags you don't edit — exposure, aperture, ISO, and the rest — are preserved on save unless you strip the whole block.

---

## Templates

The template system lets you apply a pre-configured set of field values to **every selected photo at once** in a single click. It overwrites every field the template names, including the ones it deliberately leaves blank — that is what makes it normalize a batch rather than merely fill gaps. Fields the template doesn't mention keep each photo's own values.

Two template slots ship by default, and each can be **renamed** in the UI via the ✏ button (the names are remembered in localStorage):

- **Copyright Stamp** — sets Artist and Copyright, ideal for marking a whole shoot before publishing
- **Anonymize Camera** — blanks camera make/model, lens, software, comment, and GPS, for sharing photos without fingerprinting your gear or location

---

## How It Works

EXIF data is a small TIFF-structured block that each container format stores its own way:

```
photo.jpg   →  APP1 segment          ("Exif\0\0" + TIFF data)
photo.png   →  eXIf chunk            (TIFF data, CRC-checked)
photo.webp  →  RIFF EXIF chunk       (TIFF data + VP8X feature flag)
```

The TIFF block itself is parsed and rebuilt by [piexifjs](https://github.com/hMatoba/piexifjs). The container plumbing — JPEG segment splicing for JPEG, chunk parsing/CRC-32 for PNG, and RIFF chunk handling plus `VP8X` flag management for WebP — is implemented in this app. On save only the metadata block is regenerated; the compressed image data is copied through byte-for-byte, which is why saving is instant and lossless.

ZIP bundling for batch saves uses [JSZip](https://stuk.github.io/jszip/).

> **Scope note:** this app reads and writes **EXIF**. Other metadata containers that some photos also carry (XMP packets, IPTC blocks, color profiles) are passed through untouched.

---

## Usage

No installation. No build step. No dependencies to install.

1. Clone or download this repo
2. Open `exif-photo-editor/index.html` in any modern browser
3. Drop one or more photos onto the upload zone
4. Edit fields, apply a template, or use **Remove GPS** / **Strip EXIF** for the whole batch
5. Click **Save Changes** to download the cleaned photos

```bash
git clone https://github.com/toddholloway/O365Metadata.git
cd O365Metadata/exif-photo-editor
open index.html   # macOS
# or just double-click index.html on Windows/Linux
```

---

## Privacy

All processing happens in your browser using the [File API](https://developer.mozilla.org/en-US/docs/Web/API/File), [piexifjs](https://github.com/hMatoba/piexifjs), and [JSZip](https://stuk.github.io/jszip/). No photo, metadata, or any other data is ever transmitted to a remote server. Both libraries are bundled in `vendor/`, so the app works fully offline from the first visit.

---

## Browser Compatibility

Works in all modern browsers (Chrome, Firefox, Edge, Safari). Requires JavaScript enabled.

---

## License

MIT License — Copyright © 2026 Todd Holloway. See [LICENSE](LICENSE) for full text.

You are free to use, modify, and distribute this software for any purpose.
