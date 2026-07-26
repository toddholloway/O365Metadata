# Changelog

All notable changes to Metadata Cleaner & Editor are documented here.

---

## [v0_7] — 2026-07-26

### Added
- **Japanese (日本語, `ja`)** as the seventh interface language, covering every label, placeholder, dropdown, toast, and prompt.

---

## [v0_6] — 2026-07-26

### Added
- **Simplified Chinese (简体中文, `zh`)** as the sixth interface language, covering every label, placeholder, dropdown, toast, and prompt.

### Fixed
- **Batch processing no longer pauses in a hidden tab.** Reading or saving several files yielded to the browser via `requestAnimationFrame`, which never fires while the tab is in the background; a timeout fallback now keeps the batch moving.
- **"Apply to Selected" keeps the created date's time of day.** The copied date lost its original timestamp because the form snapshot never carried it; it is now taken from the active document when the date shown is unchanged.

---

## [v0_5] — 2026-07-26

### Added
- **Multi-document upload** — drop or pick any number of files at once. Each one is parsed on load and listed in a new queue panel showing its type, size, and status (Ready / Edited / Saving / Saved / Error).
- **Per-file metadata** — click a row to load that document into the form. Every file keeps its own field values, so editing one never touches the others.
- **Apply to Selected** — copies the fields currently shown in the form onto every ticked file. Blank fields are left alone so a partial edit cannot wipe metadata you did not mean to change.
- **Clear Selected** — erases every metadata field of all ticked files in one action; saving then writes the cleaned documents.
- **Templates now apply to the whole selection** instead of only the document on screen, overwriting every field the template names (including the ones it deliberately blanks) and leaving unmentioned fields alone.
- **Batch saving** — a single file downloads directly as before, while several files are bundled into one `metadata-cleaned-<timestamp>.zip`. The save menu also offers individual downloads and an export that applies a filename suffix to every file.
- **Progress feedback** while reading or writing a batch, plus tick boxes, a select-all toggle, per-row removal, and Remove All.
- Localized all new interface text in the five supported languages.

### Fixed
- **Properties missing from a document are now created** instead of silently ignored. Previously only fields that already existed in `core.xml` / `app.xml` could be written, so setting e.g. Company or Category on a freshly created document did nothing. New elements are inserted with the correct namespace prefix and placement (`app.xml` is an `xsd:sequence`), declaring `dcterms` / `xsi` when needed.
- **Clearing a field now removes the property** rather than leaving an empty element behind.
- **PDF metadata could not be cleared** — blank fields were skipped on save, so the original Title, Author, Subject, Keywords and creation date survived. Cleared fields are now written out empty and `/CreationDate` is removed.
- **pdf-lib overwrote PDF metadata on load**, stamping itself as `/Producer` and back-filling `/Creator` and `/CreationDate`. The Producer / App field therefore showed and saved `pdf-lib (…)` instead of the document's real value. Both load calls now pass `updateMetadata: false`.
- **Applying a template threw an error** instead of showing its confirmation, because a local variable shadowed the translation helper `t`.
- **Created Date no longer loses its time of day** on save when the date itself was not changed.
- Saving a document no longer depends on which file was loaded last (the output MIME type was read from a global instead of the file being written).

---

## [v0_4] — 2026-07-26

### Added
- **Full UI localization in five languages** — English (default), Spanish, French, German, and Italian. Every label, placeholder, dropdown option, button, toast notification, and prompt is translated.
- **Language selector** in the header. The app auto-detects the browser language on first visit, remembers the choice in localStorage, and supports a `?lang=` URL parameter (e.g. `index.html?lang=fr`).

### Notes
- Only the interface is translated. The Category and Status values written into file metadata remain canonical English (e.g. `Confidential`, `Final`) so cleaned documents stay interoperable across locales.
- Custom template names (via the rename ✏ button) are preserved when switching languages.
- Version label updated to v0_4 throughout.

---

## [v0_3] — 2026-06-28

### Changed
- **Bundled both libraries locally** — JSZip and pdf-lib are now served from `vendor/` instead of external CDNs. The app now works fully offline from the first visit with no internet connection required at any point.
- Added `vendor/LICENSES.md` preserving the MIT copyright notices for both bundled libraries (JSZip © Stuart Knightley et al.; pdf-lib © Andrew Duncanu).
- Added inline attribution comments in `index.html` next to each `<script>` tag.
- Version label updated to v0_3 throughout.

### Why
CDN-hosted scripts require an internet connection on first load. Bundling eliminates that dependency while remaining fully MIT-compatible — both libraries are MIT licensed, matching this project.

---

## [v0_2] — 2026-06-28

### Added
- **Full PDF read/write support** via [pdf-lib](https://pdf-lib.js.org/) — PDFs now save with edited metadata. Previously, the app could only extract PDF properties and would re-download the original file unchanged on save.
- **Subject** field — exposed in both Office (`dc:subject` in `core.xml`) and PDF (`/Subject`).
- **Description / Comments** field — reads and writes `dc:description` in Office files; maps to `/Subject` in PDFs (closest equivalent in the PDF spec).
- **Last Modified By** field — reads and writes `cp:lastModifiedBy` in Office files. This field tracks the username of whoever last saved the document and is a common privacy leak when sharing files externally.
- **Producer / App** field — reads and writes the `Application` entry in `docProps/app.xml` for Office files and `/Producer` for PDFs. This field fingerprints the software used to create or last save the document (e.g. "Microsoft Word 16.0", "Adobe Acrobat Pro").

### Changed
- Renamed project from **Copilot Agent: Metadata Cleaner & Editor** to **Metadata Cleaner & Editor**.
- Replaced the fragile regex-based PDF header scan with a proper pdf-lib parse, which correctly handles hex-encoded strings and modern PDF structures.
- Reorganized the metadata form into labeled sections — **Core Identity**, **Organization**, **Classification**, **Dates & Tracking**, **Software Fingerprint**, and **Description** — for easier scanning.
- Description field uses a full-width textarea instead of a single-line input.

---

## [v0_1] — 2026-06-28

### Initial Release

First public alpha of Metadata Cleaner & Editor — a 100% client-side web app for viewing, cleaning, and editing the hidden metadata embedded in Office documents and PDFs. No installation, no build step, no backend. All processing happens in the browser; no file content or metadata is ever sent to a server.

### Features
- **Drag-and-drop upload** for `.docx`, `.pptx`, `.xlsx`, and `.pdf` files.
- **OOXML metadata extraction and write-back** — reads `docProps/core.xml` and `docProps/app.xml` from Office Open XML archives using [JSZip](https://stuk.github.io/jszip/); patches only metadata nodes on save, leaving document content untouched.
- **Basic PDF metadata extraction** — scans the PDF file header for standard Info dictionary entries.
- **10 editable metadata fields**: Title, Author, Company, Manager, Keywords, Created Date, Category, Revision Number, Status, Copyright.
- **Template system** — two renameable template slots for applying a pre-configured set of field values in one click; ideal for enforcing consistent metadata standards across a team.
- **Split save button** — download using the original filename or export with a new name.
- Works fully offline once the JSZip CDN script is cached.
- MIT License.
