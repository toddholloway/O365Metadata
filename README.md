# Metadata Cleaner & Editor (v0_7)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No Backend](https://img.shields.io/badge/backend-none-brightgreen)

> A lightweight, **100% client-side** web app for viewing, cleaning, and editing the hidden metadata embedded in Office documents and PDFs — no server, no uploads, no data leaves your machine.

---

## What It Does

Every `.docx`, `.pptx`, `.xlsx`, and `.pdf` file carries invisible metadata: author names, company identifiers, revision history, internal keywords, and more. This information often travels with a document long after it should — to clients, regulators, or the public.

**Metadata Cleaner & Editor** lets you:

- **Drag and drop** one file or many to instantly extract all their embedded properties
- **Review and edit** every metadata field in a clean form, one document at a time
- **Set or clear metadata across a whole batch** in a single action
- **Apply a template** to normalize fields in one click (useful for consistent company-wide standards)
- **Save the cleaned files** — original filenames, a renamed copy, or one ZIP for the whole batch
- Do all of this **entirely in your browser**, with no data ever sent to a server
- Use the interface in **English, Spanish, French, German, Italian, Simplified Chinese, or Japanese**

---

## Working With Several Documents

Pick or drop as many files as you like — they collect in a queue below the upload zone, each showing its type, size, and current status.

| Action | What it does |
|--------|--------------|
| **Click a row** | Loads that document into the form. Each file keeps its own values, so edits never bleed across files. |
| **Tick boxes** | Choose which files the batch actions and saving apply to. |
| **Apply to Selected** | Copies the fields currently in the form onto every ticked file. Blank fields are left untouched, so a partial edit can't wipe metadata you didn't mean to change. |
| **Apply Template** | Applies the template to every ticked file at once (see below). |
| **Clear Selected** | Erases every metadata field of all ticked files at once. Save afterwards to write the cleaned documents. |
| **Save Changes** | One file downloads on its own; several are bundled into a single `metadata-cleaned-<timestamp>.zip`. The ▾ menu also offers individual downloads and an export that adds a filename suffix to every file. |

Nothing is written until you save, and the original files on disk are never modified — you always get new copies.

---

## Languages

The entire interface — labels, placeholders, dropdown options, buttons, and status messages — is available in seven languages:

| Language | Code | Screenshot |
|----------|------|------------|
| English  | `en` (default) | [ui-en.jpg](screenshots/ui-en.jpg) |
| Español  | `es` | [ui-es.jpg](screenshots/ui-es.jpg) |
| Français | `fr` | [ui-fr.jpg](screenshots/ui-fr.jpg) |
| Deutsch  | `de` | [ui-de.jpg](screenshots/ui-de.jpg) |
| Italiano | `it` | [ui-it.jpg](screenshots/ui-it.jpg) |
| 简体中文 | `zh` | [ui-zh.jpg](screenshots/ui-zh.jpg) |
| 日本語   | `ja` | [ui-ja.jpg](screenshots/ui-ja.jpg) |

The app auto-detects your browser language on first visit. You can switch at any time with the language selector in the header; the choice is remembered (localStorage) and can also be forced via a URL parameter, e.g. `index.html?lang=de`.

> **Note on interoperability:** only the *interface* is translated. The Category and Status values written into a file's metadata stay canonical English (e.g. `Confidential`, `Final`), so documents cleaned in any language remain consistent and machine-readable across locales.

---

## Screenshot

![App UI](MetadataCleanerandEditorUI.jpg)

---

## Supported File Types

| Format | Extension | Metadata Source |
|--------|-----------|-----------------|
| Word   | `.docx`   | `docProps/core.xml` + `docProps/app.xml` |
| PowerPoint | `.pptx` | `docProps/core.xml` + `docProps/app.xml` |
| Excel  | `.xlsx`   | `docProps/core.xml` + `docProps/app.xml` |
| PDF    | `.pdf`    | Info dictionary (`/Title`, `/Author`, `/Subject`, `/Keywords`, `/Producer`, `/CreationDate`) |

---

## Metadata Fields

