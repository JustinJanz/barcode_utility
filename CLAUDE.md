# CLAUDE.md — Barcode Label Utility

This file provides guidance for AI assistants working on this codebase.

## Project Overview

**barcode_utility** is a single-file browser-based web application that generates ZPL (Zebra Programming Language) barcode labels for Zebra ZD230 thermal printers. It outputs 25×50mm labels in a 2-column continuous ribbon layout.

## Repository Structure

```
barcode_utility/
├── index.html      # Entire application (HTML + CSS + JavaScript, ~678 lines)
├── README.md       # Minimal placeholder
├── LICENSE         # MIT License
└── CLAUDE.md       # This file
```

This is intentionally a **single-file application** — no build system, no bundler, no package manager. All logic, styles, and markup live in `index.html`.

## Technology Stack

- **HTML5 / CSS3 / Vanilla JavaScript (ES6+)** — no frameworks
- **PDF.js 3.11.174** (CDN) — PDF parsing and text extraction
- **JsBarcode 3.11.5** (CDN) — browser-side barcode image rendering for preview
- **ZPL** — output format sent to Zebra printers

CDN URLs are loaded from `cloudflare.com` at runtime; the app requires network access to these CDNs on first load.

## Architecture

### File Layout (`index.html`)

| Lines     | Section             |
|-----------|---------------------|
| 1–8       | HTML head + CDN script tags |
| 9–244     | Inline `<style>` block (all CSS) |
| 246–384   | HTML body (header, instructions, input section, output section) |
| 386–676   | Inline `<script>` block (all JavaScript) |

### JavaScript Functions

| Function | Purpose |
|---|---|
| `toggleInputMethod()` | Show/hide input panels based on selected method |
| `showStatus(message, type)` | Display feedback messages (`info`, `success`, `error`) |
| `handlePDFUpload()` | Async PDF parsing via PDF.js; extracts barcode data via regex |
| `generateLabels()` | Main orchestrator; reads inputs and calls ZPL generation |
| `generateZPLForLabels(data, count, type)` | Builds full ZPL output with `^XA`/`^XZ` envelope per sheet |
| `generateSingleLabelZPL(data, xOffset, type)` | Generates ZPL for one 25×50mm label at a given x position |
| `generateBarcodePreview(data, canvasId)` | Renders a barcode preview using JsBarcode |
| `copyZPL()` | Copies ZPL text to clipboard |
| `downloadZPL()` | Downloads ZPL as `labels.zpl` |
| `printPreview()` | Opens a new window showing the ZPL text |
| `directPrint()` | Sends ZPL to printer via Chrome "Zebra Printing" extension using `window.postMessage` |

### Global State

```js
let extractedBarcodeData = '';  // Populated by handlePDFUpload(); consumed by generateLabels()
```

This is the only mutable global variable. All other state lives in the DOM.

## Input Methods

The app supports three input workflows (selected via `<select id="inputMethod">`):

1. **PDF upload** — User uploads a PDF; PDF.js extracts text; regex searches for `lot-\w+` or an 8+ digit number
2. **ZPL entry** — User pastes existing ZPL; barcode data extracted via `^FD...^FS` regex
3. **Manual entry** — User types a lot number directly; barcode type selectable (CODE128, CODE39, EAN13, UPC)

In all cases, the lot prefix field (`id="lotPrefix"`, default `"lot-"`) is prepended unless the data already starts with `lot-` or `batch-`.

## ZPL Label Specification

- **Print width:** 400 dots (50mm) — two 25mm labels side-by-side
- **Label length:** 400 dots (50mm height)
- **Left label x-offset:** 0; barcode at x=10
- **Right label x-offset:** 200; barcode at x=210
- **Barcode y position:** 30 dots from top
- **Human-readable text y position:** 350 dots (near bottom)
- **Barcode scale:** `BY1,2,180` (module width=1, ratio=2, height=180 dots)
- **Text font:** `^A0,18,18` (18×18 dot scalable font)
- **Sheets per job:** `ceil(labelCount / 2)` — each `^XA...^XZ` envelope holds two labels

## CSS Conventions

- All styles are inline in `index.html`; no external stylesheet
- Color palette: blue `#3498db`, dark `#2c3e50`, green `#27ae60`, gray `#95a5a6`
- Layout: Flexbox for headers/button groups; CSS Grid for 2-column label preview
- Visibility toggling: `.hidden { display: none }` class via `classList.toggle('hidden', condition)`
- Status message types: `.status-success`, `.status-error`, `.status-info`

## Development Workflow

### Running Locally

No build step required. Open `index.html` directly in a browser:

```bash
# Option 1: open directly
open index.html

# Option 2: serve via any static server (avoids some CORS issues with PDF.js)
python3 -m http.server 8080
# then visit http://localhost:8080
```

> PDF.js may work better when served over HTTP rather than `file://` due to web worker restrictions.

### Making Changes

Since the entire application is in one file, edits go to `index.html`. The three logical sections (CSS, HTML, JS) are all clearly delineated by `<style>`, HTML markup, and `<script>` tags respectively.

When adding new functionality:
- Add CSS to the `<style>` block (lines 9–244)
- Add DOM elements to the `<div class="main-content">` area
- Add JavaScript functions to the `<script>` block (before the closing `</script>`)

### No Tests

There is no automated test suite. Validation is done manually by opening the app in a browser and exercising each input method.

### No Linter or Formatter

No ESLint, Prettier, or other tooling is configured. Keep code style consistent with the existing vanilla JS (no semicolons is fine; existing code uses semicolons — match what's around your changes).

## Git Workflow

- **Active branch:** `claude/claude-md-mm1wh49yruc7yf5k-6mhGj`
- **Main branch:** `master`
- Remote: local proxy at `http://local_proxy@127.0.0.1:37196/git/JustinJanz/barcode_utility`

Commits use SSH-signed commits. Push with:

```bash
git push -u origin <branch-name>
```

## Key Constraints and Notes

1. **Single-file constraint** — Do not split the app into separate CSS/JS files unless explicitly requested. The single-file approach is intentional for easy deployment.
2. **No server dependency** — All processing is client-side. Do not introduce server-side logic.
3. **CDN dependencies** — PDF.js and JsBarcode are loaded from CDN. The app requires internet access for these. Do not add new CDN dependencies without discussion.
4. **Direct printing** uses `window.postMessage` to communicate with the "Zebra Printing" Chrome extension. This is the only supported direct-print path.
5. **ZPL output** is the primary deliverable — changes to `generateZPLForLabels` or `generateSingleLabelZPL` directly affect what gets printed on physical labels. Test ZPL changes carefully using a ZPL emulator (e.g., Labelary at `http://labelary.com/viewer.html`).
6. **PDF extraction is regex-based** — it searches for `lot-\w+` first, then 8+ digit numbers. This is intentionally simple; edge cases may require manual input.
7. **Label count cap** — The UI caps labels at 100 (`max="100"`). The JS does not independently enforce this.
