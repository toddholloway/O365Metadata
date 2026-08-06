# Changelog

All notable changes to EXIF Metadata are documented here.

---

## [v0_1] — 2026-08-06

### Initial Release

First public alpha of EXIF Metadata — a 100% client-side web app for viewing, editing, and stripping the EXIF metadata embedded in photos. No installation, no build step, no backend. All processing happens in the browser; no photo or metadata is ever sent to a server. Sister project of [Metadata Cleaner & Editor](https://github.com/toddholloway/O365Metadata).

### Features
- **Drag-and-drop upload** for `.jpg` / `.jpeg`, `.png`, and `.webp` photos, one or many at a time.
- **Full EXIF read/write for all three formats** — the TIFF block is handled by [piexifjs](https://github.com/hMatoba/piexifjs); the container plumbing (JPEG APP1 segment, PNG `eXIf` chunk with CRC-32, WebP RIFF `EXIF` chunk with `VP8X` flag management) is implemented in-app. EXIF can be added to files that never had any, including synthesizing a `VP8X` header for simple lossy/lossless WebP files.
- **Lossless saving** — only the metadata block is regenerated; compressed image data is copied through byte-for-byte.
- **13 editable fields**: Image Description, Artist, Copyright, Camera Make, Camera Model, Lens Model, Software, Date Taken, Date Digitized, Date Modified, GPS Latitude/Longitude (decimal degrees), Altitude, and User Comment (ASCII and Unicode, with byte-order detection on read). A blank field removes the tag on save.
- **Read-only technical panel** with photo preview: dimensions, camera, exposure, aperture, ISO, focal length, flash, orientation, and a GPS presence indicator; a 📍 marker also flags GPS-bearing photos in the file queue.
- **Multi-photo queue** — per-file values, tick-box selection, per-row removal, progress feedback, and status tracking (Ready / Edited / Saving / Saved / Error).
- **Batch actions** — Apply to Selected (non-blank fields only), Remove GPS, and Strip EXIF across every ticked photo in one click.
- **Template system** — two renameable slots (Copyright Stamp, Anonymize Camera) applying a pre-configured field set to the whole selection; names persist in localStorage.
- **Flexible saving** — a single photo downloads directly; several bundle into one `exif-cleaned-<timestamp>.zip` via [JSZip](https://stuk.github.io/jszip/); the save menu also offers individual downloads and a filename-suffix export.
- Both libraries bundled in `vendor/`; the app works fully offline from the first visit.
- MIT License.