| Field | Description |
|-------|-------------|
| **Title** | Document title |
| **Subject** | Subject or topic of the document |
| **Author** | Original author name |
| **Keywords** | Searchable tags embedded in the file |
| **Company** | Organization that created the document |
| **Manager** | Manager associated with the author |
| **Category** | Document classification (Business, Internal, Confidential, etc.) |
| **Status** | Workflow state (Draft, In Review, Final, Approved, Archived) |
| **Copyright** | Rights statement embedded in the file |
| **Revision Number** | How many times the file has been saved |
| **Created Date** | Original creation timestamp |
| **Last Modified By** | Username of whoever last saved the file — a common privacy leak |
| **Producer / App** | Software that created or last saved the document |
| **Description / Comments** | Internal notes or summary embedded in the file |

A blank field means the property is removed from the saved file, so clearing the form is a genuine clean rather than a cosmetic one.

Office files carry all fourteen properties. PDFs support Title, Subject, Author, Keywords, Producer, Created Date, and Description (which maps to `/Subject`, the closest equivalent in the PDF spec); the remaining fields have no counterpart in the format and are ignored.

---

## Templates

The template system lets you apply a pre-configured set of field values in a single click — ideal for enforcing consistent metadata standards across a team or project.

Picking a template applies it to **every selected file at once**, not just the one you are looking at. It overwrites every field the template names, including the ones it deliberately leaves blank — that is what makes it normalize a batch rather than merely fill gaps. Fields the template doesn't mention (titles, dates, and so on) keep each file's own values.

Two template slots ship by default (**Template 1** and **Template 2**). Each template can be **renamed** in the UI via the ✏ button, so you can label them whatever makes sense for your workflow (e.g. "Client Deliverable", "Internal Draft", "Confidential").

---

## How It Works

Office Open XML files (`.docx`, `.pptx`, `.xlsx`) are ZIP archives. The metadata lives in two small XML files inside:

```
document.docx
├── docProps/
│   ├── core.xml     ← title, author, keywords, dates, category, revision, rights
│   └── app.xml      ← company, manager, application name
└── word/
    └── document.xml ← actual content (untouched)
```

This app uses [JSZip](https://stuk.github.io/jszip/) to unpack and repack the archive entirely in memory. When you save, it touches only the metadata XML nodes and regenerates the ZIP — the document content is never modified. A property the document doesn't have yet is created with the right namespace prefix and position, and a property you cleared is removed outright.

PDF metadata is read and written through [pdf-lib](https://pdf-lib.js.org/), which parses the Info dictionary properly instead of scanning the raw file.

---

## Usage

No installation. No build step. No dependencies to install.

1. Clone or download this repo
2. Open `index.html` in any modern browser
3. Drop one or more files onto the upload zone
4. Edit fields, apply a template, or use **Apply to Selected** / **Clear Selected** for the whole batch
5. Click **Save Changes** to download the cleaned files

```bash
git clone https://github.com/toddholloway/O365Metadata.git
cd O365Metadata
open index.html   # macOS
# or just double-click index.html on Windows/Linux
```

---

## Privacy

All processing happens in your browser using the [File API](https://developer.mozilla.org/en-US/docs/Web/API/File), [JSZip](https://stuk.github.io/jszip/), and [pdf-lib](https://pdf-lib.js.org/). No file content, metadata, or any other data is ever transmitted to a remote server. Both libraries are bundled in `vendor/`, so the app works fully offline from the first visit.

---

## Browser Compatibility

Works in all modern browsers (Chrome, Firefox, Edge, Safari). Requires JavaScript enabled.

---

## Sister Project: EXIF Cleaner & Editor

Photos leak metadata too — GPS coordinates, camera fingerprints, timestamps. [**EXIF Cleaner & Editor**](exif-photo-editor/README.md) (in [`exif-photo-editor/`](exif-photo-editor/)) applies the same 100% client-side approach to JPEG, PNG, and WebP photos: view, edit, and strip EXIF data entirely in your browser.

---

## License

MIT License — Copyright © 2026 Todd Holloway. See [LICENSE](LICENSE) for full text.

You are free to use, modify, and distribute this software for any purpose.
